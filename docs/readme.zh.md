# readme-writing-capitalpluse - README 写作技能

> 单文件技能（`SKILL.md`），用于按两种布局编写 README.md：portal README（Type 1）与子项目 README（Type 2）。

[![Format](https://img.shields.io/badge/Format-SKILL.md-blue.svg)](https://code.claude.com/docs/en/skills)
[![Agent](https://img.shields.io/badge/Agent-Codex,_Cursor,_Grok,_OpenCode,_pi,_Antigravity,_Claude_Code-green.svg)](https://github.com/satriazoid/readmeskill#installation)
[![Release](https://img.shields.io/badge/Release-v0.5.0-blue.svg)](https://github.com/satriazoid/readmeskill/releases)

[English](../readme.md) · **中文** · [Bahasa Indonesia](readme.id.md) · [Bahasa Melayu](readme.ms.md) · [日本語](readme.ja.md) · [Français](readme.fr.md) · [العربية](readme.ar.md) · [Русский](readme.ru.md) · [English (AU)](readme.au.md)

## 文件

| 文件 | 内容 |
|---|---|
| `SKILL.md` | 技能定义：frontmatter + When to Use、Prerequisites、两种 README 类型、Procedure、Results Table Rules、Skeleton、Pitfalls、Verification、Languages |
| `readme.md` | 英文 README（默认） |
| `docs/readme.zh.md`、`docs/readme.id.md`、`docs/readme.ms.md`、`docs/readme.ja.md`、`docs/readme.fr.md`、`docs/readme.ar.md`、`docs/readme.ru.md`、`docs/readme.au.md` | 本 README 的中文、印尼文、马来文、日文、法文、阿拉伯文、俄文、澳洲英文版本 |

## 安装

该技能是一个 Markdown 文件。把 `SKILL.md` 复制到你的代理扫描的技能文件夹即可；`docs/readme.*.md` 只是文档，不会被加载。

| 代理 | 技能文件夹 |
|---|---|
| Codex CLI | `~/.agents/skills/`（推荐）或 `~/.codex/skills/`（旧版） |
| Claude Code | `~/.claude/skills/` - 不读取 `~/.agents/skills` |
| Cursor, Grok | `~/.cursor/skills/`；两者也读取 `~/.agents/skills` |
| OpenCode | `~/.config/opencode/skills/`；也读取 `~/.agents/skills` 和 `~/.claude/skills` |
| pi | `~/.pi/agent/skills/`；也读取 `~/.agents/skills` |
| Antigravity CLI | `~/.gemini/config/skills/` 或 `~/.gemini/skills/`；也读取 `~/.agents/skills` |
| 不支持 SKILL.md 的代理 | 将 `SKILL.md` 的内容粘贴到 `AGENTS.md`、`CLAUDE.md` 或 `.cursor/rules/` |

Windows（PowerShell），共享文件夹：

```powershell
$dir = "$env:USERPROFILE\.agents\skills\readme-writing-capitalpluse"
New-Item -ItemType Directory -Force -Path $dir | Out-Null
Invoke-WebRequest "https://raw.githubusercontent.com/satriazoid/readmeskill/main/SKILL.md" -OutFile "$dir\SKILL.md"
```

Claude Code 请把 `.agents` 换成 `.claude`；OpenCode 原生文件夹请把 `.agents\skills` 换成 `.config\opencode\skills`。

macOS / Linux：

```bash
mkdir -p ~/.agents/skills/readme-writing-capitalpluse
curl -fsSL https://raw.githubusercontent.com/satriazoid/readmeskill/main/SKILL.md \
  -o ~/.agents/skills/readme-writing-capitalpluse/SKILL.md
```

Claude Code 需要第二份副本：

```bash
mkdir -p ~/.claude/skills/readme-writing-capitalpluse
curl -fsSL https://raw.githubusercontent.com/satriazoid/readmeskill/main/SKILL.md \
  -o ~/.claude/skills/readme-writing-capitalpluse/SKILL.md
```


项目级：把同一文件放到仓库根目录的 `.agents/skills/readme-writing-capitalpluse/SKILL.md`；Claude Code 在那里改读 `.claude/skills/`，Codex 也会读 `.codex/skills/`，Cursor 和 Grok 读取 `.cursor/skills/`。

步骤：

1. 按你的代理和操作系统运行上面的命令。
2. 重载代理。Claude Code 和 OpenCode 会监视技能文件夹并自动读取；Codex 和 Cursor 可能需要重启才能列出。
3. 确认文件开头为 `name: readme-writing-capitalpluse`。`description` 是代理匹配任务的依据，请保持原样。

若要固定到某个 release 而不是随 `main` 变动，把 URL 中的 `main` 换成当前标签 `v0.5.0`（`v0.4.0`、`v0.4.1` 仍可固定）。同一文件也附在 v0.5.0 release 上：https://github.com/satriazoid/readmeskill/releases/download/v0.5.0/SKILL.md。更新：重新运行同一命令，`-OutFile` 与 `-o` 都会覆盖原文件。

手动方式：打开 https://github.com/satriazoid/readmeskill/blob/main/SKILL.md，点击 Raw，另存为上述文件夹下的 `SKILL.md`。

该技能无需脚本、无需依赖、无需运行 shell 命令。

## 1. 技能内容 (`SKILL.md`)

本技能包含两种 README 架构：

| 类型 | 位置 | 主要特征 |
|---|---|---|
| Type 1（portal） | 根目录 `readme.md` | `## Project` 文件夹表，`## N.` 每个子项目，`### N.1 Actual Results`，嵌套指引，`**Tools**` |
| Type 2（子项目） | 各文件夹的 readme | `## Files`，`###` 深入小节，`## N. Actual Results`，Dependencies |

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
| Frontmatter | `name`、`description`（**79 字符**）、`platforms` 齐全 |
| Antitextai `verify --strict` | 本会话中未验证（命令未运行） |
| 大小 | **22,878 字节**（`SKILL.md`，v0.5.0）；`readme.md` **6,910 字节** |
| Release | 标签 **v0.5.0** 已推送；GitHub Release 于 **2026-12-25** 发布，附 `SKILL.md` 资产（**22,878 字节**） |
| 安装状态 | 已激活于 `~/.claude/skills/readme-writing-capitalpluse/` 和 `~/.config/opencode/skills/readme-writing-capitalpluse/` |
| Docs | `docs/` 下有 8 个变体，语言切换器中的所有目标均存在 |

## 目录结构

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

## 说明

- 这是技能包，不是分析仓库；本 README 为 Type 2 的适配版，用于说明文件夹内容。
- 未运行任何模型，"实际结果"记录的是真实检查结果。
- 语言：English（`readme.md`，默认）、Chinese（`docs/readme.zh.md`）、Indonesian（`docs/readme.id.md`）、Melayu（`docs/readme.ms.md`，可选）、Japanese（`docs/readme.ja.md`）、French（`docs/readme.fr.md`）、Arabic（`docs/readme.ar.md`）、Russian（`docs/readme.ru.md`）、English Australia（`docs/readme.au.md`，可选）。
