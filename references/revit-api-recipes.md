# Revit API / MCP: проверенные рецепты для семейств (C#)

Проверено в Revit 2023 (семейство «Проходка Гусак», `FamilyManager`/`FamilyItemFactory`) и Revit 2025 (материалы/штриховки). В MCP-скрипте (`execute_csharp`) доступны `context.Doc`, `context.App.Application`, `doc.FamilyManager` (`fm`), `doc.FamilyCreate`. Пиши C#-тело скрипта; классы объявлять нельзя; локальные функции можно; **опечатки вроде `getBoundingBox` → компиляция падает** (правильно `get_BoundingBox`).

## 1. Единицы и базовые факты
```csharp
double M = 1.0 / 304.8; // мм → футы
fm.Set(fm.get_Parameter("H"), 800.0 * M); // Length: футы!
fm.SetFormula(fm.get_Parameter("dн"), "if(Ду = 25, 33.5, if(Ду = 32, 42.3, 48))"); // литералы — мм
```
- Внутренние единицы — футы; `FamilyType.AsDouble` возвращает `double?`.
- `FamilyManager.Set` без типа → `InvalidOperationException: There is no current type.` — сначала `fm.NewType(name)` (сразу делает текущий).
- `fm.CurrentType = ft` — только внутри открытой `Transaction`; `null` присваивать нельзя.
- Чтение по типу без переключения: `ft.AsDouble(param)`, `ft.AsInteger`, `ft.AsString`, `ft.AsValueString`.
- Переименование текущего типа: `fm.RenameCurrentType(newName)`.
- Удаление в цикле `foreach` по `FilteredElementCollector` запрещено — сначала собрать `ElementId` в список, потом удалять.
- `Element.getBoundingBox(View)` — protected (вызывать `get_BoundingBox(null)`), возвращает `BoundingBoxXYZ`.

## 2. Параметры, типы, значения
```csharp
// создать параметр (Length, тип)
var p = fm.AddParameter("H", GroupTypeId.Geometry, SpecTypeId.Length, false); // false = тип
// Integer: SpecTypeId.Int.Integer; String: SpecTypeId.String.Text
// формула
fm.SetFormula(fm.get_Parameter("R"), "(B - dн) / 2");
// снять формулу (значение станет редактируемым; при необходимости затем fm.Set)
fm.SetFormula(fm.get_Parameter("dн"), null);
// перевести экземплярный параметр в тип (и все формульные, что на него ссылаются!)
fm.MakeType(fm.get_Parameter("H"));
// значение
fm.Set(fm.get_Parameter("Ду"), 50);                        // Integer
fm.Set(fm.get_Parameter("dн"), 60.0 * M);                 // Length → футы
fm.Set(fm.get_Parameter("ADSK_Единица измерения"), "шт"); // String
fm.Set(fm.get_Parameter("ADSK_Количество"), 1.0);         // Number
// цикл по типам
foreach (FamilyType ft in fm.Types)
{
    fm.CurrentType = ft;
    fm.Set(fm.get_Parameter("Ду"), 25);
}
// переименовать типы (текущий)
fm.CurrentType = ft; fm.RenameCurrentType("ПГ 25 (Тип 1)");
```

## 3. Общие параметры из ФОП (по GUID)
```csharp
var app = context.App.Application;
var defs = new Dictionary<string, ExternalDefinition>();
var defFile = app.OpenSharedParameterFile(); // путь: app.SharedParametersFilename
foreach (var g in defFile.Groups)
    foreach (Definition d in g.Definitions)
    {
        var ed = d as ExternalDefinition; if (ed == null) continue;
        if (guid == ed.GUID.ToString()) defs[name] = ed; // искать по GUID!
    }
// добавление: группа «Данные», параметр типа
var fp = fm.AddParameter(defs["ADSK_Марка"], GroupTypeId.Data, false);
// fp.IsShared == true; fp.GUID == GUID из ФОП; fp.StorageType — String/Double/...
```
- Если определения в ФОП нет — создать: `defFile.Groups` → группа → `Definitions.Create(new ExternalDefinitionCreationOptions(name, specTypeId))` (проще подготовить ФОП заранее).
- `app.SharedParametersFilename` — текущий ФОП (может быть на сетевом диске); `OpenSharedParameterFile()` возвращает `DefinitionFile`.

