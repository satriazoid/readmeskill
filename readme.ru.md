# readme-writing-capitalpluse - Навык написания README

> Навык в одном файле (`SKILL.md`) для написания README.md по двум структурам: README портала (Type 1) и README подпроекта (Type 2).

[![Format](https://img.shields.io/badge/Format-SKILL.md-blue.svg)](https://code.claude.com/docs/en/skills)
[![Agent](https://img.shields.io/badge/Agent-OpenCode-green.svg)](https://opencode.ai/)

## Файлы

| Файл | Содержание |
|---|---|
| `SKILL.md` | Определение навыка: frontmatter + When to Use, Prerequisites, два типа README, Procedure, Results Table Rules, Skeleton, Pitfalls, Verification, Languages |
| `readme.md` | README на английском (по умолчанию) |
| `readme.zh.md`, `readme.id.md`, `readme.ja.md`, `readme.fr.md`, `readme.ar.md`, `readme.ru.md` | Этот README на китайском, индонезийском, японском, французском, арабском и русском |

## 1. Содержание навыка (`SKILL.md`)

Навык охватывает две схемы README:

| Тип | Где применяется | Ключевые признаки |
|---|---|---|
| Type 1 (портал) | `readme.md` в корне | таблица `## Project` с папками, `## N.` на каждый подпроект, `### N.1 Actual Results`, ссылка на вложенный README, `**Tools**` |
| Type 2 (подпроект) | readme в каждой папке | `## Notebook`/`## File`, `Alur analisis:`, разделы `###` с деталями, `## N. Actual Results`, Dependencies |

Разделы навыка:

0. Frontmatter (`name`, `description`, `platforms`, `metadata`)
1. When to Use и Prerequisites
2. Structure Overview (Type 1) + Sub-project README (Type 2)
3. Procedure для каждого типа и критерий готовности
4. Results Table Rules
5. Skeleton для Type 1 и Type 2
6. Pitfalls и Verification
7. Languages и Localization

Главное правило: в каждом README обязателен раздел `Actual Results` с реальными числами (без placeholders), ключевые значения выделены жирным с датой и источником, а неудачи описаны как есть.

## 2. Фактические результаты

Реальные проверки `SKILL.md` (не placeholders):

| Пункт | Значение |
|---|---|
| Формат файла | один SKILL.md, тот же приём, что и у `antitextai` |
| Frontmatter | `name`, `description` (**57 символов**, меньше 60), `platforms` полностью |
| Antitextai `verify --strict` | **0 dirty** для v0.1.0 и v0.2.0 |
| Размер | 12 497 байт (v0.1.0); 13 462 байта (v0.2.0) |
| Статус установки | активен в `~/.config/opencode/skills/readme-writing-capitalpluse/` |

## Структура папок

```
readmeskill/
├── SKILL.md
├── readme.md
├── readme.zh.md
├── readme.id.md
├── readme.ja.md
├── readme.fr.md
├── readme.ar.md
└── readme.ru.md
```

## Примечания

- Это пакет навыка, а не репозиторий анализа; этот README является адаптацией Type 2 и описывает содержимое папки.
- Модель не запускалась, поэтому раздел "Фактические результаты" содержит результаты реальных проверок.
- Языки: English (`readme.md`, по умолчанию), Chinese (`readme.zh.md`), Indonesian (`readme.id.md`), Japanese (`readme.ja.md`), French (`readme.fr.md`), Arabic (`readme.ar.md`), Russian (`readme.ru.md`).
