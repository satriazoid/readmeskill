# readme-writing-capitalpluse - README 作成スキル

> 単一ファイルのスキル（`SKILL.md`）。README.md を 2 種類の構成で書くための技能です。portal README（Type 1）とサブプロジェクト README（Type 2）。

[![Format](https://img.shields.io/badge/Format-SKILL.md-blue.svg)](https://code.claude.com/docs/en/skills)
[![Agent](https://img.shields.io/badge/Agent-Codex,_Cursor,_Grok,_OpenCode,_pi,_Antigravity,_Claude_Code-green.svg)](https://github.com/satriazoid/readmeskill#installation)
[![Release](https://img.shields.io/badge/Release-v0.5.0-blue.svg)](https://github.com/satriazoid/readmeskill/releases)

[English](../readme.md) · [中文](readme.zh.md) · [Bahasa Indonesia](readme.id.md) · [Bahasa Melayu](readme.ms.md) · **日本語** · [Français](readme.fr.md) · [العربية](readme.ar.md) · [Русский](readme.ru.md) · [English (AU)](readme.au.md)

## ファイル

| ファイル | 内容 |
|---|---|
| `SKILL.md` | スキルの定義: frontmatter + When to Use、Prerequisites、2 種類の README、Procedure、Results Table Rules、Skeleton、Pitfalls、Verification、Languages |
| `readme.md` | 英語版 README（デフォルト） |
| `docs/readme.zh.md`、`docs/readme.id.md`、`docs/readme.ms.md`、`docs/readme.ja.md`、`docs/readme.fr.md`、`docs/readme.ar.md`、`docs/readme.ru.md`、`docs/readme.au.md` | この README の中国語版、インドネシア語版、マレー語版、日本語版、フランス語版、アラビア語版、ロシア語版、オーストラリア英語版 |

## インストール

スキルは 1 つの Markdown ファイルです。`SKILL.md` を、お使いのエージェントがスキャンするスキルフォルダにコピーします。`docs/readme.*.md` はドキュメントであり、読み込まれることはありません。

| エージェント | スキルフォルダ |
|---|---|
| Codex CLI | `~/.agents/skills/`（推奨）、`~/.codex/skills/`（レガシー） |
| Claude Code | `~/.claude/skills/` - `~/.agents/skills/` は読みません |
| Cursor、Grok | `~/.cursor/skills/`。どちらも `~/.agents/skills/` も読みます |
| OpenCode | `~/.config/opencode/skills/`。`~/.agents/skills/` と `~/.claude/skills/` も読みます |
| pi | `~/.pi/agent/skills/`。`~/.agents/skills/` も読みます |
| Antigravity CLI | `~/.gemini/config/skills/` または `~/.gemini/skills/`。`~/.agents/skills/` も読みます |
| SKILL.md を読み込まないエージェント | `SKILL.md` の本文を `AGENTS.md`、`CLAUDE.md`、`.cursor/rules/` に貼ります |

`~/.agents/skills/` は Codex、Cursor、Grok、OpenCode、pi、Antigravity が共通で読むフォルダです。Claude Code だけは例外で、`~/.claude/skills/` に別途コピーが必要です。

Windows（PowerShell）、共有フォルダ:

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

Claude Code には 2 つ目のコピーが必要です:

```bash
mkdir -p ~/.claude/skills/readme-writing-capitalpluse
curl -fsSL https://raw.githubusercontent.com/satriazoid/readmeskill/main/SKILL.md \
  -o ~/.claude/skills/readme-writing-capitalpluse/SKILL.md
```

プロジェクトスコープ: リポジトリのルートの `.agents/skills/readme-writing-capitalpluse/SKILL.md` に同じファイルを置きます。Claude Code はそこでは `.claude/skills/` を読み、Codex も `.codex/skills/` を読み、Cursor と Grok は `.cursor/skills/` を読みます。

手順:

1. お使いのエージェントと OS のコマンドを実行します。
2. エージェントをリロードします。Claude Code と OpenCode はスキルフォルダを監視して読み込みますが、Codex と Cursor は一覧に出すために再起動が必要な場合があります。
3. ファイルの先頭が `name: readme-writing-capitalpluse` であることを確認します。`description` はエージェントがタスクを照合する根拠なので、そのままにします。

`main` を追わずに特定の release に固定する場合は、URL の `main` を現在のタグ `v0.5.0` に置き換えます（`v0.4.0` と `v0.4.1` も固定できます）。同じファイルは v0.5.0 release にも添付されています: https://github.com/satriazoid/readmeskill/releases/download/v0.5.0/SKILL.md。更新する場合は同じコマンドを再実行します。`-OutFile` と `-o` はどちらも既存ファイルを上書きします。

手動の方法: https://github.com/satriazoid/readmeskill/blob/main/SKILL.md を開き、Raw をクリックして、上記のフォルダに `SKILL.md` として保存します。

このスキルにスクリプト、パッケージ、シェルコマンドは不要です。

## 1. スキルの内容 (`SKILL.md`)

このスキルは 2 種類の README 構成を扱います。

| 種類 | 場所 | 主な特徴 |
|---|---|---|
| Type 1（portal） | ルートの `readme.md` | `## Project` フォルダ表、`## N.` でサブプロジェクトごと、`### N.1 Actual Results`、ネスト README への参照、`**Tools**` |
| Type 2（サブプロジェクト） | 各フォルダの readme | `## Files`、`###` の詳細節、`## N. Actual Results`、Dependencies |

収録している節:

0. Frontmatter（`name`、`description`、`platforms`、`metadata`）
1. When to Use と Prerequisites
2. Structure Overview（Type 1）+ Sub-project README（Type 2）
3. 種類ごとの Procedure と完了条件
4. Results Table Rules
5. Skeleton Type 1 と Type 2
6. Pitfalls と Verification
7. Languages と Localization

中核ルール: すべての README に `Actual Results` 節を必ず置き、実測値（プレースホルダー不可）を入れる。重要な値は太字にし、日付や出典を添える。失敗は失敗としてそのまま書く。

## 2. 実際の結果

`SKILL.md` に対する実測チェック（プレースホルダーではありません）:

| 項目 | 値 |
|---|---|
| ファイル形式 | 単一 SKILL.md、`antitextai` と同じ構成 |
| Frontmatter | `name`、`description`（**79 文字**）、`platforms` 完備 |
| Antitextai `verify --strict` | このセッションでは検証せず（コマンド未実行） |
| サイズ | **22,878 バイト**（`SKILL.md`、v0.5.0）、`readme.md` **6,910 バイト** |
| インストール状態 | `~/.claude/skills/readme-writing-capitalpluse/` と `~/.config/opencode/skills/readme-writing-capitalpluse/` で有効 |
| リリース | タグ **v0.5.0** を push 済み。GitHub Release は **2026-12-25** に公開され、`SKILL.md` アセット（**22,878 バイト**）を添付 |
| Docs | `docs/` 配下に 8 言語版、言語切替の全リンク先が存在 |

## フォルダ構成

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

## 注意

- これはスキルのパッケージであり、分析リポジトリではありません。この README は Type 2 を応用してフォルダの中身を説明しています。
- モデルは実行していないため、"実際の結果" には実測チェックの結果を記載しています。
- 言語: English（`readme.md`、デフォルト）、Chinese（`docs/readme.zh.md`）、Indonesian（`docs/readme.id.md`）、Melayu（`docs/readme.ms.md`、オプション）、Japanese（`docs/readme.ja.md`）、French（`docs/readme.fr.md`）、Arabic（`docs/readme.ar.md`）、Russian（`docs/readme.ru.md`）、English Australia（`docs/readme.au.md`、オプション）。