## 4. Геометрия
```csharp
// круглый профиль
var circ = Arc.Create(new XYZ(0, 0, 0), rFeet, 0, 2 * Math.PI, XYZ.BasisX, XYZ.BasisY);
var arr = new CurveArrArray(); var ca = new CurveArray(); ca.Append(circ); arr.Append(ca);
// плоскость: по уровню / по плоскости / по опорной плоскости
SketchPlane sp = SketchPlane.Create(doc, levelId);
SketchPlane spH = SketchPlane.Create(doc, Plane.CreateByNormalAndOrigin(XYZ.BasisZ, new XYZ(0, 0, zFeet)));
SketchPlane spRP = SketchPlane.Create(doc, refPlaneId);
// выдавливание (endOffset — от плоскости эскиза, футы)
Extrusion ext = doc.FamilyCreate.NewExtrusion(true, arr, sp, endOffsetFeet);
// прямоугольник с отверстием: CurveArrArray из 2 контуров (наружный + круг)
// полутор (изгиб): вращение профиля-круга вокруг горизонтальной оси
// профиль — круг в горизонтальной плоскости z=Zc, центр (0,0,Zc); ось — линия вдоль Y через (R,0,Zc)
var axis = Line.CreateBound(new XYZ(R, -200 * M, Zc), new XYZ(R, 200 * M, Zc));
Revolution rev = doc.FamilyCreate.NewRevolution(true, arr2, spH, axis, Math.PI, 2 * Math.PI);
// ВАЖНО: 0..π даёт изгиб ВНИЗ; π..2π — ВВЕРХ (проверено bbox).
```
- `Extrusion.StartOffset/EndOffset` — свойства (футы) и параметры `BuiltInParameter.EXTRUSION_START_PARAM` / `EXTRUSION_END_PARAM` («Начало/Конец выдавливания»).
- Доступ к эскизу: `extrusion.Sketch`, `revolution.Sketch`; `Sketch.GetAllElements()` → `ModelArc`, `ModelLine`, `Dimension` (авто-размеры, отчётные). `Revolution.Axis` — осевая `ModelLine`.
- Опорные плоскости шаблона «Обобщённая модель»: «По центру (Вперед/Назад)» (y=0, нормаль −Y), «Опорная плоскость» (z=0, нормаль +Z), «По центру (Влево/Вправо)» (x=0, нормаль +X). Своя: `doc.FamilyCreate.NewReferencePlane(bubbleEnd, freeEnd, cutVec, view)`, затем `.Name = "..."`. Для горизонтальной плоскости: bubble/free — вдоль X на нужной z, `cutVec = (0,1,0)`; в плане.
- Штатная «заглушка» шаблона — выдавливание 2438×2438×305 (id 1537, z −305..0) + размеры шаблона; не трогать.

## 5. Размеры-ограничения: что работает и что нет (КЛЮЧЕВОЕ)

### Работает (`dim.FamilyLabel = param`, в т.ч. если `param` — формула)
1. **Линейные размеры по рёбрам тел**: `doc.FamilyCreate.NewLinearDimension(view, dimLine, refs)` + `dim.FamilyLabel = param`. Ссылки на рёбра: `edge.Reference` (через `element.get_Geometry(new Options{ ComputeReferences = true, DetailLevel = ViewDetailLevel.Fine })`).
2. **Диаметр — по ДУГЕ ЭСКИЗА** (не по круговому ребру тела!):
   ```csharp
   var arcEl = doc.GetElement(idOfModelArcFromSketch);
   var d = doc.FamilyCreate.NewDiameterDimension(planView, new Reference(arcEl), new XYZ(0, 0, 0));
   d.FamilyLabel = fm.get_Parameter("dн");
   ```
   Один параметр на несколько таких размеров (труба, изгиб, отверстие) — работает.
3. **Радиус изгиба** — линейный размер в **плане** от опорной плоскости x=0 до осевой `ModelLine` эскиза (`revolution.Axis` или `ModelLine` из `Sketch.GetAllElements()`):
   `refs = [rp.GetReference(), new Reference(axisModelLine)]`, `dim.FamilyLabel = R`.
