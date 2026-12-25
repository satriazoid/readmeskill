# readme-writing-capitalpluse - مهارة كتابة README

> مهارة في ملف واحد (`SKILL.md`) لكتابة README.md وفق هيكلين: README بوابة (Type 1) و README مشروع فرعي (Type 2).

[![Format](https://img.shields.io/badge/Format-SKILL.md-blue.svg)](https://code.claude.com/docs/en/skills)
[![Agent](https://img.shields.io/badge/Agent-OpenCode-green.svg)](https://opencode.ai/)

## الملفات

| الملف | المحتوى |
|---|---|
| `SKILL.md` | تعريف المهارة: frontmatter + When to Use و Prerequisites ونوعا README و Procedure و Results Table Rules و Skeleton و Pitfalls و Verification و Languages |
| `readme.md` | نسخة README بالإنجليزية (الافتراضية) |
| `readme.zh.md` و `readme.id.md` و `readme.ja.md` و `readme.fr.md` و `readme.ar.md` و `readme.ru.md` | هذا README بالصينية والإندونيسية واليابانية والفرنسية والعربية والروسية |

## 1. محتوى المهارة (`SKILL.md`)

تغطي هذه المهارة هيكلين لملف README:

| النوع | الموضع | الخصائص |
|---|---|---|
| Type 1 (بوابة) | `readme.md` في الجذر | جدول `## Project` للمجلدات، `## N.` لكل مشروع فرعي، `### N.1 Actual Results`، إحالة إلى README الداخلي، `**Tools**` |
| Type 2 (مشروع فرعي) | readme كل مجلد | `## Notebook`/`## File`، `Alur analisis:`، أقسام `###` التفصيلية، `## N. Actual Results`، Dependencies |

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
| Frontmatter | `name` و `description` (**57 حرفا**، أقل من 60) و `platforms` كامل |
| Antitextai `verify --strict` | **0 dirty** في v0.1.0 و v0.2.0 |
| الحجم | 12,497 بايت (v0.1.0)؛ 13,462 بايت (v0.2.0) |
| حالة التثبيت | مفعّلة في `~/.config/opencode/skills/readme-writing-capitalpluse/` |

## هيكل المجلد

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

## ملاحظات

- هذه حزمة مهارة، وليست مستودع تحليل؛ هذا README نسخة معدّلة من Type 2 لتوثيق محتويات المجلد.
- لم يُشغَّل أي نموذج، لذلك يسجل قسم "النتائج الفعلية" نتائج الفحص الحقيقية.
- اللغات: English (`readme.md`، الافتراضية)، Chinese (`readme.zh.md`)، Indonesian (`readme.id.md`)، Japanese (`readme.ja.md`)، French (`readme.fr.md`)، Arabic (`readme.ar.md`)، Russian (`readme.ru.md`).
