---
title: LoreCraft
description: Минималистичный офлайн-редактор нарратива для игр и построения миров.
heroImage: ../../images/lorecraft-mascot.png
type: Проект
status: В разработке
category: Проекты
tags:
  - Project
---
**LoreCraft** — нативный десктопный редактор нарратива для игр и построения миров от [D-Core Labs](d-core-labs.md). Написан на чистом Rust, работает офлайн, а проекты сохраняются в читаемый JSON-формат `.lorecraft`.

Текущая версия — **v0.1.0** (MVP 5.0 Core). В неё входят планирование истории, написание диалогов и ветвящиеся плейтесты в локальном рабочем пространстве.

![LoreCraft, тёмная тема](images/lorecraft-hero-dark.png)

## Возможности

### Сюжетный холст

Вертикальная сюжетная ось с параллельными актами глав под титульной страницей. Типы узлов: Title Page, Chapter, Scene, Dialogue, Choice, Option, State, Quest, Jump, End и TODO.

### Диалоги и ветвление

Диалоговые строки редактируются прямо на холсте, а для длинных сцен есть Focus Mode (`F11`). Варианты выбора поддерживают режимы Merge и Branch с `redirect_target`.

![Focus Mode для диалогов](images/lorecraft-dialogue-focus.png)

### Режимы письма

К узлам можно прикреплять крылья Lore, Gameplay и Reference. Есть Reading Mode (`F10`), плоское дерево с поиском, сворачиванием и переименованием (`F2`), а также Story Bible.

### Персонажи и плейтесты

Записи персонажей с редактором иконок 16×16. Playtest v2 запускается по `F5` и `F6`.

![Playtest v2](images/lorecraft-playtest.png)

### Работа с проектом

Undo и redo (`Ctrl+Z` / `Ctrl+Y`), атомарные сохранения, резервные копии `.bak` и восстановление после сбоев.

### Внешний вид и язык

Тёмная и светлая (Paper) темы, интерфейс на английском и русском.

![Светлая тема Paper](images/lorecraft-theme-paper.png)

### Экспорт

Fountain, JSON проекта без потерь, типизированный JSON для движков, Markdown и обычный текст.

## Рабочее пространство

| Крейт | Назначение |
| --- | --- |
| `lorecraft-core` | Домен, layout, валидация и экспорт на чистом Rust |
| `lorecraft-ui` | Нативное приложение на eframe/egui |
| `lorecraft-cli` | Валидация, статистика и экспорт из командной строки |
| `lorecraft-mcp` | Read-only MCP-сервер с `lorecraft_validate`, `lorecraft_stats` и `lorecraft_export` |

## Быстрый старт

```powershell
cargo run
cargo test --workspace
```

CLI работает с сохранённым проектом:

```powershell
cargo run -p lorecraft-cli -- validate story.lorecraft
cargo run -p lorecraft-cli -- stats story.lorecraft --json
cargo run -p lorecraft-cli -- export story.lorecraft --format markdown --output story.md
```

MCP-сервер запускается как stdio-процесс:

```powershell
cargo run -q -p lorecraft-mcp
```

## Статус и планы

- **v0.1.0** — текущая версия с сюжетным холстом, диалогами, плейтестами и экспортом.
- **0.2.0** — планируются медиа- и аннотационные узлы: Image, Drawing и Comment.
- **LoreHarness** — будущий сопутствующий инструмент.

## Ссылки

- [Репозиторий LoreCraft](https://github.com/dcore-labs/LoreCraft)
- Лицензия: MIT OR Apache-2.0.