4. **Положение изгиба (вращения) по высоте**: опорная плоскость `Ур_изг` на Z; размер **в виде-фасаде (Elevation)** между «Опорной плоскостью» (z=0) и `Ур_изг` → `FamilyLabel = Z_изг`; эскиз вращения создан на этой опорной плоскости (`SketchPlane.Create(doc, rpZ.Id)`).
   - В плане размер между двумя горизонтальными плоскостями не создаётся (`The direction of dimension is invalid`).
   - Рабочий порядок: создать свою опорную плоскость в отдельной транзакции/после коммита — потом размер; в одной транзакции с только что созданной плоскостью размер может не создаться.
5. **Привязка параметров выдавливания** — надёжнее размеров:
   ```csharp
   var endP = ext.get_Parameter(BuiltInParameter.EXTRUSION_END_PARAM);
   fm.CanElementParameterBeAssociated(endP); // true
   fm.AssociateElementParameterToFamilyParameter(endP, fm.get_Parameter("Z_изг"));
   // снять привязку:
   fm.AssociateElementParameterToFamilyParameter(startP, null);
   // примеры: труба Start → Z_низ (−h), End → Z_изг; пластина Start = 0 (свободен), End → t_пл
   ```
6. **Пластина (симметрия относительно оси)**: два размера от плоскости x=0 до левого и правого рёбер (оба на `A_пл_2 = A_пл / 2`), два — от плоскости y=0 до переднего/заднего рёбер (`B_пл_2 = B_пл / 2`), в плане. Только размер «между рёбрами» без привязки к центру перекашивает пластину.

### НЕ работает / ломается
- **Диаметральные размеры на круговых рёбрах тел** (верхний круг цилиндра, концевое кольцо тора) и размеры на осевой `ModelLine` при наличии «лишних связей»: при смене параметра конфликт → авто-резолвер предупреждений (`DocWarnDialog`, OpenAnyway) **удаляет все размеры с метками**. После каждого изменения параметров проверяй список размеров с метками.
- **Размеры-элементы внутри Sketch** (`Sketch.GetAllElements()` → `Dimension`) вне режима редактирования эскиза не метятся: `dim.FamilyLabel = param` → `InvalidOperationException: This dimension can not be labeled.`
- **`SketchEditScope` в семействе**: `scope.Start(sketchId)` → `ArgumentException: document is not a project document.` (работает только в проекте).
- **Авто-размеры эскиза** (в `Sketch.GetAllElements()`, значения 0/30/75/200…) — отчётные, не ограничения: следуют за геометрией; удалять не обязательно.

### Проверка параметризации (обязательна)
- Сменить тип/параметр → сверить `bbox` тел с ожидаемым; затем вернуть обратно.
- `bbox` тора/скруглений из-за тесселяции может недотягивать ~1–2 мм (398,6 вместо 400) — допуск 2 мм; для сверки формы надёжнее экспорт вида (`export_view_image`).
- После серии изменений: `foreach (Dimension d in ...) if (d.FamilyLabel != null) ...` — убедиться, что размеры живы.

## 6. Типовой порядок сборки семейства (как в «Проходке Гусак»)
1. Шаблон «Обобщённые модели» (или свой `.rft`).
2. Параметры: `Ду` (Integer), `Тип` (Integer), `dн`, `B`, `R`, `H`, `h`, `A_пл`, `B_пл`, `t_пл`, `Отверстий`, служебные `Z_изг`, `Z_низ`, `A_пл_2`, `B_пл_2`.
3. Формулы: `R = (B − dн)/2`; `Z_изг = H − h − R − dн/2`; `Z_низ = −h`; `A_пл_2 = A_пл/2`; `B_пл_2 = B_пл/2`.
4. Типы: создать все, заполнить (`dн`, `B` — явными значениями; `H`, `h`, `A`, `B`, `t` — значения по умолчанию; `Ду`/`Тип` — справочно).
5. Геометрия: труба (выдавливание круга, `EndOffset→Z_изг`, `StartOffset→Z_низ`), изгиб (вращение на опорной плоскости `Ур_изг`), пластина (выдавливание прямоугольника с круглым отверстием; `Start=0`, `End→t_пл`).
6. Ограничения: Ø по дугам эскизов (`dн`) ×3, `R` (плоскость→ось), `Z_изг` (плоскость↔плоскость в фасаде), `A/2` и `B/2` (плоскость→ребро в плане ×4).
7. Заполнить/проверить все типы; очистить служебное; при необходимости — ADSK-параметры.

