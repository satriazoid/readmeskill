# readme-writing-capitalpluse - Навык написания README

> Навык в одном файле (`SKILL.md`) для написания README.md по двум структурам: README портала (Type 1) и README подпроекта (Type 2).

[![Format](https://img.shields.io/badge/Format-SKILL.md-blue.svg)](https://code.claude.com/docs/en/skills)
[![Agent](https://img.shields.io/badge/Agent-Codex,_Cursor,_Grok,_OpenCode,_pi,_Antigravity,_Claude_Code-green.svg)](https://github.com/satriazoid/readmeskill#installation)
[![Release](https://img.shields.io/badge/Release-v0.5.0-blue.svg)](https://github.com/satriazoid/readmeskill/releases)

[English](../readme.md) · [中文](readme.zh.md) · [Bahasa Indonesia](readme.id.md) · [Bahasa Melayu](readme.ms.md) · [日本語](readme.ja.md) · [Français](readme.fr.md) · [العربية](readme.ar.md) · **Русский** · [English (AU)](readme.au.md)

## Файлы

| Файл | Содержание |
|---|---|
| `SKILL.md` | Определение навыка: frontmatter + When to Use, Prerequisites, два типа README, Procedure, Results Table Rules, Skeleton, Pitfalls, Verification, Languages |
| `readme.md` | README на английском (по умолчанию) |
| `docs/readme.zh.md`, `docs/readme.id.md`, `docs/readme.ms.md`, `docs/readme.ja.md`, `docs/readme.fr.md`, `docs/readme.ar.md`, `docs/readme.ru.md`, `docs/readme.au.md` | Этот README на китайском, индонезийском, малайском, японском, французском, арабском, русском и австралийском английском |

## Установка

Навык - это один файл Markdown. Скопируйте `SKILL.md` в папку навыков, которую сканирует ваш агент; файлы `docs/readme.*.md` - только документация и никогда не загружаются.

| Агент | Папка навыков |
|---|---|
| Codex CLI | `~/.agents/skills/` (рекомендуется) или `~/.codex/skills/` (устаревшая) |
| Claude Code | `~/.claude/skills/` - не читает `~/.agents/skills` |
| Cursor, Grok | `~/.cursor/skills/`; оба также читают `~/.agents/skills` |
| OpenCode | `~/.config/opencode/skills/`; также читает `~/.agents/skills` и `~/.claude/skills` |
| pi | `~/.pi/agent/skills/`; также читает `~/.agents/skills` |
| Antigravity CLI | `~/.gemini/config/skills/` или `~/.gemini/skills/`; также читает `~/.agents/skills` |
| Агент без загрузки SKILL.md | вставьте тело `SKILL.md` в `AGENTS.md`, `CLAUDE.md` или `.cursor/rules/` |

Windows (PowerShell), общая папка:

```powershell
$dir = "$env:USERPROFILE\.agents\skills\readme-writing-capitalpluse"
New-Item -ItemType Directory -Force -Path $dir | Out-Null
Invoke-WebRequest "https://raw.githubusercontent.com/satriazoid/readmeskill/main/SKILL.md" -OutFile "$dir\SKILL.md"
```

macOS / Linux:

```bash
mkdir -p ~/.agents/skills/readme-writing-capitalpluse
curl -fsSL https://raw.githubusercontent.com/satriazoid/readmeskill/main/SKILL.md \
  -o ~/.agents/skills/readme-writing-capitalpluse/SKILL.md
```

Claude Code нужна вторая копия:

```bash
mkdir -p ~/.claude/skills/readme-writing-capitalpluse
curl -fsSL https://raw.githubusercontent.com/satriazoid/readmeskill/main/SKILL.md \
  -o ~/.claude/skills/readme-writing-capitalpluse/SKILL.md
```


Уровень проекта: положите тот же файл в `.agents/skills/readme-writing-capitalpluse/SKILL.md` в корне репозитория; Claude Code читает там `.claude/skills/`, Codex также читает `.codex/skills/`, а Cursor и Grok читают `.cursor/skills/`.

Шаги:

1. Выполните команду для вашего агента и ОС.
2. Перезагрузите агента. Claude Code и OpenCode следят за своими папками навыков и подхватят файл; Codex и Cursor могут потребовать перезапуска, чтобы показать его.
3. Убедитесь, что файл начинается с `name: readme-writing-capitalpluse`. `description` - то, по чему агент сопоставляет задачи, поэтому оставьте её без изменений.

Чтобы зафиксировать release вместо следования за `main`, замените `main` в URL на текущий тег `v0.5.0` (`v0.4.0` и `v0.4.1` тоже можно фиксировать). Тот же файл приложен к release v0.5.0: https://github.com/satriazoid/readmeskill/releases/download/v0.5.0/SKILL.md. Обновление: снова выполните ту же команду; `-OutFile` и `-o` перезаписывают существующий файл.

Ручной способ: откройте https://github.com/satriazoid/readmeskill/blob/main/SKILL.md, нажмите Raw и сохраните страницу как `SKILL.md` в папке выше.

Навыку не нужны скрипты, пакеты или shell-команды.

## 1. Содержание навыка (`SKILL.md`)

Навык охватывает две схемы README:

| Тип | Где применяется | Ключевые признаки |
|---|---|---|
| Type 1 (портал) | `readme.md` в корне | таблица `## Project` с папками, `## N.` на каждый подпроект, `### N.1 Actual Results`, ссылка на вложенный README, `**Tools**` |
| Type 2 (подпроект) | readme в каждой папке | `## Files`, разделы `###` с деталями, `## N. Actual Results`, Dependencies |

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
| Frontmatter | `name`, `description` (**79 символов**), `platforms` полностью |
| Antitextai `verify --strict` | не проверено в этой сессии (команда не выполнялась) |
| Размер | **22 878 байт** (`SKILL.md`, v0.5.0); `readme.md` **6 910 байт** |
| Релиз | тег **v0.5.0** запушен; GitHub Release опубликован **2026-12-25** с ассетом `SKILL.md` (**22 878 байт**) |
| Docs | 8 вариантов в `docs/`, все цели переключателя языка существуют |
| Статус установки | активен в `~/.claude/skills/readme-writing-capitalpluse/` и `~/.config/opencode/skills/readme-writing-capitalpluse/` |

## Структура папок

```
readmeskill/
├── SKILL.md
├── readme.md
└── docs/
    ├── readme.zh.md
    ├── readme.id.md
    ├── readme.ms.md
    ├── readme.ja.md
    ├── readme.fr.md
    ├── readme.ar.md
    ├── readme.ru.md
    └── readme.au.md
```

## Примечания

- Это пакет навыка, а не репозиторий анализа; этот README является адаптацией Type 2 и описывает содержимое папки.
- Модель не запускалась, поэтому раздел "Фактические результаты" содержит результаты реальных проверок.
- Языки: English (`readme.md`, по умолчанию), Chinese (`docs/readme.zh.md`), Indonesian (`docs/readme.id.md`), Melayu (`docs/readme.ms.md`, опционально), Japanese (`docs/readme.ja.md`), French (`docs/readme.fr.md`), Arabic (`docs/readme.ar.md`), Russian (`docs/readme.ru.md`), English Australia (`docs/readme.au.md`, опционально).
