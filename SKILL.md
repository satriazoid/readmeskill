---
name: readme-writing-capitalpluse
description: Write README.md in portal and sub-project layouts with an Actual Results table.
version: 0.5.0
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

Reference corpus: `C:\System\Code\3-Satriazoid\Datascience\CapitalPluse\docs\readme.md`
and its per-sub-project READMEs. Every layout claim below came from that repo.
When this file and the repo disagree, re-read the repo and fix this file.

File names: write the README as lowercase `readme.md`; `SKILL.md` is always
uppercase. One sub-folder in the source ships uppercase `README.md`
(`Analisis_laporan_keuangan_bri`): when rewriting an existing README in place,
keep its existing name and case. Windows resolves either case, Linux does not.

Default language is English, with English technical terms kept as-is (EDA,
GARCH, walk-forward, silhouette, etc.). The root README keeps the English section
labels `Project`, `Actual Results`, `Quick Start`, `Prerequisites`, `Execution`,
`Folder Structure`, `Notes`, `Author`, `License`. Nested sub-project READMEs in
the source are written in Indonesian with mixed labels (`Hasil Eksekusi Aktual`,
`Prasyarat`, `Dependencies`, `Eksekusi`, `Struktur Folder`, `Catatan`,
"Alur analisis:"), so keep the existing label language when rewriting one in place.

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
`v0.5.0`. To update, run the same command again: `-OutFile` and `-o` overwrite the
existing file. Tags `v0.4.0`, `v0.4.1` and `v0.5.0` exist; `v0.5.0` is also attached
to its GitHub release as a `SKILL.md` asset.

Manual fallback: open https://github.com/satriazoid/readmeskill/blob/main/SKILL.md,
click Raw, and save the page as `SKILL.md` in the folder above.

The skill needs no scripts, no packages and no shell commands of its own.

## Languages

The skill and its README are produced in seven languages plus two optional variants,
structurally identical; only labels and prose differ:

| Language | README file | Section labels |
|---|---|---|
| English (default) | `readme.md` | Files, Installation, 1. Skill Contents, 2. Actual Results, Folder Structure, Notes |
| Chinese | `readme.zh.md` | 文件, 安装, 1. 技能内容, 2. 实际结果, 目录结构, 说明 |
| Indonesian | `readme.id.md` | File, Pemasangan, 1. Isi Skill, 2. Hasil Eksekusi Aktual, Struktur Folder, Catatan |
| Malay (optional) | `readme.ms.md` | Fail, Pemasangan, 1. Kandungan Kemahiran, 2. Hasil Eksekusi Aktual, Struktur Folder, Catatan |
| Japanese | `readme.ja.md` | ファイル, インストール, 1. スキルの内容, 2. 実際の結果, フォルダ構成, 注意 |
| French | `readme.fr.md` | Fichiers, Installation, 1. Contenu de la compétence, 2. Résultats réels, Arborescence, Remarques |
| Arabic | `readme.ar.md` | الملفات, التثبيت, 1. محتوى المهارة, 2. النتائج الفعلية, هيكل المجلد, ملاحظات |
| Russian | `readme.ru.md` | Файлы, Установка, 1. Содержание навыка, 2. Фактические результаты, Структура папок, Примечания |
| Australian English (optional) | `readme.au.md` | Files, Installation, 1. Skill Contents, 2. Actual Results, Folder Structure, Notes |

Naming: the default English README is `readme.md`; the rest carry a language
suffix - `readme.zh.md`, `readme.id.md`, `readme.ms.md`, `readme.ja.md`,
`readme.fr.md`, `readme.ar.md`, `readme.ru.md`, `readme.au.md`. All variants live
under `docs/`; `SKILL.md` stays a single English file. Malay and Australian
English are optional: they are documented and linked but are not part of the
seven core languages.

