---
name: readme-writing-capitalpluse
description: Write README.md in portal and sub-project layouts with an Actual Results table.
version: 0.4.1
author: Satria Alfa, Hermes Agent
license: MIT
platforms: [linux, macos, windows]
compatibility: opencode, claude-code, codex, cursor, grok, pi, antigravity
metadata:
  hermes:
    tags: [readme, documentation, writing, schema]
    related_skills: [anti-slop, antitextai]
---

# README Writing Skill: CapitalPulse Schema

Author README.md files that follow the CapitalPulse layout. The repo has two
README types: a parent portal README (Type 1) indexing N analysis sub-projects,
and a per-sub-project README (Type 2) deep-diving each folder's notebooks. Both
share a head (H1 + blockquote + badge stack); their bodies diverge. The schema is
optimized for data-science / financial-analysis repos with several independent
folders - scannable, uniform, and honest about execution results.

This skill covers the parent README and the per-sub-project README. It does not
cover app/service READMEs; use the normal project conventions for those.

Default language is English, with English technical terms kept as-is (EDA,
GARCH, walk-forward, silhouette, etc.). Section labels stay in English exactly as
in the source: `Project`, `Actual Results`, `Quick Start`, `Prerequisites`,
`Execution`, `Folder Structure`, `Notes`, `Author`.

## Installing

The skill is one Markdown file. Copy `SKILL.md` into the skills folder your agent
scans; the `docs/readme.*.md` files are documentation and are never loaded.

| Agent | Skills folder |
|---|---|
| Codex CLI | `~/.agents/skills/` (preferred) or `~/.codex/skills/` (legacy) |
| Claude Code | `~/.claude/skills/` - it does not read `~/.agents/skills` |
| Cursor, Grok | `~/.cursor/skills/`; both also read `~/.agents/skills` |
| OpenCode | `~/.config/opencode/skills/`; also reads `~/.agents/skills` and `~/.claude/skills` |
| pi | `~/.pi/agent/skills/`; also reads `~/.agents/skills` |
| Antigravity CLI | `~/.gemini/config/skills/` or `~/.gemini/skills/`; also reads `~/.agents/skills` |
| Agent with no SKILL.md loading | paste the body of `SKILL.md` into `AGENTS.md`, `CLAUDE.md`, or `.cursor/rules/` |

`~/.agents/skills/` is the one folder Codex, Cursor, Grok, OpenCode, pi and
Antigravity all read. Claude Code is the exception and needs its own copy under
`~/.claude/skills/`.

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

Project scope: put the same file at `.agents/skills/readme-writing-capitalpluse/SKILL.md`
in the repo root; Claude Code reads `.claude/skills/` there instead, Codex also
reads `.codex/skills/`, and Cursor and Grok read `.cursor/skills/`.

Steps:

1. Run the command for your agent and OS.
2. Reload the agent. Claude Code and OpenCode watch their skill folders and pick the
   file up; Codex and Cursor may need a restart to list it.
3. Check the file starts with `name: readme-writing-capitalpluse`. `description` is
   what the agent matches tasks against, so leave it intact.

To pin a release instead of the moving `main` branch, replace `main` in the URL with
`v0.4.1`. To update, run the same command again: `-OutFile` and `-o` overwrite the
existing file.

Manual fallback: open https://github.com/satriazoid/readmeskill/blob/main/SKILL.md,
click Raw, and save the page as `SKILL.md` in the folder above.

The skill needs no scripts, no packages and no shell commands of its own.

## Languages

The skill and its README are produced in seven languages, structurally identical;
only labels and prose differ:

| Language | README file | Section labels |
|---|---|---|
| English (default) | `readme.md` | Project, Actual Results, Quick Start, Prerequisites, Execution, Folder Structure, Notes, Author |
| Chinese | `readme.zh.md` | 项目, 实际结果, 快速开始, 前置要求, 运行, 目录结构, 说明, 作者 |
| Indonesian | `readme.id.md` | Project, Hasil Eksekusi Aktual, Quick Start, Prasyarat, Eksekusi, Struktur Folder, Catatan, Author |
| Japanese | `readme.ja.md` | プロジェクト, 実際の結果, クイックスタート, 前提条件, 実行, フォルダ構成, 注意, 著者 |
| French | `readme.fr.md` | Projet, Résultats réels, Démarrage rapide, Prérequis, Exécution, Arborescence, Remarques, Auteur |
| Arabic | `readme.ar.md` | المشروع, النتائج الفعلية, البدء السريع, المتطلبات, التنفيذ, هيكل المجلد, ملاحظات, المؤلف |
| Russian | `readme.ru.md` | Проект, Фактические результаты, Быстрый старт, Требования, Запуск, Структура папок, Примечания, Автор |