## 7. Ошибки и их лечение
| Симптом | Причина / лечение |
|---|---|
| `The name of the fillPattern already exists` | имя штриховки занято → новое имя или удалить старую |
| `The element id must represent a valid FillPatternElement` | ссылка на удалённую штриховку → пересоздать/назначить заново |
| `The FillPattern target must be a drafting pattern` | `SurfaceBackgroundPatternId` принимает только `Drafting` → оставить сплошную заливку/фон |
| `There is no current type` | у семейства нет типа → `fm.NewType(...)` |
| `A sub-transaction can only be active inside an open Transaction` | `fm.CurrentType = ft` вне транзакции → обернуть в транзакцию |
| `The iterator cannot proceed due to changes...` | удаление во время обхода коллекции → собрать `ElementId` заранее |
| `This dimension can not be labeled` | размер эскиза не метится → создавать размер на рёбрах тела или на дуге эскиза |
| `document is not a project document` | `SketchEditScope` в семействе недоступен |
| Размеры с метками исчезли после смены типа | конфликт ограничений, резолвер удалил → пересобрать (дуги эскиза + привязки `EndOffset` + плоскости) |
| «Несовместимые единицы» в формуле | Длина↔Число → `/ 1 мм`, `* 1 мм` |
| «Неверное использование логических выражений» | сравнение текстов в `if` → сравнивай числа |
| Семейство мигает/пустое в 3D или не видно штриховку | стиль вида «Реалистичный»/«Окраска» — штриховки не рисуются; переключить на «Скрыть линии» (`HLR`) |
| `Document.Create can only be used with project documents` | в редакторе семейств для вложенных экземпляров использовать `doc.FamilyCreate.NewFamilyInstance(...)` |
| `SolidSolidCutUtils.AddCutBetweenSolids` → `ArgumentException` | в обычном `.rfa` не работает; использовать `doc.CombineElements(CombinableElementArray)` |
| Откат транзакции (`DocWarnDialog`) при размерах на концентрических кругах | полный круг `0..2π` разбивается в эскизе на 2 `ModelArc` одного радиуса — брать `arcs.First()` (max R) и `arcs.Last()` (min R) |

---

## 8. Продвинутые рецепты ИОС (проверено в Revit 2025 на муфте Грувлок LOD 400)

### 8.1. Программный импорт CSV-таблицы выбора (`FamilySizeTableManager`)
```csharp
var famId = doc.OwnerFamily.Id;
if (FamilySizeTableManager.GetFamilySizeTableManager(doc, famId) == null)
    FamilySizeTableManager.CreateFamilySizeTableManager(doc, famId);
var stm = FamilySizeTableManager.GetFamilySizeTableManager(doc, famId);
var errInfo = new FamilySizeTableErrorInfo();
bool ok = stm.ImportSizeTable(doc, csvPath, errInfo); // CSV: DN##length##millimeters, MassKg##number##general
var tables = stm.GetAllSizeTableNames();
```
- Для трубных фитингов `Номинальный диаметр` делается **параметром экземпляра**, а таблица (`Таблица_выбора`) — текстовым параметром типа; все зависимые параметры вычисляются формулой `size_lookup(Таблица_выбора, "Столбец", 100 мм, Номинальный диаметр)`.

