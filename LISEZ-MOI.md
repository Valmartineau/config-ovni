# Kit Claude Code — pour démarrer

Ce kit transmet une configuration de **Claude Code** mise au point sur plusieurs mois
de pratique : méthode de travail, skills, hooks, status line, second cerveau Obsidian,
accès à Google, rôle de communication. Tout est **générique** : aucun projet, aucun
compte, aucune donnée d'origine. Vous remplissez les trous avec les vôtres.

## En 3 gestes

1. Dézippez le kit. Ouvrez un terminal **dans le dossier du kit**.
2. Lancez `claude`. Claude Code lit le fichier `CLAUDE.md` du kit et vous guide,
   étape par étape. Il vous demande votre accord avant chaque geste.
3. Suivez, posez vos questions, lisez le `tuto/` correspondant à chaque étape.

Pas encore Claude Code sur votre machine ? Lisez d'abord `tuto/00_demarrer.md`.

## Ce qu'il y a dedans

| Dossier | Contenu |
|---|---|
| `CLAUDE.md` | Le guide d'installation **que Claude Code exécute** avec vous |
| `tuto/` | Le cours, pas à pas, un fichier par notion (skills, hooks, MCP, Obsidian, Google, sessions, sous-agents, mémoire, `claude -p`, règles…) |
| `outils/verifier.py` | **L'auto-diagnostic** : ✅ / ❌ et la commande qui répare. À relancer à tout moment |
| `agents/` | Un sous-agent relecteur, lecture seule, prêt à copier dans `~/.claude/agents/` |
| `skills/` | 12 skills prêts à copier dans `~/.claude/skills/` |
| `hooks/` | 3 hooks Python + le bloc JSON à fusionner dans `settings.json` |
| `statusline/` | Une status line lisible (contexte, quota, session, notes) |
| `modeles/` | Gabarits : CLAUDE.md utilisateur et projet, settings, MCP, charte Micom |
| `vault/` | Squelette d'un vault Obsidian qui parle avec Claude Code |
| `manuel/` | **Tout le contenu de la page Config OVNI** : notions, méthode, tutos, exercices, catalogue par métier (83 skills), pannes, parcours de NOVI |
| `etape-2-ia-locale/` | Étape 2 : un modèle local (Ollama) et un agent (Hermes), avec le script qui choisit le modèle |
| `etape-3-construire/` | Étape 3 : construire son interface, les deux mods `ma-jauge` et `ma-dictee` |
| `exercices/` | L'exercice « parler à son ordinateur », avec son coach (`/commencer`) |
| `codex/` | La même config pour Codex (OpenAI) |
| `MISE-A-JOUR.md` | Ce qui change d'une version à l'autre, et comment mettre à jour |

Le skill `dys` (profil de lecture dyslexie) vit dans son propre dépôt : https://github.com/Valmartineau/skill-dys

## Déjà installé ? Mettre à jour

Ouvrez `claude` dans le dossier du kit (ou n'importe où) et écrivez :
**« mets à jour le kit https://github.com/Valmartineau/config-ovni »**.
Claude récupère la nouvelle version, montre ce qui a changé et propose chaque ajout un par un.

## Ordre de lecture conseillé

`00_demarrer` → `00b_savoir-prompter` (la première brique : comment on constitue un prompt) →
`01_claude-md` → `02_skills` → `03_hooks` → `04_mcp` →
`05_obsidian` → `06_google` → `07_micom` → `08_plugins` → `09_methode` →
`10_sessions` (plusieurs Claude en parallèle, le menu agent view, le plein écran) →
`11_pannes` (à garder sous la main) → `12_parcours-premiere-heure` (à faire, pas à lire) →
`13_sous-agents` → `14_memoire-automatique` → `15_claude-p` → `16_regles-par-chemin` →
`17_boucles` (faire travailler Claude sans le relancer : `/loop`, `/porte`, `claude -p` planifié) →
`18_harnais` (entretenir sa configuration : écrire, trier, refaire, débrancher) → `glossaire`.

**En cas de doute à n'importe quel moment :** `python3 outils/verifier.py`.

## Trois principes qui tiennent tout

- **Comprendre avant d'automatiser.** Chaque hook, chaque skill, vous l'avez lu
  et testé à la main avant de le laisser tourner seul.
- **Rien ne sort sans votre accord.** Mail, événement, push, publication :
  c'est votre geste, jamais celui de la machine.
- **État visible = état réel.** Ce qui n'est pas vérifié de bout en bout est
  marqué « en cours », pas « fait ».

## Pour aller plus loin : l'IA souveraine

Ce kit est né d'une pratique : garder la main sur ses données et ses outils.
Le blog d'OVNI Conseil développe cette approche, cas concrets à l'appui :

- Les articles : https://www.ovniconseil.fr/blog
- L'espace pédagogique, guidé par un agent : https://www.ovniconseil.fr/blog/explorer

Parcourez-le après le tuto `09_methode.md` : les deux se répondent.

Licence : CC BY-NC 4.0 — vous pouvez copier, modifier et partager le kit en citant
OVNI Conseil, mais pas en faire un usage commercial. Le skill `lisible` reste sous
licence MIT. Détails : `LICENSE` et `NOTICE`.