Naming: the default English README is `readme.md`; the rest carry a language
suffix - `readme.zh.md`, `readme.id.md`, `readme.ja.md`, `readme.fr.md`,
`readme.ar.md`, `readme.ru.md`. `SKILL.md` stays a single English file.

## When to Use

- A repo holds several independent analysis folders under one root.
- The user wants a README that indexes sub-projects and points to nested READMEs (Type 1).
- A single analysis folder needs its own README: file table + per-notebook deep-dive + actual results (Type 2).
- Documentation must record real executed numbers, not placeholder metrics.

Don't use for: single-file scripts, web apps, libraries, or repos with one result.

## Prerequisites

- The repo root plus its sub-folder names and what each one does.
- For each sub-project: the files it contains, the tools used, and the actual
  execution results (numbers, dates, model metrics) already produced by a run.

## Structure Overview

Parent README order (top to bottom):

1. `# <Name> - <Category>` - one H1 only, Title Case.
2. `> <one-sentence summary>` - blockquote intro, single line.
3. Badge stack - shield.io badges for Python, Data Source, Notebook.
4. `## Project` - table `| Folder | Contents |` listing every sub-folder, one-line scope.
5. Per sub-project, numbered `1..N`:
   - `## <N>. <Name> - <Year>` - H2.
   - Optional intro right under the H2: either a blockquote (`> ...`, section 1 in
     the source) or a plain paragraph (sections 2, 3, 4, 5) - one short framing line,
     not both.
   - `- \`file.ext\` - <what it does>` - bullets, file name then action.
   - `### <N>.1 Actual Results` - table `| Item | Value |` with real results.
   - `Full detail is in \`<folder>/readme.md\`.` - pointer to the nested README,
     **only when the sub-folder actually has one** (source shows it on 3, 4, 5).
   - `**Tools**: Python, Jupyter, ...` - bold tool line.
6. `## Quick Start` - `### Prerequisites` (Python version, venv) + `### Execution`
   (steps + a powershell example block).
7. `## Folder Structure` - fenced code block tree of the whole repo (source uses
   a plain fence with no language tag).
8. `## Notes` - bullets: data is live/snapshot, each sub-project has its own
   README, and a disclaimer that this is not investment advice.
9. `## Author` - `name (email) - role`.

## Sub-project README (Type 2)

Each analysis folder has its own README. Parent and sub-project READMEs share
the H1 + blockquote + badge head, but the body differs: Type 2 is a per-notebook
deep-dive, not an index.

Order (top to bottom):

