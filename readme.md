# readme-writing-capitalpluse - README Writing Skill

> Single-file skill (`SKILL.md`) for writing README.md in two layouts: portal README (Type 1) and sub-project README (Type 2).

[![Format](https://img.shields.io/badge/Format-SKILL.md-blue.svg)](https://code.claude.com/docs/en/skills)
[![Agent](https://img.shields.io/badge/Agent-Codex,_Cursor,_Grok,_OpenCode,_pi,_Antigravity,_Claude_Code-green.svg)](https://github.com/satriazoid/readmeskill#installation)
[![Release](https://img.shields.io/badge/Release-v0.4.0-blue.svg)](https://github.com/satriazoid/readmeskill/releases)

**English** · [中文](docs/readme.zh.md) · [Bahasa Indonesia](docs/readme.id.md) · [日本語](docs/readme.ja.md) · [Français](docs/readme.fr.md) · [العربية](docs/readme.ar.md) · [Русский](docs/readme.ru.md)

## Files

| File | Contents |
|---|---|
| `SKILL.md` | Skill definition: frontmatter + When to Use, Prerequisites, two README types, Procedure, Results Table Rules, Skeletons, Pitfalls, Verification, Languages |
| `readme.md` | English README (default) |
| `docs/readme.zh.md`, `docs/readme.id.md`, `docs/readme.ja.md`, `docs/readme.fr.md`, `docs/readme.ar.md`, `docs/readme.ru.md` | This README in Chinese, Indonesian, Japanese, French, Arabic, Russian |

## Installation

The skill is one Markdown file. Copy `SKILL.md` into the skills folder your agent scans; the `docs/readme.*.md` files are documentation and are never loaded.

| Agent | Skills folder |
|---|---|
| Codex CLI | `~/.agents/skills/` (preferred) or `~/.codex/skills/` (legacy) |
| Claude Code | `~/.claude/skills/` - it does not read `~/.agents/skills` |
| Cursor, Grok | `~/.cursor/skills/`; both also read `~/.agents/skills` |
| OpenCode | `~/.config/opencode/skills/`; also reads `~/.agents/skills` and `~/.claude/skills` |
| pi | `~/.pi/agent/skills/`; also reads `~/.agents/skills` |
| Antigravity CLI | `~/.gemini/config/skills/` or `~/.gemini/skills/`; also reads `~/.agents/skills` |
| Agent with no SKILL.md loading | paste the body of `SKILL.md` into `AGENTS.md`, `CLAUDE.md`, or `.cursor/rules/` |

`~/.agents/skills/` is the one folder Codex, Cursor, Grok, OpenCode, pi and Antigravity all read. Claude Code is the exception and needs its own copy under `~/.claude/skills/`.

Windows (PowerShell), shared folder:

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

Claude Code needs the second copy:

```bash
mkdir -p ~/.claude/skills/readme-writing-capitalpluse
curl -fsSL https://raw.githubusercontent.com/satriazoid/readmeskill/main/SKILL.md \
  -o ~/.claude/skills/readme-writing-capitalpluse/SKILL.md
```

Project scope: put the same file at `.agents/skills/readme-writing-capitalpluse/SKILL.md` in the repo root; Claude Code reads `.claude/skills/` there instead, and Codex also reads `.codex/skills/`. Cursor and Grok additionally read `.cursor/skills/`.

Steps:

1. Run the command for your agent and OS.
2. Reload the agent. Claude Code and OpenCode watch their skill folders and pick the file up; Codex and Cursor may need a restart to list it.
3. Check the file starts with `name: readme-writing-capitalpluse`. `description` is what the agent matches tasks against, so leave it intact.

To pin a release instead of the moving `main` branch, replace `main` in the URL with `v0.4.0`. To update, run the same command again: `-OutFile` and `-o` overwrite the existing file.

Manual fallback: open https://github.com/satriazoid/readmeskill/blob/main/SKILL.md, click Raw, and save the page as `SKILL.md` in the folder above.

The skill needs no scripts, no packages and no shell commands of its own.

## 1. Skill Contents (`SKILL.md`)

This skill covers two README schemas:

| Type | Where | Key features |
|---|---|---|
| Type 1 (portal) | root `readme.md` | `## Project` folder table, `## N.` per sub-project, `### N.1 Actual Results`, pointer, `**Tools**` |
| Type 2 (sub-project) | each folder's readme | `## Notebook`/`## File`, `Alur analisis:`, `###` deep-dives, `## N. Actual Results`, Dependencies |

Sections provided:

0. Frontmatter (`name`, `description`, `platforms`, `metadata`)
1. When to Use & Prerequisites
2. Structure Overview (Type 1) + Sub-project README (Type 2)
3. Procedure per type + completion criterion
4. Results Table Rules
5. Skeleton Type 1 & Type 2
6. Pitfalls & Verification
7. Languages & Localization

Core rule: every README must have an `Actual Results` section with real numbers (no placeholders), key values bolded with date/source, and failures stated plainly.

## 2. Actual Results

Real checks on `SKILL.md` (not placeholders):

| Item | Value |
|---|---|
| File format | Single SKILL.md, same pattern as `antitextai` |
| Frontmatter | `name`, `description` (**57 chars**, < 60), `platforms` complete |
| Antitextai `verify --strict` | **0 dirty** on v0.1.0, v0.2.0 and v0.4.0 |
| Size | 12,497 bytes (v0.1.0); 13,462 bytes (v0.2.0); 14,306 bytes (v0.4.0) |
| Release download | `SKILL.md` from raw `main` fetched with `Invoke-WebRequest`, **v0.4.0, 14,306 bytes** |
| Install status | active at `~/.config/opencode/skills/readme-writing-capitalpluse/` |

## Folder Structure

```
readmeskill/
├── SKILL.md
├── readme.md
└── docs/
    ├── docs/readme.zh.md
    ├── docs/readme.id.md
    ├── docs/readme.ja.md
    ├── docs/readme.fr.md
    ├── docs/readme.ar.md
    └── docs/readme.ru.md
```

## Notes

- This is a skill package, not an analysis repo; this README is a Type 2 adaptation documenting the folder contents.
- No model was run, so "Actual Results" records the real verification checks.
- Languages: English (`readme.md`, default), Chinese (`docs/readme.zh.md`), Indonesian (`docs/readme.id.md`), Japanese (`docs/readme.ja.md`), French (`docs/readme.fr.md`), Arabic (`docs/readme.ar.md`), Russian (`docs/readme.ru.md`).
