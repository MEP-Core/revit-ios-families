# Revit ИОС — скилл для создания и проверки инженерных семейств (RFA)

Готовый скилл (база знаний, стандарты, чек-листы и проверенные рецепты Revit API) для ИИ-ассистентов по разработке, параметризации и аудиту инженерных семейств **Autodesk Revit** разделов **ИОС (ОВ, ВК, ТМ, ЭОМ, СС)**: фитинги, арматура, проходки, оборудование, приборы, датчики, светильники.

> ### ⬇️ Скачать скилл
>
> **[Скачать ZIP-архив (`revit-ios-families-main.zip`)](https://github.com/MEP-Core/revit-ios-families/archive/refs/heads/main.zip)**
>
> Или клонировать через Git:
> ```bash
> git clone https://github.com/MEP-Core/revit-ios-families.git
> ```

---

## Что с этим делать (установка за 1 минуту)

### Способ 1 — самый простой (через вашего ИИ-ассистента)
Не нужно искать системные папки вручную — ваш ИИ всё сделает сам:
1. Скачайте **[ZIP-архив](https://github.com/MEP-Core/revit-ios-families/archive/refs/heads/main.zip)** и распакуйте его в любую удобную папку.
2. Скопируйте путь к распакованной папке (например, `C:\Users\...\Downloads\revit-ios-families-main`).
3. Отправьте вашему ИИ-ассистенту сообщение:
   > *«Установи этот скилл себе: `<вставьте путь к папке>`»*
   
   *(Если у вашего ИИ есть доступ в интернет, можно просто отправить ссылку: «Установи скилл из репозитория https://github.com/MEP-Core/revit-ios-families».)*

Ассистент сам скопирует файлы в свою папку `skills` и подключит скилл.

### Способ 2 — вручную
1. Скачайте **[ZIP-архив](https://github.com/MEP-Core/revit-ios-families/archive/refs/heads/main.zip)** и распакуйте его.
2. Переименуйте папку `revit-ios-families-main` в **`revit-ios-families`** (если клонировали через `git clone`, она уже называется правильно).
3. Просто перенесите папку **`revit-ios-families`** в папку **`skills`** вашего ИИ-ассистента — внутри должны лежать `SKILL.md` и папка `references/`.

Где обычно находится папка `skills` (путь зависит от вашего ИИ-инструмента):
- **Antigravity:** `~/.gemini/config/skills/` (Windows: `%USERPROFILE%\.gemini\config\skills\`)
- **Claude Code:** `~/.claude/skills/` или `<проект>/.claude/skills/`
- **Cursor:** `~/.cursor/skills/` или `<проект>/.cursor/skills/`
- **Codex:** `~/.codex/skills/`

После добавления откройте новый чат — скилл начнёт применяться автоматически при задачах по семействам ИОС (в начале ответа появится метка `[Скилл: Revit ИОС]`).

### Работа напрямую с Revit
Скилл полезен **как база знаний и чек-лист** при ручной сборке семейств, а в связке с кодовым доступом к **Revit API** (например, через [Revit SEP](https://github.com/MEP-Core/Skill-Execution-Protocol) или другой C#-раннер) позволяет автоматически строить геометрию, параметры, таблицы выбора CSV и коннекторы прямо в открытом Revit (**проверено на Revit 2021, Revit 2023 и Revit 2025**).

---

## Примеры запросов после установки

- *«Сделай фитинг LOD 400 (муфту Грувлок) с таблицей выбора CSV и связанными трубными коннекторами»*
- *«Добавь в открытое семейство общие параметры ADSK из подключённого ФОП и настрой формулы»*
- *«Проверь коннекторы, Part Type, уровни детализации и перестроение всех типоразмеров»*
- *«Заполни параметры открытого семейства светильника по карточке производителя»*

---

## Что внутри

| Файл | Назначение |
|---|---|
| [`SKILL.md`](./SKILL.md) | Главный рабочий процесс, ключевые правила ИОС и чек-листы перед сдачей семейства |
| [`references/mep-connectors-and-routing.md`](./references/mep-connectors-and-routing.md) | Трубные/воздуховодные соединители, потоки, КМС/потери давления, `Part Types`, настройки трассировки и разделение систем |
| [`references/parameters-and-types.md`](./references/parameters-and-types.md) | Тип vs экземпляр, синтаксис формул, общие параметры ADSK/ФОП, CSV-таблицы выбора (`size_lookup`), каталоги `.txt`, вложенные семейства |
| [`references/hosting-planes-rotation-ugo.md`](./references/hosting-planes-rotation-ugo.md) | Основы размещения, опорные плоскости (`IsReference`), стабильное вращение, уровни детализации (`Coarse`/`Medium`/`Fine`) и УГО |
| [`references/materials-tags-schedules.md`](./references/materials-tags-schedules.md) | Материалы, 3D/2D-штриховки (`HLR`), марки, спецификации и фильтры |
| [`references/revit-api-recipes.md`](./references/revit-api-recipes.md) | Проверенные C#-рецепты для Revit API: геометрия, размеры-ограничения, импорт CSV, `ConnectorElement`, `CombineElements`, частые ошибки |
| [`references/examples-and-sources.md`](./references/examples-and-sources.md) | Разбор практического примера («Проходка Гусак») и список первоисточников |
