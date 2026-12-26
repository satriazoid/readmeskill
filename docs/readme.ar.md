# readme-writing-capitalpluse - مهارة كتابة README

> مهارة في ملف واحد (`SKILL.md`) لكتابة README.md وفق هيكلين: README بوابة (Type 1) و README مشروع فرعي (Type 2).

[![Format](https://img.shields.io/badge/Format-SKILL.md-blue.svg)](https://code.claude.com/docs/en/skills)
[![Agent](https://img.shields.io/badge/Agent-Codex,_Cursor,_Grok,_OpenCode,_pi,_Antigravity,_Claude_Code-green.svg)](https://github.com/satriazoid/readmeskill#installation)
[![Release](https://img.shields.io/badge/Release-v0.5.0-blue.svg)](https://github.com/satriazoid/readmeskill/releases)

[English](../readme.md) · [中文](readme.zh.md) · [Bahasa Indonesia](readme.id.md) · [Bahasa Melayu](readme.ms.md) · [日本語](readme.ja.md) · [Français](readme.fr.md) · **العربية** · [Русский](readme.ru.md) · [English (AU)](readme.au.md)

## الملفات

| الملف | المحتوى |
|---|---|
| `SKILL.md` | تعريف المهارة: frontmatter + When to Use و Prerequisites ونوعا README و Procedure و Results Table Rules و Skeleton و Pitfalls و Verification و Languages |
| `readme.md` | نسخة README بالإنجليزية (الافتراضية) |
| `docs/readme.zh.md` و `docs/readme.id.md` و `docs/readme.ms.md` و `docs/readme.ja.md` و `docs/readme.fr.md` و `docs/readme.ar.md` و `docs/readme.ru.md` و `docs/readme.au.md` | هذا README بالصينية والإندونيسية والماليزية واليابانية والفرنسية والعربية والروسية والإنجليزية الأسترالية |

## التثبيت

المهارة ملف Markdown واحد. انسخ `SKILL.md` إلى مجلد المهارات الذي يفحصه وكيلك؛ ملفات `docs/readme.*.md` مجرد توثيق ولا تُحمَّل أبدًا.

| الوكيل | مجلد المهارات |
|---|---|
| Codex CLI | `~/.agents/skills/` (موصى به) أو `~/.codex/skills/` (قديم) |
| Claude Code | `~/.claude/skills/` - لا يقرأ `~/.agents/skills` |
| Cursor, Grok | `~/.cursor/skills/`; كلاهما يقرآن أيضًا `~/.agents/skills` |
| OpenCode | `~/.config/opencode/skills/`; يقرأ أيضًا `~/.agents/skills` و `~/.claude/skills` |
| pi | `~/.pi/agent/skills/`; يقرأ أيضًا `~/.agents/skills` |
| Antigravity CLI | `~/.gemini/config/skills/` أو `~/.gemini/skills/`; يقرأ أيضًا `~/.agents/skills` |
| وكيل بدون تحميل SKILL.md | الصق محتوى `SKILL.md` في `AGENTS.md` أو `CLAUDE.md` أو `.cursor/rules/` |

Windows (PowerShell)، المجلد المشترك:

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

Claude Code يحتاج إلى نسخة ثانية:

```bash
mkdir -p ~/.claude/skills/readme-writing-capitalpluse
curl -fsSL https://raw.githubusercontent.com/satriazoid/readmeskill/main/SKILL.md \
  -o ~/.claude/skills/readme-writing-capitalpluse/SKILL.md
```


على مستوى المشروع: ضع نفس الملف في `.agents/skills/readme-writing-capitalpluse/SKILL.md` في جذر المستودع؛ يقرأ Claude Code `.claude/skills/` هناك، ويقرأ Codex أيضًا `.codex/skills/`، ويقرأ Cursor و Grok `.cursor/skills/`.

الخطوات:

1. نفِّذ الأمر المطابق لوكيلك ونظام تشغيلك.
2. أعد تحميل الوكيل. يراقب Claude Code و OpenCode مجلد مهاراتهما ويلتقطانه؛ وقد يحتاج Codex و Cursor إلى إعادة تشغيل لإدراجه.
3. تأكد أن الملف يبدأ بـ `name: readme-writing-capitalpluse`. `description` هو ما يطابق عليه الوكيل المهام، فاتركه دون تغيير.

للتثبيت على release بدلًا من تتبع `main`، استبدل `main` في الرابط بالـtag الحالي `v0.5.0` (وما زال **v0.4.0** و **v0.4.1** قابلين للتثبيت). الملف نفسه مرفق أيضًا بـ release v0.5.0: https://github.com/satriazoid/readmeskill/releases/download/v0.5.0/SKILL.md. التحديث: أعد تشغيل نفس الأمر؛ يستبدل `-OutFile` و `-o` الملف الموجود.

الطريقة اليدوية: افتح https://github.com/satriazoid/readmeskill/blob/main/SKILL.md، وانقر Raw، واحفظ الصفحة باسم `SKILL.md` في المجلد أعلاه.

لا تحتاج المهارة إلى نصوص برمجية أو حزم أو أوامر shell.

## 1. محتوى المهارة (`SKILL.md`)

تغطي هذه المهارة هيكلين لملف README:

| النوع | الموضع | الخصائص |
|---|---|---|
| Type 1 (بوابة) | `readme.md` في الجذر | جدول `## Project` للمجلدات، `## N.` لكل مشروع فرعي، `### N.1 Actual Results`، إحالة إلى README الداخلي، `**Tools**` |
| Type 2 (مشروع فرعي) | readme كل مجلد | `## Files`، أقسام `###` التفصيلية، `## N. Actual Results`، Dependencies |

الأقسام المتوفرة:

0. Frontmatter (`name` و `description` و `platforms` و `metadata`)
1. When to Use و Prerequisites
2. Structure Overview (Type 1) + Sub-project README (Type 2)
3. Procedure لكل نوع مع معيار الإكمال
4. Results Table Rules
5. Skeleton للنوعين Type 1 و Type 2
6. Pitfalls و Verification
7. Languages و Localization

القاعدة الأساسية: كل README يجب أن يحتوي قسم `Actual Results` بأرقام حقيقية (لا placeholders)، والقيم الحاسمة بخط عريض مع التاريخ أو المصدر، والإخفاقات تُكتب كما هي دون تجميل.

## 2. النتائج الفعلية

فحوصات حقيقية على `SKILL.md` (ليست placeholders):

| البند | القيمة |
|---|---|
| صيغة الملف | SKILL.md واحد، بنفس نمط `antitextai` |
| Frontmatter | `name` و `description` (**79 حرفا**) و `platforms` كامل |
| Antitextai `verify --strict` | غير مُتحقق منه في هذه الجلسة (الأمر لم يُنفَّذ) |
| الحجم | **22,878 بايت** (`SKILL.md`، v0.5.0)؛ `readme.md` **6,910 بايت** |
| الإصدار | tag **v0.5.0**؛ GitHub Release منشور في **2026-12-25** مع أصل `SKILL.md` (**22,878 بايت**) |
| Docs | 8 نسخ تحت `docs/`، جميع أهداف محوّل اللغة موجودة |
| حالة التثبيت | مفعّلة في `~/.claude/skills/readme-writing-capitalpluse/` و `~/.config/opencode/skills/readme-writing-capitalpluse/` |

## هيكل المجلد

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

## ملاحظات

- هذه حزمة مهارة، وليست مستودع تحليل؛ هذا README نسخة معدّلة من Type 2 لتوثيق محتويات المجلد.
- لم يُشغَّل أي نموذج، لذلك يسجل قسم "النتائج الفعلية" نتائج الفحص الحقيقية.
- اللغات: English (`readme.md`، الافتراضية)، Chinese (`docs/readme.zh.md`)، Indonesian (`docs/readme.id.md`)، Melayu (`docs/readme.ms.md`، اختياري)، Japanese (`docs/readme.ja.md`)، French (`docs/readme.fr.md`)، Arabic (`docs/readme.ar.md`)، Russian (`docs/readme.ru.md`)، English Australia (`docs/readme.au.md`، اختياري).