Language switcher: one line directly under the badge stack, English first and
bold, the rest in reading order `zh, id, ms, ja, fr, ar, ru, au`, separated by
` · `. Links are relative to the file's real location - `docs/readme.zh.md`
from `readme.md`, `readme.zh.md` from `docs/readme.<lang>.md`. Format:

```
**English** · [中文](docs/readme.zh.md) · [Bahasa Indonesia](docs/readme.id.md) · [Bahasa Melayu](docs/readme.ms.md) · [日本語](docs/readme.ja.md) · [Français](docs/readme.fr.md) · [العربية](docs/readme.ar.md) · [Русский](docs/readme.ru.md) · [English (AU)](docs/readme.au.md)
```

Add a new language only when its file exists; a switcher link without a file is
a broken link and is not allowed.

## When to Use

- A repo holds several independent analysis folders under one root.
- The user wants a README that indexes sub-projects and points to nested READMEs (Type 1).
- A single analysis folder needs its own README: file table + per-notebook deep-dive + actual results (Type 2).
- Documentation must record real executed numbers, not placeholder metrics.

Don't use for: single-file scripts, web apps, libraries, or repos with one result.

## Prerequisites

- The repo root plus its sub-folder names and what each one does (names as they
  are on disk, exact case).
- For each sub-project: the files it contains, the tools used, and the actual
  execution results (numbers, dates, model metrics) already produced by a run.

## Structure Overview

No table of contents. The headings are the navigation; a long Type 1 README
stays scannable through `## Project` and the `## N.` H2s. Never add a TOC block.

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
   - Bullets, one clause each: section 1 opens each with `- \`file.ext\` - <what it
     does>`; sections 2-5 use topic bullets (`Dataset ...`, `Load full ...`,
     `End-to-end ...`). Either way one clause per bullet.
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
9. `## Author` - `name - role` (source: `satriazoid - Financial Data Analyst & Machine Learning Enthusiast`; add an email only when the repo has one).
10. `## License` - `This project is licensed under the [MIT License](LICENSE).`

