# readme-writing-capitalpluse - README 写作技能

> 单文件技能（`SKILL.md`），用于按两种布局编写 README.md：portal README（Type 1）与子项目 README（Type 2）。

[![Format](https://img.shields.io/badge/Format-SKILL.md-blue.svg)](https://code.claude.com/docs/en/skills)
[![Agent](https://img.shields.io/badge/Agent-OpenCode-green.svg)](https://opencode.ai/)

## 文件

| 文件 | 内容 |
|---|---|
| `SKILL.md` | 技能定义：frontmatter + When to Use、Prerequisites、两种 README 类型、Procedure、Results Table Rules、Skeleton、Pitfalls、Verification、Languages |
| `readme.md` | 英文 README（默认） |
| `readme.zh.md`、`readme.id.md`、`readme.ja.md`、`readme.fr.md`、`readme.ar.md`、`readme.ru.md` | 本 README 的中文、印尼文、日文、法文、阿拉伯文、俄文版本 |

## 1. 技能内容 (`SKILL.md`)

本技能包含两种 README 架构：

| 类型 | 位置 | 主要特征 |
|---|---|---|
| Type 1（portal） | 根目录 `readme.md` | `## Project` 文件夹表，`## N.` 每个子项目，`### N.1 Actual Results`，嵌套指引，`**Tools**` |
| Type 2（子项目） | 各文件夹的 readme | `## Notebook`/`## File`，`Alur analisis:`，`###` 深入小节，`## N. Actual Results`，Dependencies |

包含的部分：

0. Frontmatter（`name`、`description`、`platforms`、`metadata`）
1. When to Use 与 Prerequisites
2. Structure Overview（Type 1）+ Sub-project README（Type 2）
3. 每种类型的 Procedure 与完成标准
4. Results Table Rules
5. Skeleton Type 1 与 Type 2
6. Pitfalls 与 Verification
7. Languages 与 Localization

核心规则：每个 README 必须有 `Actual Results` 小节，填入真实数字（非占位符），关键值加粗并附日期/来源，失败要如实写明。

## 2. 实际结果

对 `SKILL.md` 的真实检查（非占位符）：

| 项目 | 数值 |
|---|---|
| 文件格式 | 单文件 SKILL.md，与 `antitextai` 同一模式 |
| Frontmatter | `name`、`description`（**57 字符**，< 60）、`platforms` 齐全 |
| Antitextai `verify --strict` | v0.1.0 与 v0.2.0 均为 **0 dirty** |
| 大小 | 12,497 字节（v0.1.0）；13,462 字节（v0.2.0） |
| 安装状态 | 已激活于 `~/.config/opencode/skills/readme-writing-capitalpluse/` |

## 目录结构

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

## 说明

- 这是技能包，不是分析仓库；本 README 为 Type 2 的适配版，用于说明文件夹内容。
- 未运行任何模型，"实际结果"记录的是真实检查结果。
- 语言：English（`readme.md`，默认）、Chinese（`readme.zh.md`）、Indonesian（`readme.id.md`）、Japanese（`readme.ja.md`）、French（`readme.fr.md`）、Arabic（`readme.ar.md`）、Russian（`readme.ru.md`）。