### 8.2. Создание и связывание трубных коннекторов (`ConnectorElement`)
```csharp
// На семействе включить режим диаметра для круглых соединителей (0=Radius, 1=Diameter):
doc.OwnerFamily.get_Parameter(BuiltInParameter.FAMILY_ROUNDCONNECTOR_DIMENSIONTYPE)?.Set(1);

// Создать 2 трубных соединителя на плоских торцевых гранях (PlanarFace.Reference):
var c1 = ConnectorElement.CreatePipeConnector(doc, PipeSystemType.Fitting, faceNegX.Reference);
var c2 = ConnectorElement.CreatePipeConnector(doc, PipeSystemType.Fitting, facePosX.Reference);
c1.SetLinkedConnectorElement(c2); // связывание (не ConnectTo!)

foreach (var c in new[] { c1, c2 }) {
    fm.AssociateElementParameterToFamilyParameter(
        c.get_Parameter(BuiltInParameter.CONNECTOR_DIAMETER),
        fm.get_Parameter("Номинальный диаметр"));
    var pDir = c.get_Parameter(BuiltInParameter.RBS_PIPE_FLOW_DIRECTION_PARAM);
    if (pDir != null && !pDir.IsReadOnly) pDir.Set((int)FlowDirectionType.Bidirectional);
}
```

### 8.3. Кольца (два концентрических круга в одном эскизе)
- В Revit каждый полный круг (`Arc.Create(..., 0, 2 * Math.PI, ...)`) в эскизе хранится как **две полуокружности `ModelArc` одинакового радиуса**.
- При сортировке по убыванию радиуса `arcs[0]` и `arcs[1]` — две половинки **наружного** круга. Для простановки наружного и внутреннего диаметра брать **`arcs.First()`** (max R) и **`arcs.Last()`** (min R, проверив `Math.Abs(rMax - rMin) > 0.0005`).

### 8.4. Выборочное вырезание полостью (`Void`) в обычном `.rfa`
- `SolidSolidCutUtils.AddCutBetweenSolids` работает только в проекте и концептуальных/адаптивных семействах; в обычном `.rfa` кидает `ArgumentException`.
- Для выборочного вырезания (например, разрезать корпус полумуфт на 2 части с зазором, не затрагивая манжету EPDM и `Coarse`-оболочку) использовать **`doc.CombineElements(CombinableElementArray)`**:
```csharp
var arr = new CombinableElementArray();
arr.Append(extMain); arr.Append(extRib); arr.Append(extKeyL); arr.Append(extKeyR);
arr.Append(voidSplit); // полость NewExtrusion(false, ...)
doc.CombineElements(arr);
```

### 8.5. Симметричная параметризация многоугольника (6-гранной гайки)
- Линейные размеры по `ModelLine` эскиза многоугольник не масштабируют, а размер между противоположными гранями без привязки к центру уводит гайку в сторону.
- Надёжный приём (точность `0.00 мм` на M10–M16):
  1. В отдельной транзакции создать 2 диагональные опорные плоскости через `(0, 0)` под углами граней (`30°` и `150°`), закрепить `Pinned = true` (вместе с центральной `X = 0` получается 3 оси симметрии).
  2. На 6 вертикальных гранях призмы (`PlanarFace.Reference`, где `|FaceNormal.Z| < 0.1`) повесить 6 линейных размеров от соответствующей параллельной центральной опорной плоскости с меткой `ПолS_гайки = S / 2`.

### 8.6. Вложенное необщее семейство: размещение и привязка через API
- Размещение в редакторе семейств — **только `doc.FamilyCreate.NewFamilyInstance(...)`** (не `doc.Create`).
- Привязка к опорным плоскостям родителя:
```csharp
var refX = fi.GetReferences(FamilyInstanceReferenceType.CenterLeftRight).FirstOrDefault();
var refY = fi.GetReferences(FamilyInstanceReferenceType.CenterFrontBack).FirstOrDefault();
if (refX != null) doc.FamilyCreate.NewAlignment(planView, rpX0.GetReference(), refX);
if (refY != null) doc.FamilyCreate.NewAlignment(planView, targetRp.GetReference(), refY);
```
- Передача параметров из родителя во вложенное: `fm.AssociateElementParameterToFamilyParameter(fi.LookupParameter("d_болта"), fm.get_Parameter("Диаметр болта"))`.

### 8.7. Уровни детализации (`FamilyElementVisibility`) и предпросмотр в 3D
```csharp
var visFine = new FamilyElementVisibility(FamilyElementVisibilityType.Model) {
    IsShownInCoarse = false, IsShownInMedium = false, IsShownInFine = true
};
var visCoarse = new FamilyElementVisibility(FamilyElementVisibilityType.Model) {
    IsShownInCoarse = true, IsShownInMedium = true, IsShownInFine = false
};
extDetail.SetVisibility(visFine);
extSimple.SetVisibility(visCoarse);

// Включить предпросмотр видимости в 3D-виде редактора семейств (убирает наложение Coarse и Fine):
if (v3d.TemporaryViewModes.IsValidState(PreviewFamilyVisibilityMode.On))
    v3d.TemporaryViewModes.PreviewFamilyVisibility = PreviewFamilyVisibilityMode.On;
```