Numbering rule: the fixed H2s (`Project`, `Quick Start`, `Folder Structure`,
`Notes`, `Author`, `License`, and Type 2's `Files`) never carry a number. Analysis sections,
their subsections and the results section are numbered, contiguous, in reading
order: `## 1.`, `### 1.1`, `## 2.`, `### 2.1`, ... No gaps, no reused numbers.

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
5. File table - heading `## Files` (canonical; keep `## Notebook` or `## File`
   where an existing README already uses it - the source uses `## Notebook` in
   bitcoin and `## File` in BRI); table `| File | Contents |` listing every
   `.ipynb` / `.py` / `.csv` with a one-line scope.
6. Numbered analysis sections `## 1. <Title> (\`file.ipynb\`)` (drop the
   parenthetical when the section is not a single-notebook deep-dive - BRI uses
   `## 1. Dataset Input` and `## 2. Skema Analisis ...`):
   - Optional "Analysis flow:" numbered pipeline (0-based steps: 0. configuration,
     1. load data, ...). Used by forex and btc.
   - Optional `### <Subsection>` deep-dives carrying comparison tables
     (estimators, metrics, hyperparameters, method A vs B).
   - BRI-style uses numbered subsections `### N.1`, `### N.2`, `### N.3`.
7. `## <N>. Actual Results` - the H2 that follows the last analysis section,
   numbered `N = number of analysis sections + 1` (never 2, 3 or 5 by position);
   a numbered section may follow it (BRI: `## 4. Output di Notebook`).
   Opening is a one-line honesty note ("real output, not placeholders; data is
   live so values can shift"). Then multiple `### <N>.x` tables; one closing
   narrative line after the table group (`Note:`, `Implication:`, or
   `**Implikasi:**`), not necessarily after each table.
8. `## Quick Start` - `### Prerequisites` + `### Dependencies` (a `pip install ...`
   block) + `### Execution` (the `jupyter notebook <file>.ipynb` commands).
9. `## Folder Structure` - plain fence, includes `.gitignore` and any `data/`,
   `scripts/`, `_build/` sub-folders.
10. `## Notes` - bullets, ending with the canonical disclaimer.

Variant notes: multi-method folders add a `| Aspect | Method A | Method B |`
comparison table before the results. The file-table heading and the results
number are fixed by the rules above, not by position in the source.

## Procedure

Pick the type first: root `readme.md` -> Type 1; a folder's `readme.md` -> Type 2.

Empty folders (no notebook, no script, no data) get no README and no row in the
`## Project` table - an empty folder is not a sub-project. A sub-sub-folder is
described inside its parent's README, not given a third type. N = 1 is fine: a
Type 1 README with one sub-project is still a portal, not a Type 2 file.

Existing README: rewrite in place when it already matches the layout. When it
does not, rewrite it fully - do not merge old prose into the new skeleton. Carry
over only facts that pass the results rules (real numbers, real dates, real tool
names); drop the rest. The new file goes to the same path; do not create
`readme.new.md` or keep the old one beside it.

Output contract: the deliverable is the written file at its path (`readme.md` in
the repo root for Type 1, `readme.md` in the folder for Type 2). Write it to
disk; never leave the README only in chat. Overwriting the old file is the
normal outcome.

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
4. Add `## Quick Start`, `## Folder Structure`, `## Notes`, `## Author`, `## License`.

Completion criterion (Type 1): every numbered sub-project has the file bullets, the
`Actual Results` table, and the `**Tools**:` line; the nested-README pointer
and the per-section intro are included only when applicable.

### Type 2 (sub-project)

1. Write the H1, blockquote intro, and 2-3 badges; add the optional context paragraph.
2. Add the file table (`## Files`) listing every file in the folder.
3. For each notebook, add `## <N>. <Title> (\`file.ipynb\`)` with the optional
   "Analysis flow:" pipeline and `###` deep-dive tables.
4. Add `## <N>. Actual Results` with the honesty line and `### <N>.x` tables,
   closed by one narrative line (`Note:`, `Implication:`, or `**Implikasi:**`).
5. Add `## Quick Start` (Prerequisites + Dependencies + Execution), `## Folder Structure`,
   `## Notes`.

Completion criterion (Type 2): the file table lists every file; the results section
carries the honesty line and a closing narrative line; Quick Start includes a
`pip install` block and the run commands.

## Results Table Rules (the signature of this schema)

- Every README must contain an `Actual Results` section and never skip it:
  Type 1 uses `### <N>.1`; Type 2 uses a `## <N>.` heading with `### <N>.x` tables.
- Values are real, verified outputs of an actual run, not estimates.
- Put the key value in `**bold**`; attach the date, window, or data source inline,
  e.g. `**$4,215.50 on 2026-07-06** (source \`GC=F\`)`.
- A failing result is stated as a failure, e.g. `**FAIL** (reason)`, not hidden.
- Never invent metrics. If a number was not produced, omit the row rather than
  fabricate it.
- No-run case: if nothing has been executed yet, the section still exists and
  says so in the honesty line - `Not yet executed; no results recorded.` - and
  the repo is marked not ready to publish. Do not fill it with planned targets.

### Number and date format

- Dates are ISO `YYYY-MM-DD` everywhere, absolute - never "last week" or "today".
- Thousands use the comma separator (`12,497`), decimals use a dot with the
  precision the output actually produced (do not round 0.7319 to 0.73).
- Currency carries its symbol and its market: `$4,215.50`, `Rp15.400.000`,
  `BTC 0.0421`. Do not convert between currencies in a table.
- Percentages carry `%` and one decimal unless the source printed more.
- Every live value names its source or window inline, e.g. `(source \`GC=F\`,
  2026-07-06 snapshot)`. Timezone only when the output is intraday (state `UTC`).
- Do not mix units inside one table; split into two tables instead.

### Size and fences

- One bullet per file, one clause per bullet; no bullet over 120 characters.
- Table rows: 12 maximum (Type 1 `Project` table: 20). Split or drop the rest.
- Whole README: under 300 lines for Type 1, under 200 for Type 2.
- Fences: plain ``` ``` with no language tag for folder trees, in both types.
  `powershell` for Windows command blocks, `bash` for POSIX, `text` only if the
  block is neither a tree nor a command. Never mix the two tree styles in one file.

### Badges and images

- Type 1: three badges - Python, Data Source, Notebook. Type 2: two - Python and
  Data Source.
- Badge link `#` is intentional when no URL exists; the badge is a label, not a
  link. Do not invent URLs.
- No screenshots, charts or plot images. The results table is the visual. An
  image is allowed only if the user asks for it, and then it needs alt text, a
  caption naming the source, and a file under `docs/`.

### Canonical disclaimer

One closing sentence, same wording in every README: `This project is not
investment advice. For education, exploration, and research only.` Type 2 may
shorten it to `For education, exploration, and research only.` Nothing else.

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

```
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

name - role

## License

This project is licensed under the [MIT License](LICENSE).
````

## Skeleton (Type 2: sub-project)

````markdown
# Sub Project Analysis - Method/Year
> One-sentence summary of this folder.

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://www.python.org/)
[![Data Source](https://img.shields.io/badge/Data-Source-orange.svg)](#)

Optional 1-2 sentence context paragraph framing this sub-project.

## Files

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
- For education, exploration, and research only.
````

## Pitfalls

- Exactly one `#` H1 per file; sub-sections use `##`/`###` only.
- Do not bury the results table under prose - it is the point of the section.
- Do not use emoji or banner separators; tables and backticks carry the structure.
- Keep folder names in backticks and match the real on-disk names.
- The tree in `## Folder Structure` must match the actual folders, or drop it.
- Do not copy a stale byte count or version number from an earlier README;
  measure the file again when you cite it.
- Do not mention "last week", "recently" or "current" without an absolute date.
- Do not add a TOC, emoji, dividers, or images unless the user asked for them.
- Do not number the fixed sections (`Project`, `Quick Start`, `Folder Structure`,
  `Notes`, `Author`, `License`, `Files`); they are unnumbered by design.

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
- [ ] `## Author` has `name - role` (add an email only when the repo has one).
- [ ] `## License` has the `MIT License` line.

Type 2 (sub-project):

- [ ] One H1 + blockquote + 2-3 badges (+ optional context paragraph).
- [ ] File table (`## Files`) lists every file in the folder.
- [ ] Analysis sections are numbered `## N.` with optional "Analysis flow:" and `###` deep-dives.
- [ ] `## N. Actual Results` has the honesty line, `### N.x` tables, and a closing narrative line.
- [ ] `## Quick Start` has Prerequisites + a Dependencies (`pip install`) block + Execution commands.
- [ ] `## Folder Structure` plain fence includes `.gitignore` and any `data/`/`scripts/`/`_build/`.
- [ ] `## Notes` ends with the canonical disclaimer.

Run the checklist, not from memory. Count the headings and the table rows with
the file itself:

```bash
grep -c '^## ' readme.md          # H2 count: fixed sections + numbered sections
grep -n '^## ' readme.md          # ordered headings; numbers must be 1..N, no gaps
grep -n 'Actual Results' readme.md
```

Repeat until every box passes. If one box cannot pass because the repo lacks the
data (e.g. nothing was ever executed), stop and say which box fails and why -
do not ship a README that silently omits it.

## Localization

When writing any `readme.<lang>.md` variant, keep the skeleton identical and
translate only labels and prose; keep file names, commands, table columns, and
URLs unchanged. Keep technical terms in English (EDA, GARCH, walk-forward,
silhouette, pip, jupyter, .ipynb). Use the label mapping in the Languages table
rather than inventing new headings.
