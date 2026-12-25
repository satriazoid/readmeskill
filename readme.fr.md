# readme-writing-capitalpluse - Compétence de rédaction de README

> Compétence en un seul fichier (`SKILL.md`) pour rédiger README.md selon deux structures : README portail (Type 1) et README de sous-projet (Type 2).

[![Format](https://img.shields.io/badge/Format-SKILL.md-blue.svg)](https://code.claude.com/docs/en/skills)
[![Agent](https://img.shields.io/badge/Agent-OpenCode-green.svg)](https://opencode.ai/)

## Fichiers

| Fichier | Contenu |
|---|---|
| `SKILL.md` | Définition de la compétence : frontmatter + When to Use, Prerequisites, deux types de README, Procedure, Results Table Rules, Skeleton, Pitfalls, Verification, Languages |
| `readme.md` | README en anglais (par défaut) |
| `readme.zh.md`, `readme.id.md`, `readme.ja.md`, `readme.fr.md`, `readme.ar.md`, `readme.ru.md` | Ce README en chinois, indonésien, japonais, français, arabe et russe |

## 1. Contenu de la compétence (`SKILL.md`)

Cette compétence couvre deux schémas de README :

| Type | Emplacement | Caractéristiques |
|---|---|---|
| Type 1 (portail) | `readme.md` à la racine | tableau `## Project` des dossiers, `## N.` par sous-projet, `### N.1 Actual Results`, renvoi vers le README imbriqué, `**Tools**` |
| Type 2 (sous-projet) | le readme de chaque dossier | `## Notebook`/`## File`, `Alur analisis:`, sections `###` détaillées, `## N. Actual Results`, Dependencies |

Sections fournies :

0. Frontmatter (`name`, `description`, `platforms`, `metadata`)
1. When to Use et Prerequisites
2. Structure Overview (Type 1) + Sub-project README (Type 2)
3. Procedure par type et critère de complétion
4. Results Table Rules
5. Skeleton Type 1 et Type 2
6. Pitfalls et Verification
7. Languages et Localization

Règle centrale : chaque README doit contenir une section `Actual Results` avec des chiffres réels (pas de placeholders), les valeurs décisives en gras avec date ou source, et les échecs écrits tels quels.

## 2. Résultats réels

Vérifications réelles sur `SKILL.md` (pas des placeholders) :

| Élément | Valeur |
|---|---|
| Format du fichier | SKILL.md unique, même modèle que `antitextai` |
| Frontmatter | `name`, `description` (**57 caractères**, < 60), `platforms` complet |
| Antitextai `verify --strict` | **0 dirty** pour v0.1.0 et v0.2.0 |
| Taille | 12 497 octets (v0.1.0) ; 13 462 octets (v0.2.0) |
| État d'installation | actif dans `~/.config/opencode/skills/readme-writing-capitalpluse/` |

## Arborescence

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

## Remarques

- C'est un paquet de compétence, pas un dépôt d'analyse ; ce README est une adaptation du Type 2 qui documente le contenu du dossier.
- Aucun modèle n'a été exécuté : "Résultats réels" contient les vérifications effectuées.
- Langues : English (`readme.md`, défaut), Chinese (`readme.zh.md`), Indonesian (`readme.id.md`), Japanese (`readme.ja.md`), French (`readme.fr.md`), Arabic (`readme.ar.md`), Russian (`readme.ru.md`).
