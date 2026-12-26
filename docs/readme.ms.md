# readme-writing-capitalpluse - Kemahiran Menulis README

> Kemahiran satu fail (`SKILL.md`) untuk menulis README.md dalam dua susun atur: README portal (Type 1) dan README sub-projek (Type 2).

[![Format](https://img.shields.io/badge/Format-SKILL.md-blue.svg)](https://code.claude.com/docs/en/skills)
[![Agent](https://img.shields.io/badge/Agent-Codex,_Cursor,_Grok,_OpenCode,_pi,_Antigravity,_Claude_Code-green.svg)](https://github.com/satriazoid/readmeskill#installation)
[![Release](https://img.shields.io/badge/Release-v0.5.0-blue.svg)](https://github.com/satriazoid/readmeskill/releases)

[English](../readme.md) · [中文](readme.zh.md) · [Bahasa Indonesia](readme.id.md) · **Bahasa Melayu** · [日本語](readme.ja.md) · [Français](readme.fr.md) · [العربية](readme.ar.md) · [Русский](readme.ru.md) · [English (AU)](readme.au.md)

## Fail

| Fail | Kandungan |
|---|---|
| `SKILL.md` | Definisi kemahiran: frontmatter + When to Use, Prerequisites, dua jenis README, Procedure, Results Table Rules, Skeleton, Pitfalls, Verification, Languages |
| `readme.md` | README bahasa Inggeris (lalai) |
| `docs/readme.zh.md`, `docs/readme.id.md`, `docs/readme.ms.md`, `docs/readme.ja.md`, `docs/readme.fr.md`, `docs/readme.ar.md`, `docs/readme.ru.md`, `docs/readme.au.md` | README ini dalam bahasa Cina, Indonesia, Melayu, Jepun, Perancis, Arab, Rusia, dan Inggeris Australia |

## Pemasangan

Kemahiran ini ialah satu fail Markdown. Salin `SKILL.md` ke folder kemahiran yang diimbas oleh ejen anda; fail `docs/readme.*.md` hanyalah dokumentasi dan tidak dimuatkan.

| Ejen | Folder kemahiran |
|---|---|
| Codex CLI | `~/.agents/skills/` (utama), `~/.codex/skills/` (lama) |
| Claude Code | `~/.claude/skills/` - tidak membaca `~/.agents/skills` |
| Cursor, Grok | `~/.cursor/skills/`; kedua-duanya juga membaca `~/.agents/skills` |
| OpenCode | `~/.config/opencode/skills/`; juga membaca `~/.agents/skills` dan `~/.claude/skills` |
| pi | `~/.pi/agent/skills/`; juga membaca `~/.agents/skills` |
| Antigravity CLI | `~/.gemini/config/skills/` atau `~/.gemini/skills/`; juga membaca `~/.agents/skills` |
| Ejen tanpa pemuat SKILL.md | tampal kandungan `SKILL.md` ke `AGENTS.md`, `CLAUDE.md`, atau `.cursor/rules/` |

`~/.agents/skills/` ialah satu folder yang dibaca oleh Codex, Cursor, Grok, OpenCode, pi, dan Antigravity. Claude Code ialah pengecualian: ia memerlukan salinan sendiri di `~/.claude/skills/`.

Windows (PowerShell), folder kongsi:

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

Claude Code memerlukan salinan kedua:

```bash
mkdir -p ~/.claude/skills/readme-writing-capitalpluse
curl -fsSL https://raw.githubusercontent.com/satriazoid/readmeskill/main/SKILL.md \
  -o ~/.claude/skills/readme-writing-capitalpluse/SKILL.md
```

Tahap projek: letakkan fail yang sama di `.agents/skills/readme-writing-capitalpluse/SKILL.md` pada akar repo; Claude Code membaca `.claude/skills/` di sana, Codex juga membaca `.codex/skills/`, dan Cursor serta Grok membaca `.cursor/skills/`.

Langkah:

1. Jalankan arahan mengikut ejen dan OS anda.
2. Muat semula ejen. Claude Code dan OpenCode memantau folder kemahiran dan terus membacanya; Codex dan Cursor mungkin perlu dimulakan semula agar berdaftar.
3. Pastikan fail bermula dengan `name: readme-writing-capitalpluse`. `description` ialah asas ejen memadankan tugas, jadi biarkan sahaja.

Untuk mengunci kepada release tertentu dan bukannya mengikut `main`, ganti `main` dalam URL dengan tag semasa `v0.5.0` (`v0.4.0` dan `v0.4.1` masih boleh dikunci). Fail yang sama juga dilampirkan pada release v0.5.0: https://github.com/satriazoid/readmeskill/releases/download/v0.5.0/SKILL.md. Kemas kini: jalankan arahan yang sama sekali lagi; `-OutFile` dan `-o` menimpa fail sedia ada.

Cara manual: buka https://github.com/satriazoid/readmeskill/blob/main/SKILL.md, klik Raw, kemudian simpan sebagai `SKILL.md` dalam folder di atas.

Kemahiran ini tidak memerlukan skrip, pakej, atau arahan shell.

## 1. Kandungan Kemahiran (`SKILL.md`)

Kemahiran ini merangkumi dua skema README:

| Jenis | Digunakan di | Ciri utama |
|---|---|---|
| Type 1 (portal) | `readme.md` akar | `## Project` jadual folder, `## N.` per sub-projek, `### N.1 Hasil Eksekusi Aktual`, penunjuk, `**Tools**` |
| Type 2 (sub-projek) | readme setiap folder | `## Files`, `Alur analisis:`, `###` penerokaan mendalam, `## N. Hasil Eksekusi Aktual`, Dependencies |

Bahagian yang disediakan:

0. Frontmatter (`name`, `description`, `platforms`, `metadata`)
1. When to Use & Prerequisites
2. Structure Overview (Type 1) + Sub-project README (Type 2)
3. Procedure per jenis + kriteria siap
4. Results Table Rules
5. Skeleton Type 1 & Type 2
6. Pitfalls & Verification
7. Languages & Localization

Peraturan teras: setiap README wajib mempunyai bahagian `Hasil Eksekusi Aktual` yang mengandungi angka sebenar (bukan placeholder), nilai utama ditebalkan dengan tarikh/sumber, dan kegagalan ditulis seadanya.

## 2. Hasil Eksekusi Aktual

Pemeriksaan sebenar ke atas `SKILL.md` (bukan placeholder):

| Item | Nilai |
|---|---|
| Format fail | SKILL.md tunggal, corak sama dengan `antitextai` |
| Frontmatter | `name`, `description` (**79 aksara**), `platforms` lengkap |
| Antitextai `verify --strict` | tidak disahkan dalam sesi ini (arahan tidak dijalankan) |
| Saiz | **22.878 bait** (`SKILL.md`, v0.5.0); `readme.md` **6.910 bait** |
| Rilis | tag **v0.5.0**; GitHub Release diterbitkan **2026-12-25** dengan aset `SKILL.md` (**22.878 bait**) |
| Status pasang | aktif di `~/.claude/skills/readme-writing-capitalpluse/` dan `~/.config/opencode/skills/readme-writing-capitalpluse/` |
| Docs | 8 varian di bawah `docs/`, semua sasaran pengalih bahasa wujud |

## Struktur Folder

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

## Catatan

- Ini pakej kemahiran, bukan repo analisis; README ini ialah adaptasi Type 2 untuk mendokumentasikan kandungan folder.
- Tiada model dijalankan, jadi "Hasil Eksekusi Aktual" merekodkan hasil pemeriksaan sebenar.
- Bahasa: English (`readme.md`, lalai), Chinese (`docs/readme.zh.md`), Indonesian (`docs/readme.id.md`), Melayu (`docs/readme.ms.md`, optional), Japanese (`docs/readme.ja.md`), French (`docs/readme.fr.md`), Arabic (`docs/readme.ar.md`), Russian (`docs/readme.ru.md`), English Australia (`docs/readme.au.md`, optional).
- Untuk pendidikan, penerokaan, dan penyelidikan sahaja.
