# readme-writing-capitalpluse - Skill Penulisan README

> Skill tunggal (`SKILL.md`) untuk menulis README.md dalam dua tata letak: README portal (Type 1) dan README sub-proyek (Type 2).

[![Format](https://img.shields.io/badge/Format-SKILL.md-blue.svg)](https://code.claude.com/docs/en/skills)
[![Agent](https://img.shields.io/badge/Agent-Codex,_Cursor,_Grok,_OpenCode,_pi,_Antigravity,_Claude_Code-green.svg)](https://github.com/satriazoid/readmeskill#installation)
[![Release](https://img.shields.io/badge/Release-v0.5.0-blue.svg)](https://github.com/satriazoid/readmeskill/releases)

[English](../readme.md) · [中文](readme.zh.md) · **Bahasa Indonesia** · [Bahasa Melayu](readme.ms.md) · [日本語](readme.ja.md) · [Français](readme.fr.md) · [العربية](readme.ar.md) · [Русский](readme.ru.md) · [English (AU)](readme.au.md)

## File

| File | Isi |
|---|---|
| `SKILL.md` | Definisi skill: frontmatter + When to Use, Prerequisites, dua tipe README, Procedure, Results Table Rules, Skeleton, Pitfalls, Verification, Languages |
| `readme.md` | README bahasa Inggris (default) |
| `docs/readme.zh.md`, `docs/readme.id.md`, `docs/readme.ms.md`, `docs/readme.ja.md`, `docs/readme.fr.md`, `docs/readme.ar.md`, `docs/readme.ru.md`, `docs/readme.au.md` | README ini dalam bahasa Mandarin, Indonesia, Melayu, Jepang, Prancis, Arab, Rusia, dan Inggris Australia |

## Pemasangan

Skill ini adalah satu file Markdown. Salin `SKILL.md` ke folder skill yang dipindai agen Anda; file `docs/readme.*.md` hanya dokumentasi dan tidak pernah dimuat.

| Agen | Folder skill |
|---|---|
| Codex CLI | `~/.agents/skills/` (utama), `~/.codex/skills/` (lama) |
| Claude Code | `~/.claude/skills/` - tidak membaca `~/.agents/skills` |
| Cursor, Grok | `~/.cursor/skills/`; keduanya juga membaca `~/.agents/skills` |
| OpenCode | `~/.config/opencode/skills/`; juga membaca `~/.agents/skills` dan `~/.claude/skills` |
| pi | `~/.pi/agent/skills/`; juga membaca `~/.agents/skills` |
| Antigravity CLI | `~/.gemini/config/skills/` atau `~/.gemini/skills/`; juga membaca `~/.agents/skills` |
| Agen tanpa pemuat SKILL.md | tempel isi `SKILL.md` ke `AGENTS.md`, `CLAUDE.md`, atau `.cursor/rules/` |

`~/.agents/skills/` adalah satu folder yang dibaca Codex, Cursor, Grok, OpenCode, pi, dan Antigravity. Claude Code pengecualian: ia butuh salinan sendiri di `~/.claude/skills/`.

Windows (PowerShell), folder bersama:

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

Claude Code butuh salinan kedua:

```bash
mkdir -p ~/.claude/skills/readme-writing-capitalpluse
curl -fsSL https://raw.githubusercontent.com/satriazoid/readmeskill/main/SKILL.md \
  -o ~/.claude/skills/readme-writing-capitalpluse/SKILL.md
```

Tingkat proyek: taruh file yang sama di `.agents/skills/readme-writing-capitalpluse/SKILL.md` di akar repo; Claude Code membaca `.claude/skills/` di sana, Codex juga membaca `.codex/skills/`, dan Cursor serta Grok membaca `.cursor/skills/`.

Langkah:

1. Jalankan perintah sesuai agen dan OS Anda.
2. Muat ulang agen. Claude Code dan OpenCode memantau folder skill dan langsung membacanya; Codex dan Cursor mungkin perlu restart agar terdaftar.
3. Pastikan file diawali `name: readme-writing-capitalpluse`. `description` adalah dasar agen mencocokkan tugas, jadi biarkan apa adanya.

Untuk mengunci ke release tertentu alih-alih mengikuti `main`, ganti `main` pada URL dengan tag saat ini `v0.5.0` (`v0.4.0` dan `v0.4.1` masih bisa dipatok). File yang sama juga dilampirkan pada release v0.5.0: https://github.com/satriazoid/readmeskill/releases/download/v0.5.0/SKILL.md. Memperbarui: jalankan perintah yang sama lagi; `-OutFile` dan `-o` menimpa file lama.

Cara manual: buka https://github.com/satriazoid/readmeskill/blob/main/SKILL.md, klik Raw, lalu simpan sebagai `SKILL.md` di folder di atas.

Skill ini tidak butuh skrip, paket, atau perintah shell apa pun.

## 1. Isi Skill (`SKILL.md`)

Skill ini mencakup dua skema README:

| Tipe | Dipakai di | Ciri utama |
|---|---|---|
| Type 1 (portal) | `readme.md` root | `## Project` tabel folder, `## N.` per sub-proyek, `### N.1 Hasil Eksekusi Aktual`, pointer, `**Tools**` |
| Type 2 (sub-proyek) | readme tiap folder | `## Files`, `Alur analisis:`, `###` deep-dive, `## N. Hasil Eksekusi Aktual`, Dependencies |

Bagian yang disediakan:

0. Frontmatter (`name`, `description`, `platforms`, `metadata`)
1. When to Use & Prerequisites
2. Structure Overview (Type 1) + Sub-project README (Type 2)
3. Procedure per tipe + completion criterion
4. Results Table Rules
5. Skeleton Type 1 & Type 2
6. Pitfalls & Verification
7. Languages & Localization

Aturan inti: setiap README wajib punya bagian `Hasil Eksekusi Aktual` berisi angka nyata (bukan placeholder), nilai kunci di-bold dengan tanggal/sumber, dan kegagalan ditulis apa adanya.

## 2. Hasil Eksekusi Aktual

Pengecekan nyata atas `SKILL.md` (bukan placeholder):

| Item | Nilai |
|---|---|
| Format file | SKILL.md tunggal, pola sama dengan `antitextai` |
| Frontmatter | `name`, `description` (**79 char**), `platforms` lengkap |
| Antitextai `verify --strict` | tidak diverifikasi di sesi ini (perintah tidak dijalankan) |
| Ukuran | **22.878 byte** (`SKILL.md`, v0.5.0); `readme.md` **6.910 byte** |
| Rilis | tag **v0.5.0**; GitHub Release terbit **2026-12-25** dengan aset `SKILL.md` (**22.878 byte**) |
| Status pasang | aktif di `~/.claude/skills/readme-writing-capitalpluse/` dan `~/.config/opencode/skills/readme-writing-capitalpluse/` |
| Docs | 8 varian di bawah `docs/`, semua target pengalih bahasa ada |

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

- Ini paket skill, bukan repo analisis; README ini adaptasi Type 2 untuk mendokumentasikan isi folder.
- Tidak ada model yang dijalankan, sehingga "Hasil Eksekusi Aktual" berisi hasil pengecekan nyata.
- Bahasa: English (`readme.md`, default), Chinese (`docs/readme.zh.md`), Indonesian (`docs/readme.id.md`), Melayu (`docs/readme.ms.md`, opsional), Japanese (`docs/readme.ja.md`), French (`docs/readme.fr.md`), Arabic (`docs/readme.ar.md`), Russian (`docs/readme.ru.md`), Inggris Australia (`docs/readme.au.md`, opsional).