### 8.8. Светильники с каталогами `.txt` и фотометрией `.ies` (`PhotometricWeb`): диагностика и починка (проверено в Revit 2023 на 23 семействах ASTZ)

1. **Главная причина ошибки «Не удалось применить параметры семейства» → «Не удалось сформировать тип»:**
   - При загрузке типоразмера из каталога `.txt` со столбцом `Файл фотометрической сетки##OTHER##` в режиме `PhotometricWeb` Revit жёстко проверяет наличие указанного `.ies`-файла на диске.
   - Если `.ies` отсутствует по указанному пути (не развёрнута база, опечатка в имени, другой ПК без локальной папки `C:\ProgramData\Autodesk\IES\...`), Revit роняет создание типоразмера целиком, даже если геометрия и формулы семейства исправны.
   - **Корпоративное решение с реальными КСС (`PhotometricWeb`):** хранить полную базу `.ies` в единой сетевой (например, `P:\...\IES\...`) или стандартизированной локальной папке, прописать этот путь во всех `.txt` и базовом типе `.rfa`, и программно проверить существование (`Test-Path` / `File.Exists`) для **100% строк** каталога (`missing = 0`).

2. **Типовые скрытые дефекты в оригинальных библиотеках производителей:**
   - **Битые ссылки на `.ies` в родных каталогах `.txt`:** опечатки в артикулах (`041` вместо `141`), кириллица `ДВО`/`ДБО` вместо латиницы `DVO`/`DBO`, неразрывные пробелы `\u00A0`, пропущенные слова в имени файла — выявлять и сопоставлять по нормализованному артикулу/мощности/CRI.
   - **Латинские буквы-двойники в имени `.rfa`:** например, латинская `C` вместо кириллической `С` (`ДCО33...rfa` vs `ДСО33...txt`) — визуально имена одинаковы, но Revit не подхватывает каталог `.txt`.
   - **Пустые ячейки в числовых столбцах `.txt`:** любая пустая ячейка в столбце без `##OTHER##` (например, `ASTZ_Световой поток##ELECTRICAL_LUMINOUS_FLUX##LUMENS`) вызывает модальный диалог `Введите значение или формулу, начинающуюся с «=»` и срывает загрузку типа.
   - **Рассинхрон параметров `.txt` и `.rfa`:** если в `.rfa` выключен источник света (`LightFamily.GetLightFamily(fdoc)` бросает `ArgumentException`), столбцы `Световой поток`, `Мощность`, `Исходная цветовая температура` в `.txt` выдают предупреждения; отсутствующий пользовательский параметр из `.txt` нужно добавить в `.rfa`.
   - **Параметры под формулами-константами:** текстовые параметры (`Описание`, `IP Class` и т.п.), заданные в `.rfa` строковой формулой, не ломают загрузку, но каталог `.txt` не может их переопределить.

3. **Обязательный автотест светильников в проекте (`execute_csharp`):**
   - Обычный `LoadFamilySymbol` может вернуть `true` даже при скрытой ошибке формирования типа.
   - Проверять загрузку **нескольких типоразмеров с разными габаритами** (`##LENGTH##`) из каждого `.txt` внутри откатываемой транзакции: подписка на `app.FailuresProcessing` → `Doc.LoadFamilySymbol(rfaPath, typeName, out sym)` → `sym.Activate()` → размещение (для non-hosted) → `Doc.Regenerate()`.
   - Критерий приёмки: **`0 Error`, `0 Warning`, `0 Dialogs`**; после пересохранения `.rfa` в целевой версии Revit удалять резервные файлы `*.000x.rfa`.

### 8.9. Продвинутая параметризация арматуры через Revit API: профили, вращение соединителей, закрепление осей и гибридные ветки (проверено в Revit 2021–2025)

