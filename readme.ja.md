# readme-writing-capitalpluse - README 作成スキル

> 単一ファイルのスキル（`SKILL.md`）。README.md を 2 種類の構成で書くための技能です。portal README（Type 1）とサブプロジェクト README（Type 2）。

[![Format](https://img.shields.io/badge/Format-SKILL.md-blue.svg)](https://code.claude.com/docs/en/skills)
[![Agent](https://img.shields.io/badge/Agent-OpenCode-green.svg)](https://opencode.ai/)

## ファイル

| ファイル | 内容 |
|---|---|
| `SKILL.md` | スキルの定義: frontmatter + When to Use、Prerequisites、2 種類の README、Procedure、Results Table Rules、Skeleton、Pitfalls、Verification、Languages |
| `readme.md` | 英語版 README（デフォルト） |
| `readme.zh.md`、`readme.id.md`、`readme.ja.md`、`readme.fr.md`、`readme.ar.md`、`readme.ru.md` | この README の中国語版、インドネシア語版、日本語版、フランス語版、アラビア語版、ロシア語版 |

## 1. スキルの内容 (`SKILL.md`)

このスキルは 2 種類の README 構成を扱います。

| 種類 | 場所 | 主な特徴 |
|---|---|---|
| Type 1（portal） | ルートの `readme.md` | `## Project` フォルダ表、`## N.` でサブプロジェクトごと、`### N.1 Actual Results`、ネスト README への参照、`**Tools**` |
| Type 2（サブプロジェクト） | 各フォルダの readme | `## Notebook`/`## File`、`Alur analisis:`、`###` の詳細節、`## N. Actual Results`、Dependencies |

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
| Frontmatter | `name`、`description`（**57 文字**、60 未満）、`platforms` 完備 |
| Antitextai `verify --strict` | v0.1.0 と v0.2.0 で **0 dirty** |
| サイズ | 12,497 バイト（v0.1.0）、13,462 バイト（v0.2.0） |
| インストール状態 | `~/.config/opencode/skills/readme-writing-capitalpluse/` で有効 |

## フォルダ構成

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

## 注意

- これはスキルのパッケージであり、分析リポジトリではありません。この README は Type 2 を応用してフォルダの中身を説明しています。
- モデルは実行していないため、"実際の結果" には実測チェックの結果を記載しています。
- 言語: English（`readme.md`、デフォルト）、Chinese（`readme.zh.md`）、Indonesian（`readme.id.md`）、Japanese（`readme.ja.md`）、French（`readme.fr.md`）、Arabic（`readme.ar.md`）、Russian（`readme.ru.md`）。
