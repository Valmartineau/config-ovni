# 18 — Le harnais : entretenir ce qui entoure le modèle

## L'idée

Un modèle seul lit du texte et en écrit. Ce qui le fait **travailler**, c'est ce qu'on
met autour : ses consignes, ses outils, ses garde-fous, sa mémoire. Cet ensemble
s'appelle le **harnais** (*harness* en anglais).

Claude Code est un harnais. Votre configuration en est **la partie que vous réglez**.

Ce n'est pas une brique de plus. C'est **le nom de l'ensemble** des briques du kit.
Et un harnais s'entretient : ce que vous y laissez est relu par Claude, ou lui est
proposé, à chaque session. Utile ou pas.

## Les pièces de votre harnais

| Pièce | Ce qu'elle règle | Tuto |
|---|---|---|
| `CLAUDE.md` | les consignes lues au démarrage | `01_claude-md` |
| Règles par chemin | les consignes lues seulement au besoin | `16_regles-par-chemin` |
| Mémoire automatique | ce que Claude note lui-même | `14_memoire-automatique` |
| Skills | les savoir-faire chargés à la demande | `02_skills` |
| Hooks | ce qui doit arriver à coup sûr | `03_hooks` |
| MCP | les outils branchés | `04_mcp` |
| Sous-agents | le travail confié à part | `13_sous-agents` |
| Permissions | ce qui est permis, ce qui est interdit | `00_demarrer` |

## Quatre gestes d'entretien

### 1. Écrire chaque correction qui doit durer

Claude ne garde rien d'une session à l'autre : il relit ses fichiers au démarrage, rien
de plus. Une correction dite dans la conversation (« non, pas comme ça ») est **perdue**
à la session suivante.

Vous ne voulez pas la refaire demain ? Écrivez-la :

- « Ajoute ça au CLAUDE.md » → une consigne, lue à chaque session ;
- « Retiens que… » → une note dans la mémoire automatique (`14_memoire-automatique`).

Relisez la ligne que Claude écrit. Une règle utile dit **quoi faire** et **dans quel cas**.
« Sois rigoureux » ne règle rien.

Où la ranger : le tableau « Quand découper » de `16_regles-par-chemin`. Ce qui doit arriver
**à coup sûr** ne s'écrit pas dans une consigne : c'est un hook (`03_hooks`).

### 2. Trier ses règles

Une règle qui n'améliore rien **prend de la place** et noie les autres.

Pour chaque ligne de votre `CLAUDE.md`, une seule question :
**« si je l'enlève, Claude se trompe-t-il ? »** Si la réponse est non, supprimez-la.

Vous hésitez ? Faites le test : retirez la ligne, ouvrez une **nouvelle session**, refaites
une demande habituelle. Rien n'a changé : la règle ne servait pas.

Supprimez aussi ce qui est **périmé**, et ce qui **contredit** une autre ligne : entre deux
consignes contraires, Claude en choisit une, et vous ne savez pas laquelle.

Claude Code fait une première passe pour vous : `/doctor prompt-audit` relit vos fichiers
de consignes (chemins et commandes qui n'existent plus, fichiers qui se contredisent) et
**propose** des corrections. Rien n'est modifié sans votre accord.

Même tri pour la mémoire automatique, une fois par mois (`14_memoire-automatique`).

### 3. Refaire son CLAUDE.md de temps en temps

Un `CLAUDE.md` grossit par ajouts. Il finit par se répéter, parfois par se contredire.
Et plus il y a de consignes, moins elles sont suivies.

Deux signaux : il dépasse **200 lignes**, ou Claude ignore une consigne qui y est écrite.
Ce jour-là, ne le corrigez pas : **réécrivez-le**.

1. Gardez une copie datée de l'ancien.
2. Repartez du gabarit `modeles/CLAUDE.md.utilisateur` : ce que Claude ne peut pas
   deviner, rien d'autre.
3. Reprenez de l'ancien les seules lignes qui passent la question du geste 2.
4. Ce qui ne concerne qu'un dossier part dans une règle par chemin. Une procédure
   devient un skill.

### 4. Débrancher les outils qui ne servent pas

Un serveur MCP branché ajoute ses noms d'outils et ses consignes au contexte de chaque
session, **même quand vous ne vous en servez pas**. Ce sont autant d'outils parmi lesquels
Claude doit choisir. C'est aussi une porte de plus vers l'extérieur.

- `/mcp` ou `claude mcp list` : ce qui est branché.
- Dans `/mcp`, vous pouvez **désactiver** un serveur sans le supprimer : sa configuration
  reste, vous le réactivez au même endroit.
- `claude mcp remove <nom>` : le retirer pour de bon (`04_mcp`).
- Même règle pour les skills et les plugins : `08_plugins`, « Le piège du tout installer ».

## Le rythme

| Quand | Geste |
|---|---|
| Au fil des sessions | 1 : écrire la correction |
| Une fois par mois, avec la relecture de la mémoire | 2 et 4 : trier, débrancher |
| Quand le fichier déborde ou n'est plus suivi | 3 : réécrire |

## Voir ce que pèse votre harnais

- `/context` : ce qui occupe le contexte de la session, par catégorie.
- `/memory` : voir et ouvrir les fichiers de mémoire chargés.
- `python3 outils/verifier.py` : il affiche le nombre de lignes de votre `~/.claude/CLAUDE.md`.

## Le piège : changer tout son harnais d'un coup

Des dépôts proposent un harnais « clé en main » qui remplace tout votre `~/.claude/`.
Vous y perdez vos réglages, et vous faites tourner des règles et des hooks que vous
n'avez pas lus. Prenez **une idée à la fois** (`08_plugins`).

## Ce qui sort

Ces gestes ne branchent rien et n'envoient rien de plus. Retirer un serveur MCP
**réduit** ce qui peut sortir de la machine (`04_mcp`).

## Le kit fournit

- `modeles/CLAUDE.md.utilisateur` et `modeles/CLAUDE.md.projet` : deux gabarits courts,
  pour repartir d'une page propre ;
- `modeles/rules/exemple-tests.md` : un exemple de règle par chemin ;
- `outils/verifier.py` : il compte les lignes de votre `CLAUDE.md`.

## Exercice

1. Lancez `python3 outils/verifier.py` : combien de lignes fait votre `~/.claude/CLAUDE.md` ?
2. Ouvrez-le avec `/memory`. Passez chaque ligne à la question du geste 2. Supprimez ce
   qui ne passe pas.
3. `/mcp` : un serveur dont vous ne vous êtes pas servi ce mois-ci ? Désactivez-le.
4. Ouvrez une nouvelle session et travaillez comme d'habitude. Claude se trompe là où il
   ne se trompait pas ? Remettez la ligne : elle servait.
5. À votre prochaine correction : « ajoute ça au CLAUDE.md ». Relisez la ligne écrite.
