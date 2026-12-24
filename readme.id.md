# readme-writing-capitalpluse - Skill Penulisan README

> Skill tunggal (`SKILL.md`) untuk menulis README.md mengikuti skema CapitalPulse: README portal (Type 1) dan README sub-proyek (Type 2).

[![Format](https://img.shields.io/badge/Format-SKILL.md-blue.svg)](https://code.claude.com/docs/en/skills)
[![Agent](https://img.shields.io/badge/Agent-OpenCode-green.svg)](https://opencode.ai/)

## File

| File | Isi |
|---|---|
| `SKILL.md` | Definisi skill: frontmatter + When to Use, Prerequisites, dua tipe README, Procedure, Rules, Skeleton, Pitfalls, Verification |

## 1. Isi Skill (`SKILL.md`)

Skill ini mendokumentasikan dua skema README yang dipakai repo CapitalPulse:

| Tipe | Dipakai di | Ciri utama |
|---|---|---|
| Type 1 (portal) | `readme.md` root | `## Project` tabel folder, `## N.` per sub-proyek, `### N.1 Hasil Eksekusi Aktual`, pointer, `**Tools**` |
| Type 2 (sub-proyek) | readme tiap folder | `## Notebook`/`## File`, `Alur analisis:`, `###` deep-dive, `## N. Hasil Eksekusi Aktual`, Dependencies |

Bagian yang disediakan:

0. Frontmatter (`name`, `description`, `platforms`, `metadata`)
1. When to Use & Prerequisites
2. Structure Overview (Type 1) + Sub-project README (Type 2)
3. Procedure per tipe + completion criterion
4. Results Table Rules
5. Skeleton Type 1 & Type 2
6. Pitfalls & Verification

Aturan inti: setiap README wajib punya bagian `Hasil Eksekusi Aktual` berisi angka nyata (bukan placeholder), nilai kunci di-bold dengan tanggal/sumber, dan kegagalan ditulis apa adanya.

## 2. Hasil Eksekusi Aktual

Pengecekan nyata atas `SKILL.md` (bukan placeholder):

| Item | Nilai |
|---|---|
| Format file | SKILL.md tunggal, pola sama dengan `antitextai` |
| Frontmatter | `name`, `description` (**57 char**, < 60), `platforms` lengkap |
| Antitextai `verify --strict` | **0 dirty** |
| Ukuran | 12,497 byte (v0.1.0; v0.2.0 menambah bagian Languages dan belum diukur ulang) |
| Status pasang | aktif di `~/.config/opencode/skills/readme-writing-capitalpluse/` |

## Struktur Folder

```
readmeskill/
├── SKILL.md
├── readme.md
├── readme.zh.md
└── readme.id.md
```

## Catatan

- Ini paket skill, bukan repo analisis; README ini adaptasi Type 2 untuk mendokumentasikan isi folder.
- Tidak ada model yang dijalankan, sehingga "Hasil Eksekusi Aktual" berisi hasil pengecekan nyata.
- Bahasa: English (`readme.md`, default), Chinese (`readme.zh.md`), Indonesian (`readme.id.md`).
- Sumber skema: `CapitalPluse/readme.md` beserta 5 sub-readme-nya.
