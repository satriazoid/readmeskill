# readme-writing-capitalpluse - Compétence de rédaction de README

> Compétence en un seul fichier (`SKILL.md`) pour rédiger README.md selon deux structures : README portail (Type 1) et README de sous-projet (Type 2).

[![Format](https://img.shields.io/badge/Format-SKILL.md-blue.svg)](https://code.claude.com/docs/en/skills)
[![Agent](https://img.shields.io/badge/Agent-Codex,_Cursor,_Grok,_OpenCode,_pi,_Antigravity,_Claude_Code-green.svg)](https://github.com/satriazoid/readmeskill#installation)
[![Release](https://img.shields.io/badge/Release-v0.5.0-blue.svg)](https://github.com/satriazoid/readmeskill/releases)

[English](../readme.md) · [中文](readme.zh.md) · [Bahasa Indonesia](readme.id.md) · [Bahasa Melayu](readme.ms.md) · [日本語](readme.ja.md) · **Français** · [العربية](readme.ar.md) · [Русский](readme.ru.md) · [English (AU)](readme.au.md)

## Fichiers

| Fichier | Contenu |
|---|---|
| `SKILL.md` | Définition de la compétence : frontmatter + When to Use, Prerequisites, deux types de README, Procedure, Results Table Rules, Skeleton, Pitfalls, Verification, Languages |
| `readme.md` | README en anglais (par défaut) |
| `docs/readme.zh.md`, `docs/readme.id.md`, `docs/readme.ms.md`, `docs/readme.ja.md`, `docs/readme.fr.md`, `docs/readme.ar.md`, `docs/readme.ru.md`, `docs/readme.au.md` | Ce README en chinois, indonésien, malais, japonais, français, arabe, russe et anglais australien |

## Installation

La compétence est un seul fichier Markdown. Copiez `SKILL.md` dans le dossier de compétences scanné par votre agent ; les fichiers `docs/readme.*.md` ne servent que de documentation et ne sont jamais chargés.

| Agent | Dossier de compétences |
|---|---|
| Codex CLI | `~/.agents/skills/` (recommandé) ou `~/.codex/skills/` (hérité) |
| Claude Code | `~/.claude/skills/` - il ne lit pas `~/.agents/skills` |
| Cursor, Grok | `~/.cursor/skills/` ; tous deux lisent aussi `~/.agents/skills` |
| OpenCode | `~/.config/opencode/skills/` ; lit aussi `~/.agents/skills` et `~/.claude/skills` |
| pi | `~/.pi/agent/skills/` ; lit aussi `~/.agents/skills` |
| Antigravity CLI | `~/.gemini/config/skills/` ou `~/.gemini/skills/` ; lit aussi `~/.agents/skills` |
| Agent sans chargement de SKILL.md | collez le corps de `SKILL.md` dans `AGENTS.md`, `CLAUDE.md` ou `.cursor/rules/` |

Windows (PowerShell), dossier partagé :

```powershell
$dir = "$env:USERPROFILE\.agents\skills\readme-writing-capitalpluse"
New-Item -ItemType Directory -Force -Path $dir | Out-Null
Invoke-WebRequest "https://raw.githubusercontent.com/satriazoid/readmeskill/main/SKILL.md" -OutFile "$dir\SKILL.md"
```

macOS / Linux :

```bash
mkdir -p ~/.agents/skills/readme-writing-capitalpluse
curl -fsSL https://raw.githubusercontent.com/satriazoid/readmeskill/main/SKILL.md \
  -o ~/.agents/skills/readme-writing-capitalpluse/SKILL.md
```

Claude Code a besoin de la seconde copie :

```bash
mkdir -p ~/.claude/skills/readme-writing-capitalpluse
curl -fsSL https://raw.githubusercontent.com/satriazoid/readmeskill/main/SKILL.md \
  -o ~/.claude/skills/readme-writing-capitalpluse/SKILL.md
```


Portée projet : placez le même fichier dans `.agents/skills/readme-writing-capitalpluse/SKILL.md` à la racine du dépôt ; Claude Code y lit `.claude/skills/`, Codex lit aussi `.codex/skills/`, et Cursor et Grok lisent `.cursor/skills/`.

Étapes :

1. Exécutez la commande correspondant à votre agent et à votre OS.
2. Rechargez l'agent. Claude Code et OpenCode surveillent leur dossier de compétences et l'adoptent ; Codex et Cursor peuvent nécessiter un redémarrage pour le lister.
3. Vérifiez que le fichier commence par `name: readme-writing-capitalpluse`. `description` est ce que l'agent utilise pour correspondre aux tâches, alors laissez-la intacte.

Pour épingler une release au lieu de suivre `main`, remplacez `main` dans l'URL par le tag courant `v0.5.0` (`v0.4.0` et `v0.4.1` restent épinglables). Le même fichier est aussi attaché à la release v0.5.0 : https://github.com/satriazoid/readmeskill/releases/download/v0.5.0/SKILL.md. Mise à jour : relancez la même commande ; `-OutFile` et `-o` écrasent le fichier existant.

Méthode manuelle : ouvrez https://github.com/satriazoid/readmeskill/blob/main/SKILL.md, cliquez sur Raw, puis enregistrez la page sous `SKILL.md` dans le dossier ci-dessus.

La compétence ne requiert ni script, ni paquet, ni commande shell.

## 1. Contenu de la compétence (`SKILL.md`)

Cette compétence couvre deux schémas de README :

| Type | Emplacement | Caractéristiques |
|---|---|---|
| Type 1 (portail) | `readme.md` à la racine | tableau `## Project` des dossiers, `## N.` par sous-projet, `### N.1 Actual Results`, renvoi vers le README imbriqué, `**Tools**` |
| Type 2 (sous-projet) | le readme de chaque dossier | `## Files`, sections `###` détaillées, `## N. Actual Results`, Dependencies |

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
| Frontmatter | `name`, `description` (**79 caractères**), `platforms` complet |
| Antitextai `verify --strict` | non vérifié dans cette session (commande non exécutée) |
| Taille | **22 878 octets** (`SKILL.md`, v0.5.0) ; `readme.md` **6 910 octets** |
| Release | tag **v0.5.0** ; GitHub Release publiée le **2026-12-25** avec un asset `SKILL.md` (**22 878 octets**) |
| État d'installation | actif dans `~/.claude/skills/readme-writing-capitalpluse/` et `~/.config/opencode/skills/readme-writing-capitalpluse/` |
| Docs | 8 variantes sous `docs/`, toutes les cibles du sélecteur de langue existent |

## Arborescence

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

## Remarques

- C'est un paquet de compétence, pas un dépôt d'analyse ; ce README est une adaptation du Type 2 qui documente le contenu du dossier.
- Aucun modèle n'a été exécuté : "Résultats réels" contient les vérifications effectuées.
- Langues : English (`readme.md`, défaut), Chinese (`docs/readme.zh.md`), Indonesian (`docs/readme.id.md`), Melayu (`docs/readme.ms.md`, facultatif), Japanese (`docs/readme.ja.md`), French (`docs/readme.fr.md`), Arabic (`docs/readme.ar.md`), Russian (`docs/readme.ru.md`), English Australia (`docs/readme.au.md`, facultatif).