1. **Параметрические профили (`Профили.rft`) вместо размеров на 3D-эскизах сдвигов:**
   - Вместо попыток навесить `NewDiameterDimension` на эскиз `Sweep` в наклонной/вращающейся плоскости создавай лёгкие вложенные семейства категории `Профили`:
     - **`Профиль_Круг.rfa`** — две дуги `DetailArc` с `NewDiameterDimension` на параметр типа `D` (поддерживает все цилиндры и `Void`-вырезы резьбы).
     - **`Профиль_Шестигранник.rfa`** — правильный шестигранник на 6 опорных плоскостях (`±SW/2`, `±SW/√3`, `±SW/(2√3)`), управляемый одним параметром `SW` (под ключ).
   - Подставляй их в `NewSweep(..., app.Create.NewFamilySymbolProfile(sym), ...)` и привязывай `sym.LookupParameter("D")` / `"SW"` к параметрам родителя (`К1`, `Gp`, `SW1`, `SW2`). Диаметры и грани гаек перестраиваются под любым углом с точностью `0.00 мм` и не зависят от видов.

2. **Стабильное вращение `ReferenceLine` вместе с `ConnectorElement` (`0° ↔ 90°`):**
   - Угловой размер напрямую к `ReferencePlane` в API часто падает на «Зависимости не выполняются» при проходе через `0°`/`90°`.
   - Рабочая схема: отдельная **закреплённая (`Pinned = true`) опорная линия-база**, порядок ссылок в `NewAngularDimension(view, arc, ref1, ref2)` строго **против часовой стрелки** (`StartAngle → EndAngle`), и `Sweep` по вращаемой `ReferenceLine` с `ConnectorElement` на его торцевой грани (`PlanarFace`). При изменении угла (`90° ↔ 0°`) соединитель автоматически поворачивается вместе с патрубком (и координаты, и вектор `BasisZ`).

3. **Обязательное закрепление центральных плоскостей (`rpLR.Pinned = true; rpFB.Pinned = true`):**
   - В типовом шаблоне `Метрическая система, типовая модель.rft` центральные опорные плоскости по умолчанию **не закреплены** (`Pinned = false`). При одновременном изменении длины (`L1`) и угла (`Угол 1`) решатель Revit может сдвинуть само начало координат вместо периферийной плоскости. Всегда закрепляй `rpLR` и `rpFB` в начале построения.

4. **Развязка вращаемой и неподвижной веток в точке `(0, 0)`:**
   - Если неподвижный патрубок (`+X`) строится `ReferenceLine` от `(0, 0)`, то вращаемая ветка при выходе на `-X` становится с ним коллинеарной, и решатель «склеивает» их зависимости (вызывая ошибку на формульных параметрах `L1`, `L2`, `L3`).
   - Решение: неподвижный участок от центра делать выдавливанием `Extrusion` на плоскости `YZ` (`EndOffset → L1`, диаметр на дуги в виде `Слева`), а остальные неподвижные участки привязывать к чистой сетке `ReferencePlane` (`rpL1`, `rpL2`, `rpL3`, `rpA`) без дублирующих размеров длины по самой `ReferenceLine`.

5. **Гибридная схема для дискретных поворотов без соединителя (`Угловой / Аксиальный`):**
   - Если элемент занимает только 2 дискретных положения (`0°` и `90°`) и не несёт на себе соединитель (например, шток/колпачок/термоголовка клапана), две ортогональные ветки на `ReferencePlane` с видимостью от угла (`Шток_верт = Угол 1 > 45°`, `Шток_акс = not(Шток_верт)`) работают на 100% надёжно без риска зеркального переворота углового размера при резком скачке на `90°`.

6. **Порядок добавления параметра типа вложенного семейства (`FamilyType`):**
   - Параметр выбора типоразмера вложенного семейства (`fm.AddParameter(name, group, category, isInstance)`) можно добавлять **только после** `LoadFamily` хотя бы одного вложенного семейства той же категории — иначе `AddParameter` падает с `InvalidOperationException: Document regeneration failed`.
   - При пересоздании семейства из Revit 2021+ не использовать `ELEM_TYPE_PARAM.Set(familyParameter.Id)` (портит `FamilySymbol` экземпляра).