1. `# <Name> - <Method/Year>` - one H1.
2. `> <one-sentence summary>` - blockquote intro.
3. Badge stack - 2-3 badges (Python, Data Source, plus Model/Notebook).
4. Optional 1-2 sentence context paragraph right after the badges (e.g. "an
   extension of module X", "all output is inside the notebook"). Sections 2/3 in
   the source use it; forex/btc go straight to the table.
5. File table - heading is `## Notebook` (forex, btc, dhe) **or** `## Files` (bri);
   table `| File | Contents |` listing every `.ipynb` / `.py` / `.csv` with a one-line scope.
6. Numbered analysis sections `## 1. <Title> (\`file.ipynb\`)`:
   - Optional "Analysis flow:" numbered pipeline (0-based steps: 0. configuration,
     1. load data, ...). Used by forex and btc.
   - Optional `### <Subsection>` deep-dives carrying comparison tables
     (estimators, metrics, hyperparameters, method A vs B).
   - BRI-style uses numbered subsections `### N.1`, `### N.2`, `### N.3`.
7. `## <N>. Actual Results` - a numbered H2 wherever it falls (2, 3, or 5),
   opening with a one-line honesty note ("real output, not placeholders; data is
   live so values can shift"). Then multiple `### <N>.x` tables, each with a
   "Note:" or "Implication:" narrative line after the table.
8. `## Quick Start` - `### Prerequisites` + `### Dependencies` (a `pip install ...`
   block) + `### Execution` (the `jupyter notebook <file>.ipynb` commands).
9. `## Folder Structure` - plain fence, includes `.gitignore` and any `data/`,
   `scripts/`, `_build/` sub-folders.
10. `## Notes` - bullets, ending with the "education, not a recommendation" disclaimer.

Variant notes: the file-table heading varies (`Notebook` vs `Files`); the results
section number moves with the analysis count; multi-method folders add a
`| Aspect | Method A | Method B |` comparison table before the results.

## Procedure

Pick the type first: root `readme.md` -> Type 1; a folder's `readme.md` -> Type 2.

### Type 1 (parent portal)

1. List every sub-folder and one-line scope. Build the `## Project` table.
2. Write the H1, blockquote intro, and the three badge lines.
3. For each sub-project in order:
   a. Add `## <N>. <Name> - <Year>`, then an optional intro (blockquote or plain
      paragraph), then the file bullets.
   b. Add `### <N>.1 Actual Results` with a `| Item | Value |` table.
      Bold every decisive number or verdict; include the exact date/source.
   c. Add the nested-README pointer (`Full detail is in \`<folder>/readme.md\`.`)
      **only if that sub-folder has its own README**, then the `**Tools**:` line.
4. Add `## Quick Start`, `## Folder Structure`, `## Notes`, `## Author`.

Completion criterion (Type 1): every numbered sub-project has the file bullets, the
`Actual Results` table, and the `**Tools**:` line; the nested-README pointer
and the per-section intro are included only when applicable.

### Type 2 (sub-project)

1. Write the H1, blockquote intro, and 2-3 badges; add the optional context paragraph.
2. Add the file table (`## Notebook` or `## Files`) listing every file in the folder.
3. For each notebook, add `## <N>. <Title> (\`file.ipynb\`)` with the optional
   "Analysis flow:" pipeline and `###` deep-dive tables.
4. Add `## <N>. Actual Results` with the honesty line and `### <N>.x` tables,
   each followed by a "Note:" / "Implication:" line.
5. Add `## Quick Start` (Prerequisites + Dependencies + Execution), `## Folder Structure`,
   `## Notes`.

Completion criterion (Type 2): the file table lists every file; each results table
has a narrative line; Quick Start includes a `pip install` block and the run commands.

## Results Table Rules (the signature of this schema)

- Every README must contain an `Actual Results` section and never skip it:
  Type 1 uses `### <N>.1`; Type 2 uses a `## <N>.` heading with `### <N>.x` tables.
- Values are real, verified outputs of an actual run, not estimates.
- Put the key value in `**bold**`; attach the date, window, or data source inline,
  e.g. `**$4,215.50 on 2026-07-06** (source \`GC=F\`)`.
- A failing result is stated as a failure, e.g. `**FAIL** (reason)`, not hidden.
- Never invent metrics. If a number was not produced, omit the row rather than
  fabricate it.

## Skeleton (Type 1: parent)

````markdown
# CapitalPulse - Project Title
> One-sentence summary of the whole repo.

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://www.python.org/)
[![Data Source](https://img.shields.io/badge/Data-Source-orange.svg)](#)
[![Notebook](https://img.shields.io/badge/Notebook-Jupyter-green.svg)](https://jupyter.org/)

## Project

| Folder | Contents |
|---|---|
| `sub-one` | One-line scope. |
| `sub-two` | One-line scope. |

## 1. Sub One - 2026
> What this sub-project analyzes. (Or a plain paragraph instead of a blockquote.)

- `01-analysis.ipynb` - what the notebook does.
- `script.py` - what the script does.

### 1.1 Actual Results

| Item | Value |
|---|---|
| Key metric | **value** (source/date) |
| Verdict | **PASS/FAIL** (reason) |

Full detail is in `sub-one/readme.md`.   (omit this line if no nested README)

**Tools**: Python, Jupyter, pandas, numpy

## Quick Start

### Prerequisites
- Python 3.9+
- Virtual environment `.venv`

### Execution
Activate `.venv`, then run the notebook or script in the relevant folder.

```powershell
C:\path\to\.venv\Scripts\python.exe sub-one\script.py
```

## Folder Structure

```text
Repo/
├── sub-one/
│   ├── 01-analysis.ipynb
│   └── readme.md
└── readme.md
```

## Notes

- Data is live from the source or a local snapshot; results change on rerun.
- Each sub-project has its own README with full detail, including Actual Results.
- This project is not investment advice. For education, exploration, and research only.

## Author

name (email) - role
````

## Skeleton (Type 2: sub-project)

````markdown
# Sub Project Analysis - Method/Year
> One-sentence summary of this folder.

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://www.python.org/)
[![Data Source](https://img.shields.io/badge/Data-Source-orange.svg)](#)

Optional 1-2 sentence context paragraph framing this sub-project.

## Notebook

| File | Contents |
|---|---|
| `01_x.ipynb` | What it does. |
| `data.csv` | Input snapshot (if any). |

## 1. Title (`01_x.ipynb`)

Analysis flow:

0. Configuration & imports
1. Load data
2. Feature engineering

### Subsection
| Aspect | Detail |
|---|---|
| ... | ... |

## 2. Actual Results

Real output from the notebook run (not placeholders).

### 2.1 Coverage (`01_x.ipynb`)

| Item | Value |
|---|---|
| Rows | **N** |

Note: what the number means.

## Quick Start

### Prerequisites
- Python 3.9+
- Jupyter Notebook / VS Code

### Dependencies
pip install numpy pandas matplotlib

### Execution
jupyter notebook 01_x.ipynb

## Folder Structure

```
sub/
├── 01_x.ipynb
├── data.csv
├── readme.md
└── .gitignore
```

## Notes

- Data is live; results change when rerun.
- Education, not a recommendation.
````

## Pitfalls

- Exactly one `#` H1 per file; sub-sections use `##`/`###` only.
- Do not bury the results table under prose - it is the point of the section.
- Do not use emoji or banner separators; tables and backticks carry the structure.
- Keep folder names in backticks and match the real on-disk names.
- The tree in `## Folder Structure` must match the actual folders, or drop it.

## Verification

Type 1 (parent portal):

- [ ] One H1, followed by a one-line blockquote, then three badge lines.
- [ ] `## Project` table lists every sub-folder with a one-line scope.
- [ ] Each sub-project is numbered `## N.` with contiguous numbers.
- [ ] Each has `### N.1 Actual Results` with a real `| Item | Value |` table and a `**Tools**:` line.
- [ ] Nested-README pointer present only for sub-folders that actually have a README.
- [ ] Optional per-section intro is one short line - blockquote or plain paragraph, not both.
- [ ] `## Quick Start` has prerequisites plus a runnable powershell example.
- [ ] `## Folder Structure` tree matches the real layout.
- [ ] `## Notes` states live-data behavior, nested READMEs, and the disclaimer.
- [ ] `## Author` has `name (email) - role`.

Type 2 (sub-project):

- [ ] One H1 + blockquote + 2-3 badges (+ optional context paragraph).
- [ ] File table (`## Notebook` or `## Files`) lists every file in the folder.
- [ ] Analysis sections are numbered `## N.` with optional "Analysis flow:" and `###` deep-dives.
- [ ] `## N. Actual Results` has the honesty line, `### N.x` tables, and a narrative line per table.
- [ ] `## Quick Start` has Prerequisites + a Dependencies (`pip install`) block + Execution commands.
- [ ] `## Folder Structure` plain fence includes `.gitignore` and any `data/`/`scripts/`/`_build/`.
- [ ] `## Notes` ends with the "education, not a recommendation" disclaimer.

## Localization

When writing any `readme.<lang>.md` variant, keep the skeleton identical and
translate only labels and prose; keep file names, commands, table columns, and
URLs unchanged. Keep technical terms in English (EDA, GARCH, walk-forward,
silhouette, pip, jupyter, .ipynb). Use the label mapping in the Languages table
rather than inventing new headings.
