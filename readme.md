# readme-writing-capitalpluse - README Writing Skill

> Single-file skill (`SKILL.md`) for writing README.md in two layouts: portal README (Type 1) and sub-project README (Type 2).

[![Format](https://img.shields.io/badge/Format-SKILL.md-blue.svg)](https://code.claude.com/docs/en/skills)
[![Agent](https://img.shields.io/badge/Agent-OpenCode-green.svg)](https://opencode.ai/)

## Files

| File | Contents |
|---|---|
| `SKILL.md` | Skill definition: frontmatter + When to Use, Prerequisites, two README types, Procedure, Results Table Rules, Skeletons, Pitfalls, Verification, Languages |
| `readme.md` | English README (default) |
| `readme.zh.md`, `readme.id.md`, `readme.ja.md`, `readme.fr.md`, `readme.ar.md`, `readme.ru.md` | This README in Chinese, Indonesian, Japanese, French, Arabic, Russian |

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
| Antitextai `verify --strict` | **0 dirty** on the v0.1.0 and v0.2.0 file |
| Size | 12,497 bytes (v0.1.0); 13,462 bytes (v0.2.0) |
| Install status | active at `~/.config/opencode/skills/readme-writing-capitalpluse/` |

## Folder Structure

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

## Notes

- This is a skill package, not an analysis repo; this README is a Type 2 adaptation documenting the folder contents.
- No model was run, so "Actual Results" records the real verification checks.
- Languages: English (`readme.md`, default), Chinese (`readme.zh.md`), Indonesian (`readme.id.md`), Japanese (`readme.ja.md`), French (`readme.fr.md`), Arabic (`readme.ar.md`), Russian (`readme.ru.md`).
