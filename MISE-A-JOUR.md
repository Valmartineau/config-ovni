# Mettre à jour la Config OVNI

## Le geste, pour vous

Ouvrez Claude Code et écrivez :

> mets à jour le kit https://github.com/Valmartineau/config-ovni

Claude récupère la nouvelle version, vous dit ce qui a changé, puis propose chaque
ajout **un par un**. Il sauvegarde avant de remplacer un fichier. Il ne touche ni à votre
`CLAUDE.md`, ni à votre mémoire, ni à votre vault sans que vous le demandiez.

Vous aviez cloné le kit avec git ? Ouvrez `claude` dans ce dossier et dites
« mets à jour le kit » : il fera `git pull` avec votre accord.

## Journal des versions

### 2026-12-01 : le harnais

- **`tuto/18_harnais.md`** : le **harnais**, c'est tout ce qui entoure le modèle (consignes,
  outils, garde-fous, mémoire). Le tuto relie les briques du kit et donne **quatre gestes
  d'entretien** : écrire chaque correction qui doit durer, trier ses règles, refaire son
  `CLAUDE.md` quand il déborde, débrancher les outils qui ne servent pas.
- **`tuto/04_mcp.md`** : section « Peu de serveurs » (désactiver un serveur sans le supprimer).
- **`tuto/01_claude-md.md`** : le raccourci `#` a disparu de Claude Code ; on écrit
  « ajoute ça au CLAUDE.md ».
- **Glossaire** : entrée « Harnais ».
- **`manuel/`** : la brique MCP dit de garder peu de serveurs ; manuel régénéré depuis la page.

Rien à installer. Aucun de vos réglages n'est modifié.

### 2026-11-24 : la boussole corrigée, le manuel à jour

- **`skills/boussole/questions.md`** : en prisme Design, les questions de conception des
  lignes Expériences et Pratiques sont remises dans l'ordre du prisme Business.
- **`manuel/`** : la bibliothèque liste `/boussole` ; douze skills dans le kit.

Pour l'avoir : recopier `skills/boussole/questions.md`. Aucun de vos réglages n'est modifié.

### 2026-11-23 : la boussole de conduite de projet

- **`skills/boussole/`** : nouveau skill. `/boussole` passe un projet à la **boussole
  systémique de conduite de projet** : ce qui est **conçu** dedans, ce qui est **reçu**
  dehors, et les angles morts entre les deux. Deux prismes (Business, Design), trois
  couches (éthique, culture, logique).
- Deux formats : **allégée** par défaut (7 lignes, 8 questions, une vigilance) et
  **complète** (`/boussole complète` : 14 dimensions, trois vigilances, épreuve du soin).
- Elle pose des questions et montre des écarts. Elle ne décide pas à votre place.
- Version Codex : `codex/skills/boussole/` (appel par `$boussole`).

À installer : copier `skills/boussole/` dans `~/.claude/skills/`. Aucun de vos réglages
n'est modifié. Ce que vous décrivez de votre projet part chez Anthropic, comme toute
conversation avec Claude : rien d'autre ne sort.

### 2026-11-19 : savoir prompter

- **`tuto/00b_savoir-prompter.md`** : la **première brique d'apprentissage**. Le prompt
  comme nouvelle façon d'utiliser le langage : les cinq blocs (rôle, contexte, tâche,
  contraintes, format), ce qui compte dans le contexte, la question, le prompt retourné,
  et où ranger un prompt qui marche. Tiré de la conférence « Penser avec les machines ».
- **Glossaire** : entrées « Prompt », « Prompt engineering », « Prompt retourné ».

Rien à installer. Aucun de vos réglages n'est modifié.

### 2026-11-18 : les boucles

- **`tuto/17_boucles.md`** : faire travailler Claude **sans le relancer**. Trois niveaux :
  `/loop` (il revérifie tout seul), `/porte` (il construit seul, vous jugez),
  `claude -p` planifié (il tourne sans session). Et les quatre questions à se poser avant.
- **Glossaire** : entrée « Boucle ».

Rien à installer. Aucun de vos réglages n'est modifié.

### 2026-11-13 : le mode auto

- **`tuto/00_demarrer.md`** : les modes de permission, et le **mode auto**, devenu le mode
  de départ de Claude Code. Ce qu'il bloque, ce qu'il laisse passer (dont le `git push`),
  et la règle à ajouter pour garder la question avant un push.
- **Exercice 1** (`tuto/12_parcours-premiere-heure.md`) : il se fait en mode manuel.
- **Glossaire** : entrée « Mode auto ».

Rien à installer. Aucun de vos réglages n'est modifié.

### 2026-11-12 : le manuel complet dans le dépôt

- **`manuel/`** : tout le contenu de la page Config OVNI, en fiches texte. Notions, méthode,
  six tutos, exercices, bibliothèque, **catalogue selon votre métier (83 skills, avec ce qu'il
  faut savoir sur chacun)**, pannes, et le parcours guidé de NOVI. Votre Claude Code peut
  désormais répondre comme la page.
- **`etape-2-ia-locale/`** : votre IA locale (Ollama + Hermes), la grille des modèles selon
  la mémoire de votre machine, et le script qui la mesure.
- **`etape-3-construire/`** : construire votre interface. Les mods `ma-jauge` (contexte et
  quotas) et `ma-dictee` (dicter, écouter, poser une question à votre agent local).
- **`exercices/boucle-voix/`** : parler à son ordinateur, avec un coach (`/commencer`).
- **`codex/`** : la même configuration pour Codex (OpenAI).
- Le pilote `CLAUDE.md` sait maintenant **mettre à jour** une installation existante.

Rien n'est installé d'office : les étapes 2 et 3 restent facultatives.

### 2026-10-30 : licence CC BY-NC 4.0, onze skills

Version transmise avant le 12 novembre.
