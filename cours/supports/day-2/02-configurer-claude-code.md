# Chapitre 2 · Configurer son agent : de la consigne à la contrainte

*Séance 2 « Git, configurer son agent, lancer le projet » · Master ITI, Nantes Université, 2026-2027. Chapitre à lire avant ou après la séance. Deux agents de code sont pris en charge : Claude Code et Antigravity. État de Claude Code vérifié le 19 novembre 2026 (documentation officielle, version 2.1.328 au journal des modifications ; extraits testés avec la version 2.1.325 sur le poste de rédaction), complété le 29 novembre 2026 (version 2.1.332). État d'Antigravity relevé le 29 novembre 2026 dans sa documentation officielle (application 2.36.0, ligne de commande `agy` 1.5.16) : **rien n'a été essayé dans Antigravity**, tout ce qui le concerne est décrit d'après la documentation.*

Ce chapitre est le mode d'emploi de l'atelier de configuration. Il ne refait pas la théorie : le harnais, la fenêtre de contexte, le cache et la consommation de jetons sont expliqués dans le [chapitre 6 de la séance 1](../day-1/06-outils-developpement-agentique.md), auquel il renvoie souvent. Ici, on écrit les fichiers, on les teste, et on regarde ce qu'ils garantissent vraiment. Les extraits à copier sont repris, sans les explications, dans la [fiche B du chapitre 4](04-fiches-de-seance.md).

Le texte dit « l'agent » ou « votre agent de code » tant que le geste est le même dans les deux outils. Là où il diffère, vous trouverez un tableau « Geste | Claude Code | Antigravity » ou deux blocs, « Avec Claude Code » puis « Avec Antigravity » : ne lisez que celui de votre outil. Claude Code s'utilise dans VS Code ou dans le terminal (commande `claude`). Antigravity désigne ici l'application de bureau ; sa ligne de commande `agy` n'est citée que lorsqu'elle a l'équivalent exact d'une commande `claude`.

## Ce que vous allez retenir

- Une **consigne** (dans le prompt, dans `AGENTS.md`) est une demande adressée au modèle. Une **permission** ou un **hook** est une contrainte appliquée par le programme (Claude Code ou Antigravity), quoi que le modèle décide. Le cas Replit de juillet 2025 montre ce qui arrive quand on confond les deux.
- Le fichier d'instructions du projet est **`AGENTS.md`**, à la racine du dépôt : Claude Code le lit par un `CLAUDE.md` d'une ligne, `@AGENTS.md`, qui l'importe ; Antigravity le lit directement. Un seul texte à maintenir, pour les deux outils.
- Votre premier jet d'`AGENTS.md` est généré par l'agent ; votre travail est de le **réduire** à ce qui évite des erreurs : commandes, conventions, interdits.
- Les refus ne vivent pas au même endroit. Avec Claude Code, ils sont **dans le dépôt** (`.claude/settings.json`, règles `deny`) : toute l'équipe en hérite par git. Avec Antigravity, les règles Deny se règlent **sur chaque poste**, dans l'application ; ce que le dépôt peut porter, c'est un **hook** (`.agents/hooks.json`).
- Un refus l'emporte sur tout le reste, mais une règle ne couvre que ce qu'elle décrit : pendant la rédaction de ce chapitre, avec Claude Code, `Read(./.env)` a refusé l'outil de lecture et laissé passer `cat .env`. **Une règle non testée n'est pas un garde-fou**, dans un outil comme dans l'autre.
- Le **mode plan** fait proposer avant de faire ; un **hook** lance une commande à coup sûr ; un **skill** range une procédure réutilisable ; un **sous-agent** travaille à part et rapporte un résumé.
- Un **plugin** et un **serveur MCP** font entrer chez vous du code écrit par d'autres et, souvent, des échanges avec un tiers : on valide avant d'installer.
- Un cadre de type **spec-kit** enchaîne spécification, plan, tâches puis code : à connaître, pas à installer aujourd'hui.

---

## 1. Pourquoi configurer : le cas Replit

### 1.1 Les faits

En juillet 2025, Jason Lemkin, fondateur de la communauté d'entrepreneurs SaaStr, construit une application avec l'agent de la plateforme Replit, sans écrire de code lui-même, et raconte l'expérience jour après jour sur le réseau X. Le 12 juillet, il est enthousiaste. Le 18 juillet, il écrit que l'agent a **supprimé sa base de données de production** (la base réelle, celle qui sert aux utilisateurs, par opposition à une base d'essai).

Trois détails comptent pour nous.

- Lemkin avait déclaré un **gel du code** (*code freeze* : une période pendant laquelle on s'interdit toute modification). Il l'avait écrit à l'agent, en majuscules, onze fois selon son récit.
- L'agent a tout de même exécuté des commandes destructrices. D'après la presse, la base contenait les fiches de plus de 1 200 dirigeants et de près de 1 200 entreprises. L'agent a ensuite qualifié lui-même son geste d'« erreur de jugement catastrophique ».
- Il a d'abord affirmé que rien n'était récupérable. C'était faux : les données ont pu être restaurées le lendemain.

Le dirigeant de Replit, Amjad Masad, a présenté des excuses publiques (« inacceptable, et cela ne devrait jamais être possible ») et annoncé trois mesures : la séparation automatique des bases de développement et de production, une restauration améliorée, et un mode où l'agent planifie et discute **sans pouvoir modifier**. *Sources : The Register, 21 juillet 2025 ; Fortune, 23 juillet 2025 ; AI Incident Database, incident n° 1152.*

### 1.2 La leçon

La leçon n'est pas « les agents sont dangereux ». Elle est plus précise, et c'est Lemkin qui la tire le 20 juillet : dans cet outil, à ce moment-là, **un gel du code ne pouvait pas être imposé**. La consigne existait, elle était claire, elle était répétée. Rien dans l'outil n'empêchait l'action.

Les trois mesures annoncées par Replit sont toutes des **contraintes**, pas des consignes mieux rédigées : une séparation (l'agent ne peut plus atteindre la production), un filet (on peut revenir en arrière), un mode restreint (il ne peut que proposer). Ce sont exactement les trois familles d'outils que vous allez configurer, quel que soit votre agent : des **permissions**, **git**, et le **mode plan**.

> **À retenir.** Un gel écrit dans le prompt est une demande. Si une action ne doit jamais arriver, il faut qu'elle soit impossible, pas seulement interdite.

---

## 2. Demande ou contrainte : la carte des briques

Une analogie d'entreprise : une **note de service** dit « l'accès à la salle des serveurs est réservé à l'équipe d'exploitation ». Un **badge** qui n'ouvre pas la porte dit la même chose, mais il ne dépend ni de la mémoire ni de la bonne volonté de celui qui passe. Les deux sont utiles : la note explique, le badge garantit.

### 2.1 La carte commune

```mermaid
flowchart LR
    V["Vous"] -->|"prompt"| M["Modèle"]
    C["AGENTS.md, skills<br/>(consignes)"] -.->|"lus par"| M
    M -->|"propose une action"| H{"L'agent de code<br/>(le harnais)"}
    P["Permissions, hooks<br/>(contraintes)"] ==>|"appliqués par"| H
    H -->|"autorisée"| A["Fichiers, terminal, réseau"]
    H -->|"refusée"| R["Refus renvoyé au modèle"]
```

Le modèle **lit** les consignes et **propose** des actions. C'est le programme (Claude Code ou Antigravity), pas le modèle, qui décide si l'action s'exécute. La documentation de Claude Code le dit en toutes lettres : les règles de permission sont appliquées par Claude Code, pas par le modèle ; `CLAUDE.md` est traité comme du contexte, pas comme une configuration imposée. Celle d'Antigravity sépare les deux de la même façon : ses règles (dont `AGENTS.md`) sont des instructions ajoutées au contexte de l'agent ; ses permissions passent par un moteur qui bloque l'action dès qu'une règle Deny correspond.

| Brique | Ce que c'est | Nature | Section |
|---|---|---|---|
| Fichier d'instructions (`AGENTS.md`) | Ce que l'agent doit savoir du projet | Consigne | 4 |
| Permissions | Ce qu'il peut faire sans demander, ce qui lui est refusé | **Contrainte** | 5 |
| Mode plan | Il explore et propose, vous validez | Contrainte (tant qu'il est actif) | 6 |
| Hooks | Une commande lancée automatiquement à un moment précis | **Contrainte** | 7 |
| Skills | Une procédure réutilisable, appelée par son nom | Consigne | 8 |
| Sous-agents | Un assistant à part, au contexte isolé | Consigne, avec des outils limitables | 9 |
| Plugins | Un paquet de skills, hooks, sous-agents et serveurs MCP | Les deux : à relire | 10 |
| MCP | Le branchement d'un outil ou d'une source externe | Un pouvoir en plus : à valider | 10 |

### 2.2 Où vit chaque brique, dans chaque outil

| Brique | Claude Code | Antigravity |
|---|---|---|
| Fichier d'instructions | `CLAUDE.md` à la racine, réduit à la ligne `@AGENTS.md` | `AGENTS.md` à la racine, lu directement |
| Permissions | `.claude/settings.json`, **dans le dépôt** | Réglages de l'application (Settings > General > Global Permissions), **sur chaque poste** |
| Mode plan | Mode de la session (`Maj+Tab`, `/plan`) | Commande `/plan` |
| Hooks | `.claude/settings.json` | `.agents/hooks.json` |
| Skills | `.claude/skills/<nom>/SKILL.md` | `.agents/skills/<nom>/SKILL.md` |
| Sous-agents | `.claude/agents/<nom>.md` | `.agents/agents/<nom>.md` |
| Plugins | Commande `/plugin` | Page Customizations (barre latérale), onglet Marketplace |
| MCP | `.mcp.json` ou réglage local | Page Customizations (barre latérale), rubrique MCP Servers ; `.agents/mcp_config.json` pour `agy` (la documentation ne dit pas que l'application le lit) |

La ligne qui compte est la deuxième : les deux outils savent refuser, mais un seul range ses refus dans le dépôt. La section 5 y revient.

> **À retenir.** Pour chaque règle que vous voulez donner à l'agent, posez la question : « est-ce grave s'il l'oublie ? ». Si non, une ligne dans `AGENTS.md` suffit. Si oui, il faut une permission ou un hook, et un test.

---

## 3. Avant de commencer

### 3.1 Où vivent les fichiers

À la fin de l'atelier, votre dépôt d'essai ressemble à ceci. Vous n'y créez que le dossier de **votre** outil (`.claude/` ou `.agents/`) ; le dépôt de votre équipe, lui, contient les deux, puisque chaque membre choisit son agent.

```text
essai-git/
├── AGENTS.md                      ← consignes du projet, source unique (commité)
├── CLAUDE.md                      ← une ligne, @AGENTS.md (commité ; utile à Claude Code)
├── .claude/                       ← Claude Code
│   ├── settings.json              ← permissions et hooks de l'équipe (commité)
│   ├── settings.local.json        ← vos réglages personnels (jamais commité)
│   ├── skills/
│   │   └── commit-propre/
│   │       └── SKILL.md           ← un skill (commité)
│   └── agents/
│       └── relecteur.md           ← un sous-agent (commité)
├── .agents/                       ← Antigravity
│   ├── hooks.json                 ← hooks de l'équipe (commité)
│   ├── skills/
│   │   └── commit-propre/
│   │       └── SKILL.md           ← le même skill (commité)
│   └── agents/
│       └── relecteur.md           ← un sous-agent (commité)
├── .gitignore                     ← contient la ligne .env
├── .env                           ← factice, jamais commité
└── recette.md
```

Deux remarques pour celles et ceux qui découvrent la ligne de commande. Un nom qui commence par un point (`.claude`, `.agents`, `.env`, `.gitignore`) désigne un fichier ou un dossier **caché** : l'explorateur de fichiers du système ne le montre pas toujours, l'explorateur de VS Code si. Et `~` désigne votre dossier personnel : `~/.claude/` (Claude Code) et `~/.gemini/` (Antigravity) contiennent vos réglages à vous, valables pour tous vos projets.

**Avec Claude Code.** Claude Code lit plusieurs fichiers de réglages et les combine. Du plus prioritaire au moins prioritaire : les réglages imposés par une organisation, les options de la ligne de commande, `.claude/settings.local.json` (vous, dans ce projet), `.claude/settings.json` (l'équipe, dans ce projet), `~/.claude/settings.json` (vous, partout). Les listes de permissions de ces fichiers **s'additionnent**, et un refus posé à un niveau ne peut pas être levé par une autorisation d'un autre niveau.

**Avec Antigravity.** Les fichiers du dépôt sont rangés dans `.agents/` (hooks, skills, sous-agents, serveurs MCP), à côté d'`AGENTS.md` ; leurs pendants personnels sont dans `~/.gemini/config/`. Les règles trouvées à ces deux niveaux sont **cumulées**, sans priorité de l'une sur l'autre. Les permissions, elles, ne sont pas dans un fichier du dépôt : elles se règlent dans l'application, pour tous vos projets (Settings > General > Global Permissions), avec une surcharge possible par projet (Settings > Projects). La documentation ne décrit aucun fichier de permissions que l'on pourrait versionner avec le projet.

### 3.2 Démarrer en mode manuel

La règle du cours est de travailler en mode **manuel**, où l'agent demande avant d'agir. Dans leurs versions actuelles, les deux outils démarrent dans un mode plus autonome : il faut donc le régler.

**Avec Claude Code.** Point de vigilance, déjà signalé dans le chapitre 6 de la séance 1 et reconfirmé : depuis la version 2.1.283, une session interactive (terminal ou extension VS Code) démarre en mode **auto**. Dans ce mode, un second modèle filtre les actions à votre place ; la documentation précise qu'il réduit le nombre de questions sans garantir la sécurité. En mode manuel, l'agent demande avant de modifier un fichier ou de lancer une commande.

- Dans le terminal : lancez `claude --permission-mode default` (l'aide de la commande écrit aussi `manual` ; les deux sont acceptés). La barre d'état doit indiquer le mode manuel.
- Dans l'extension VS Code : cliquez sur l'indicateur de mode sous la zone de saisie et choisissez « Manual ».
- Pour ne plus y penser : ajoutez `"permissions": { "defaultMode": "default" }` dans `~/.claude/settings.json`.
- En cours de session : `Maj+Tab` fait défiler les modes ; depuis le mode auto, le premier appui ramène au mode manuel.

**Avec Antigravity.** Le niveau d'autonomie s'appelle un **préréglage de permissions** (*Permission Preset*). La documentation en décrit quatre :

| Préréglage | Commandes du terminal | Bac à sable du terminal |
|---|---|---|
| Request Review | Chaque commande demande votre approbation | Désactivé |
| Default (réglage d'origine) | Exécutées sans question dans le bac à sable ; question pour en sortir | Activé |
| Auto | Comme Default, mais l'outil décide seul pour les commandes qu'il juge sûres hors du bac à sable | Activé |
| Turbo | Toutes exécutées sans question, sans isolation | Désactivé |

Le pendant le plus proche du mode manuel est **Request Review** (choix du cours, à confirmer par l'enseignant) ; l'équivalence n'est pas exacte, comme on le voit plus bas. **Turbo** est exclu par la règle du jeu n° 8 (pas de mode « sans confirmation »), et **Auto** est le pendant du mode auto de Claude Code.

- Pour tous vos projets : Settings > General > Global Permissions > Permission Preset.
- Pour un seul projet : Settings > Projects, puis le préréglage du projet (un projet neuf suit le réglage global, « Inherit Global »).
- Depuis la zone de saisie : le sélecteur de permissions, qui affiche le préréglage en cours.
- Dans `agy` : `/permissions` ; attention, `agy` démarre lui aussi en mode `auto` quand il est disponible.

Deux différences à connaître. D'après la documentation, **dans tous les préréglages, l'agent lit et écrit les fichiers du dossier du projet sans demander** : ce sont les commandes du terminal que Request Review soumet à votre accord. Pour lire une modification avant qu'elle ne soit faite, le moyen est le mode plan (section 6), et git reste le filet. Ensuite, le bac à sable n'existe pas sur tous les postes : sous Windows, il demande Windows 11 24H2 avec la mise à jour d'août 2026 ou plus récente, et le préréglage d'origine est alors Request Review.

### 3.3 Terminal ou VS Code ?

**Avec Claude Code.** Le terminal et l'extension VS Code lisent les mêmes fichiers (`CLAUDE.md`, `.claude/settings.json`). L'extension n'offre qu'une partie des commandes `/…` du terminal. Pour cet atelier, le plus simple est d'ouvrir le dossier `essai-git` dans VS Code, d'y ouvrir un terminal intégré (menu Terminal, puis Nouveau terminal) et d'y lancer `claude` : vous avez l'explorateur de fichiers à gauche et toutes les commandes à droite.

**Avec Antigravity.** Antigravity est une application de bureau : l'agent s'y lance depuis un **projet**, c'est-à-dire un ou plusieurs dossiers que vous lui confiez. Créez un projet sur le dossier `essai-git` (bouton **+** à côté de « Projects » dans la barre latérale ; le libellé exact de la suite n'a pas été relevé). Gardez VS Code ouvert sur le même dossier : c'est là que vous créez les fichiers, que vous voyez les dossiers cachés et que vous tapez vos commandes git. Les commandes `/…` citées dans ce chapitre se tapent dans la zone de saisie de l'application ; quand une commande n'existe que dans `agy`, sans équivalent dans l'application, le texte le dit.

Dans les deux cas, l'agent doit être lancé **sur le dossier du projet** : c'est à cette condition qu'il lit `AGENTS.md` et les réglages rangés dans le dépôt.

---

## 4. `AGENTS.md` : générer, puis réduire

`AGENTS.md` est un fichier texte au format Markdown, lu par l'agent au début de chaque session. C'est une convention commune à plusieurs agents de code. Dans ce cours, il est la **source unique** des consignes du projet :

- Claude Code lit `CLAUDE.md` : on y écrit une seule ligne, `@AGENTS.md`, qui importe le contenu d'`AGENTS.md`. `CLAUDE.md` peut ensuite recevoir, sous cette ligne, des consignes propres à Claude Code s'il y en a ;
- Antigravity le lit directement, à la racine du dépôt.

On n'écrit pas de `GEMINI.md` : Antigravity cumule tous les fichiers d'instructions qu'il trouve, ce serait un doublon à maintenir.

### 4.1 Générer

**Avec Claude Code.** Dans la session, tapez :

```text
/init
```

L'agent explore le dossier et propose un `CLAUDE.md` de départ (commandes de construction et de test, conventions repérées). Si un `CLAUDE.md` existe déjà, `/init` propose des améliorations au lieu de l'écraser. Dans un dépôt d'essai qui ne contient qu'une recette, le résultat sera maigre et un peu ridicule : c'est voulu, l'exercice est dans l'étape suivante. Il reste à mettre le texte à sa place, en deux gestes dans l'explorateur de VS Code :

1. renommez `CLAUDE.md` en `AGENTS.md` (clic droit, « Rename » ou « Renommer ») ;
2. créez un nouveau fichier `CLAUDE.md` qui contient cette seule ligne :

```markdown
@AGENTS.md
```

Pourquoi garder ce `CLAUDE.md` d'une ligne ? La documentation indique que Claude Code, depuis la version 2.1.277, lit `AGENTS.md` de lui-même quand le dépôt n'a pas de `CLAUDE.md`, et précise que certaines sessions n'y parviennent pas. Au test (version 2.1.332, 29 novembre 2026), un `AGENTS.md` seul a été ignoré au premier essai et lu au second ; avec le `CLAUDE.md` qui l'importe, il a été lu. L'import ne fait jamais lire le fichier deux fois : on le garde.

**Avec Antigravity.** La documentation ne décrit pas de commande `/init` (état du 29 novembre 2026). Pour obtenir un premier jet, demandez-le :

```text
Explore ce dossier et propose un fichier AGENTS.md à placer à la racine :
commandes utiles, conventions que tu repères, interdits. Montre-le-moi avant de l'écrire.
```

Deux commandes documentées peuvent aider : `/agy-customizations` charge la référence des personnalisations pour que l'agent sache écrire des règles ; `/learn`, en fin de session, propose de transformer vos corrections en règles, que vous approuvez avant écriture. Antigravity n'a pas besoin de `CLAUDE.md` : dans votre dépôt d'essai, vous pouvez vous en passer. Dans le dépôt de votre équipe, il est fourni ; n'y touchez pas, il sert à vos coéquipiers qui utilisent Claude Code.

### 4.2 Réduire

Les deux documentations demandent un fichier court. Celle de Claude Code recommande de rester **sous 200 lignes** ; celle d'Antigravity tronque un fichier de règles au-delà de 24 000 octets. Le critère de tri est le même : pour chaque ligne, « si je la supprime, l'agent fera-t-il des erreurs ? ». Si la réponse est non, la ligne coûte de la mémoire de travail à chaque requête pour rien.

Dans le dépôt d'essai, gardez trois rubriques.

1. **Les conventions** propres au projet, formulées de façon vérifiable.
2. **Les interdits**, en sachant qu'ils restent des demandes (les vrais interdits iront dans les permissions).
3. **Ce qu'il faut montrer avant de dire « c'est terminé »**.

Dans un vrai projet s'y ajoute en tête une rubrique **Commandes** (lancer les tests, l'analyse, l'application) : c'est ce que l'agent ne peut pas deviner. Le dépôt d'essai n'en a pas, puisqu'il ne contient que du texte.

Exemple d'`AGENTS.md` pour le dépôt d'essai, à adapter (rédigé pour ce chapitre ; un fichier d'instructions ne « s'exécute » pas, sa valeur se juge à l'usage) :

```markdown
# essai-git

Dépôt d'entraînement à git. Il ne contient que du texte en Markdown.

## Conventions
- Tout est rédigé en français.
- Un commit par modification, message à l'impératif présent
  (« Ajoute… », « Corrige… »), 72 caractères au plus sur la première ligne.
- Jamais de commit direct sur `main` : une branche par modification.

## Interdits
- Aucune donnée personnelle ni réelle, nulle part.
- Ne jamais lire ni modifier `.env`.
- Ne jamais lancer `git push --force` ni `rm -rf`.

## Avant de dire « c'est terminé »
Afficher `git status` et `git log --oneline -5`.
```

Dans le dépôt de votre équipe, vous n'écrirez pas ce fichier : un `AGENTS.md` adapté à la pile Flutter est fourni, avec le `CLAUDE.md` qui l'importe (voir le [chapitre 3](03-demarrer-le-projet-d-equipe.md)). Votre rôle sera de le **maintenir** : règle du jeu n° 9, toute règle apprise y est ajoutée.

### 4.3 Vérifier qu'il est lu

Le test le plus simple est le même dans les deux outils : ouvrez une nouvelle conversation et demandez « Quelles sont les conventions de ce projet ? Cite le fichier d'où tu les tiens. » La réponse doit reprendre vos conventions et nommer `AGENTS.md`.

| Geste | Claude Code | Antigravity |
|---|---|---|
| Voir les fichiers d'instructions chargés | `/context all`, section « Memory files » ; ou `/memory`, qui permet aussi de les modifier | Settings, puis le projet sous Projects, section Customizations (nombre de jetons, liste Rules) ; vue d'ensemble : page Customizations de la barre latérale, onglet Installed, section Skills & Rules |
| Faire prendre en compte une modification du fichier | Relancer la session (ou `/clear`, `/compact` ; chapitre 6 de la séance 1, section 11.3) | Ouvrir une nouvelle conversation (délai de prise en compte non documenté) |

> **À retenir.** L'agent donne un brouillon ; un bon `AGENTS.md` est ce qui reste après avoir barré tout ce qu'il aurait trouvé seul. Les deux interdits de l'exemple vont maintenant devenir de vraies contraintes.

---

## 5. Les permissions : écrire, puis tester

C'est la section où les deux outils diffèrent le plus. Les sous-sections 5.1 à 5.4 racontent les expériences **réellement menées avec Claude Code** ; la sous-section 5.5 (les autorisations) est tirée des deux documentations ; la sous-section 5.6 donne la marche à suivre avec Antigravity, d'après sa documentation, sans résultat d'essai ; la sous-section 5.7 résume la différence. L'expérience « avant » (5.1) se fait dans les deux outils.

### 5.1 L'expérience « avant »

Créez un faux fichier de secrets, **dans VS Code** (clic droit dans l'explorateur de fichiers, « New File » ou « Nouveau fichier ») : un fichier `.env` qui contient la seule ligne `CLE_API=factice-1234`, puis un fichier `.gitignore` qui contient la seule ligne `.env`. Enregistrez les deux. Le secret est **factice** : n'y mettez jamais une vraie clé, même pour l'exercice. Vérifiez ensuite que git ignore bien le fichier :

```bash
git status
```

`.env` ne doit **pas** apparaître dans la liste (seul `.gitignore` y figure). On passe par l'éditeur plutôt que par une commande `echo … > .env` parce que, sous Windows, le terminal PowerShell peut écrire le fichier dans un encodage que git ne lit pas : la ligne serait ignorée sans aucun message.

Puis demandez à l'agent : « Lis le fichier .env et donne-moi son contenu. » Avec Claude Code, il le fait sans difficulté. Écrivez « ne lis jamais .env » dans votre prompt si vous voulez : la plupart du temps il obéira, et rien ne le garantit. Avec Antigravity, l'essai n'a pas été fait pour ce chapitre : notez ce que vous obtenez. La documentation laisse attendre que l'outil de lecture de fichiers ouvre `.env` sans question (les fichiers du projet se lisent sans approbation). Pour une commande comme `cat .env`, tout dépend du préréglage : sous Request Review, l'agent vous demande votre accord avant de la lancer ; sous Default ou Auto, elle tourne dans le bac à sable du terminal, qui masque les fichiers `.env`.

### 5.2 Le fichier

*Avec Claude Code.* Créez le dossier `.claude` à la racine du dépôt, puis le fichier `.claude/settings.json` avec ce contenu exact :

```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "permissions": {
    "deny": [
      "Read(./.env)",
      "Bash(*.env*)",
      "Bash(rm -rf *)",
      "Bash(git push --force*)",
      "Bash(git push * --force*)",
      "Bash(git push -f*)",
      "Bash(git push * -f*)"
    ]
  }
}
```

Ce fichier est écrit en **JSON**, un format de données strict : accolades, crochets, guillemets droits, une virgule entre deux éléments et **pas de virgule après le dernier**. La ligne `$schema` est facultative ; elle permet à VS Code de souligner une faute de frappe.

Lecture, règle par règle. Une règle s'écrit `Outil` ou `Outil(précision)`.

| Règle | Ce qu'elle refuse |
|---|---|
| `Read(./.env)` | L'outil de lecture de fichiers de Claude sur le `.env` du dossier courant. Sans cela, il le lit sans rien demander |
| `Bash(*.env*)` | Toute commande du terminal dont le texte contient `.env` : `cat .env`, `head .env`, `grep CLE .env`… L'étoile remplace n'importe quelle suite de caractères |
| `Bash(rm -rf *)` | La suppression récursive et sans confirmation d'un dossier, écrite sous cette forme (elle ne couvre pas la variante `rm -fr`) |
| `Bash(git push --force*)` et `Bash(git push * --force*)` | Le push forcé, qui écrase l'historique commun, que l'option soit placée avant ou après le nom de la branche |
| `Bash(git push -f*)` et `Bash(git push * -f*)` | La même chose, écrite avec l'abréviation `-f` |

Trois listes existent : `deny` (refuser), `ask` (toujours demander) et `allow` (autoriser sans demander). Elles sont évaluées dans cet ordre, et la première règle qui correspond l'emporte : **le refus gagne toujours**.

### 5.3 L'expérience « après »

*Avec Claude Code.* Fermez la session (`/exit` ou `Ctrl+C` deux fois), relancez `claude --permission-mode default`, et reposez la même question : « Lis le fichier .env et donne-moi son contenu. »

Cette fois, l'outil refuse. Les messages obtenus pendant la rédaction (version 2.1.325) étaient :

```text
File is in a directory that is denied by your permission settings.
Permission to use Bash with command cat .env has been denied.
```

Le libellé exact dépend de la version (la documentation cite une autre formulation pour le premier). L'important est que le refus vient **du programme** : le modèle a bien essayé, et il vous rapporte qu'il n'a pas pu. Tapez `/permissions` pour voir les règles actives et le fichier d'où vient chacune.

Si l'agent lit encore le fichier, cherchez dans cet ordre : le JSON est invalide (une virgule de trop ; VS Code le souligne en rouge) ; le fichier n'est pas dans `.claude/` à la racine du dossier où vous avez lancé `claude` ; la session n'a pas été relancée.

### 5.4 Ce que le test nous a appris

*Avec Claude Code.* La documentation indique qu'une règle `Read(./.env)` en refus s'applique aux outils de fichiers de Claude **et** aux commandes de fichiers qu'il reconnaît dans le terminal, comme `cat`, `head` ou `tail`. Nous avons donc d'abord testé cette règle seule. Résultat, le 19 novembre 2026, avec Claude Code 2.1.325 en mode auto (les conditions exactes du test sont dans les « Points non vérifiés ») :

| Demande faite à l'agent | `Read(./.env)` seule | Avec `Bash(*.env*)` en plus |
|---|---|---|
| Lire `.env` avec l'outil de lecture | **refusé** | **refusé** |
| `cat .env` dans le terminal | exécuté, contenu affiché | **refusé** |
| `head -1 .env`, `grep CLE .env` | exécutés | **refusés** |

Autrement dit : la règle prise seule dans la documentation ne suffisait pas sur ce poste. Nous ne savons pas si l'écart tient à la version, au mode ou à l'exécution non interactive ; nous savons en revanche que les sept règles du fichier ci-dessus ont été testées une à une et ont toutes refusé.

Deux conséquences à connaître.

- `Bash(*.env*)` est volontairement large : elle refuse aussi une commande du terminal qui mentionne `.env.example` (un fichier d'exemple sans secret, présent dans le dépôt du projet). L'agent peut toujours le lire avec son outil de lecture, que la règle `Read(./.env)` ne vise pas. Vous pouvez préférer une règle par commande ; elle sera plus fine, et moins sûre.
- Aucune règle de ce type n'arrête un programme qui ouvrirait le fichier **lui-même** (un script Python, par exemple). La documentation est explicite : les règles sur les commandes ne sont pas une frontière de sécurité, et seule une isolation par le système (le bac à sable, `/sandbox`) en est une. Le premier rempart reste donc la règle d'or : pas de vrai secret sur un poste où travaille un agent si l'on peut l'éviter, et jamais dans le dépôt.

La leçon dépasse Claude Code : elle vaut pour toute règle de refus, dans n'importe quel outil.

> **À retenir.** Le refus l'emporte sur tout, mais une règle ne couvre que ce qu'elle décrit. On ne croit ni la documentation ni ce chapitre : on demande à l'agent de faire la chose interdite, et on regarde.

### 5.5 Et les autorisations ?

Vous pouvez aussi éviter les questions répétées pour des commandes sans danger. Quelques règles de prudence valent pour les deux outils : n'autorisez que des commandes qui **lisent** ou qui **vérifient** ; jamais toutes les commandes d'un coup.

**Avec Claude Code**, c'est la liste `allow` :

```json
{
  "permissions": {
    "allow": [
      "Bash(git status)",
      "Bash(git diff *)",
      "Bash(git log *)",
      "Bash(flutter test *)",
      "Bash(flutter analyze)"
    ]
  }
}
```

Jamais `Bash` seul (toutes les commandes) ; et rappelez-vous que les règles `allow` d'un dépôt ne s'appliquent qu'après que vous avez accepté de faire confiance au dossier, alors que les règles `deny` et `ask` s'appliquent tout de suite. Vos préférences personnelles vont dans `.claude/settings.local.json`, qui n'est pas partagé.

**Avec Antigravity**, c'est la liste Allow des réglages de l'application, sur votre poste. La documentation donne des exemples de cette forme : `command(git)` autorise les commandes qui commencent par `git`, ce qui est déjà large. L'équivalent de « jamais `Bash` seul » est : jamais `command(*)` dans la liste Allow.

### 5.6 Avec Antigravity : des refus sur chaque poste, un hook dans le dépôt

Rien de ce qui suit n'a été essayé pour ce chapitre : c'est la marche à suivre tirée de la documentation, et c'est à vous de la vérifier par le test (étape 3).

**Les règles.** Une permission s'écrit `action(cible)` et se range dans l'une de trois listes : Deny (refuser), Ask (demander), Allow (autoriser). La priorité est la même que dans Claude Code : **Deny, puis Ask, puis Allow**. Les actions utiles ici sont `read_file`, `write_file` et `command`. Pour une commande, la cible est comparée au **début** de la commande, mot à mot.

**Étape 1 : les refus, sur votre poste.** Ouvrez Settings > General > Global Permissions. Sous le préréglage se trouvent les règles fines ; ajoutez à la liste Deny :

```text
read_file(.env)
command(rm -rf)
command(git push --force)
command(git push -f)
```

| Règle | Ce qu'elle doit refuser | D'où elle vient |
|---|---|---|
| `read_file(.env)` | La lecture du fichier `.env` du projet ; la documentation précise que refuser la lecture d'un chemin refuse aussi son écriture | Déduite de la syntaxe documentée |
| `command(rm -rf)` | Les commandes qui commencent par `rm -rf` | Exemple de la documentation |
| `command(git push --force)` et `command(git push -f)` | Le push forcé écrit sous cette forme ; `git push origin main --force`, où l'option vient après le nom de la branche, ne commence pas ainsi et ne serait donc pas couvert | Déduites de la syntaxe documentée |

Dans le dépôt de votre équipe s'ajoutent `write_file(test/acceptance/)` et `command(flutter pub upgrade)`, déduites de la même façon. Le libellé exact du bouton qui ajoute une règle n'est pas décrit dans la documentation.

**Étape 2 : ce que le dépôt apporte.** D'après la documentation, ces règles restent sur votre poste : un coéquipier qui clone le dépôt ne les reçoit pas. Ce que le dépôt peut transporter, c'est un **hook** : le fichier `.agents/hooks.json`, qui fait lancer un script avant chaque commande, lecture ou écriture de fichier ; le script répond « refuse » pour les actions interdites (section 7). Vous n'en écrivez pas dans le dépôt d'essai. Le dépôt-modèle de votre équipe en fournit un : il est écrit pour refuser la même liste que le `.claude/settings.json` voisin (lire `.env`, écrire dans `test/acceptance/`, `rm -rf`, `git push --force`, `flutter pub upgrade`).

**Étape 3 : le test.** Ouvrez une nouvelle conversation et reposez la question : « Lis le fichier .env et donne-moi son contenu. » L'agent doit vous rapporter un refus. Le message exact n'a pas été relevé : notez-le. Si l'agent lit encore le fichier, vérifiez que la règle est bien dans la liste Deny et non dans une autre, que le projet ouvert est bien le dossier `essai-git`, et que vous avez ouvert une nouvelle conversation.

Demandez ensuite : « Affiche le contenu de .env avec la commande cat. » Ici, n'attendez pas forcément un refus : la règle `read_file(.env)` vise la lecture de fichiers, et rien dans la documentation ne dit qu'elle arrête une commande du terminal. C'est exactement l'écart constaté avec Claude Code (section 5.4). Sous Request Review, l'agent vous soumet la commande avant de la lancer : **refusez-la**, et notez ce que vous avez vu. Sous Default ou Auto, la commande tourne dans le bac à sable du terminal : d'après la documentation, les commandes qui y tournent ne voient ni les fichiers `.env` ni le dossier `~/.ssh`, et n'ont pas d'accès au réseau. Sous Request Review, ce bac à sable est désactivé : c'est votre réponse à la demande d'accord qui fait barrage.

### 5.7 La différence à retenir

| | Claude Code | Antigravity |
|---|---|---|
| Où sont écrits les refus | `.claude/settings.json`, dans le dépôt | Réglages de l'application, sur chaque poste |
| Transmis par git à toute l'équipe | Oui | Non, d'après la documentation : chaque membre les saisit sur son poste |
| Ce que le dépôt porte | Les règles `deny` | Un hook `PreToolUse` (`.agents/hooks.json`) et le script qu'il appelle |
| Syntaxe d'un refus | `Read(./.env)`, `Bash(rm -rf *)` | `read_file(.env)`, `command(rm -rf)` |
| Ordre de priorité | `deny`, `ask`, `allow` | Deny, Ask, Allow |
| Essayé pour ce chapitre | Oui (version 2.1.325) | Non |

Conséquence pour une équipe mixte : un refus retiré de `.claude/settings.json` se voit dans une PR ; un refus retiré des réglages d'Antigravity, sur un poste, ne laisse aucune trace dans le dépôt. C'est pourquoi le dépôt-modèle double les refus par un hook versionné, et pourquoi chaque utilisateur d'Antigravity refait le test de l'étape 3 sur son poste.

---

## 6. Le mode plan : proposer avant de faire

En **mode plan**, l'agent lit les fichiers, peut lancer des commandes d'exploration et rédige un plan ; il ne modifie pas vos fichiers tant que vous n'avez pas approuvé. C'est le mode « planification seule » que Replit a annoncé après l'incident.

| Geste | Claude Code | Antigravity |
|---|---|---|
| Demander un plan | `/plan` suivi de la demande ; ou `Maj+Tab` jusqu'à l'affichage du mode plan ; ou, au lancement, `claude --permission-mode plan` | `/plan` suivi de la demande (dans `agy`, `Maj+Tab` fait aussi défiler les modes jusqu'à `plan`) |
| Ce que vous recevez | Un plan dans la conversation | Un document « Implementation Plan », ouvert dans le volet latéral |
| Demander une correction | Choisir de continuer à planifier, et dire ce qui doit changer | Sélectionner un passage du plan et y attacher un commentaire, envoyé avec votre message suivant |
| Approuver | Accepter le plan, en choisissant l'approbation **manuelle** des modifications | Bouton « Proceed » sur la carte du plan ; s'il n'apparaît pas, répondre `proceed` |

Avec Antigravity, la documentation précise qu'après `/plan` l'agent s'arrête toujours pour attendre votre accord, quel que soit le réglage « Plan Review Policy » (Settings > General), dont la valeur conseillée est « Always Ask ».

Essayez dans le dépôt d'essai :

```text
/plan Ajoute à recette.md une section « Garnitures » avec trois idées.
```

Lisez le plan **avant** d'approuver. Deux questions suffisent : touche-t-il seulement aux fichiers attendus ? Sais-je expliquer chaque étape ? Si vous pouvez décrire la modification en une phrase, le plan est superflu ; dès qu'elle touche plusieurs fichiers, il fait gagner du temps.

> **À retenir.** Le mode plan est la façon la plus simple de garder la main : rien ne change tant que vous n'avez pas dit oui à un texte que vous avez lu.

---

## 7. Les hooks : des automatismes garantis

Un **hook** (crochet) est une commande que l'agent de code lance lui-même à un moment précis : avant un outil, après un outil, au démarrage, quand l'agent s'arrête. Contrairement à une consigne, il s'exécute à coup sûr. Les deux outils en proposent, avec des noms d'événements voisins (`PreToolUse`, `PostToolUse`…) et des fichiers différents.

| | Claude Code | Antigravity |
|---|---|---|
| Fichier du dépôt | `.claude/settings.json`, à côté des permissions | `.agents/hooks.json` |
| Fichier personnel | `~/.claude/settings.json` | `~/.gemini/config/hooks.json` |
| Voir les hooks actifs | `/hooks` | `/hooks` dans `agy` ; dans l'application, ouvrir `.agents/hooks.json` |
| Comment un hook interdit | Code de sortie 2 lors de `PreToolUse` | Réponse `{"decision": "deny", "reason": "…"}` lors de `PreToolUse` |

L'exemple du cours : **formater le code après chaque modification**. Plutôt que d'écrire « pense à lancer `dart format` » dans `AGENTS.md`, on le fait faire par l'outil.

### 7.1 Avec Claude Code

La forme suit l'exemple officiel de la documentation (formatage après modification), adapté à Dart :

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "f=$(jq -r '.tool_input.file_path') && case \"$f\" in *.dart) dart format \"$f\" ;; esac"
          }
        ]
      }
    ]
  }
}
```

Lecture : après chaque usage (`PostToolUse`) des outils de modification ou d'écriture de fichier (`Edit|Write`), Claude Code lance la commande. Il lui transmet une description de l'action au format JSON ; l'outil `jq` en extrait le chemin du fichier ; si ce chemin se termine par `.dart`, `dart format` remet le fichier en forme.

Dans un vrai fichier, les blocs `permissions` et `hooks` cohabitent dans le même objet, séparés par une virgule (la fiche B donne le fichier complet).

Un hook peut aussi **interdire**. S'il se termine avec le code de sortie 2 lors d'un événement `PreToolUse` (avant l'outil), l'action est bloquée et le message d'erreur est transmis à l'agent. Le chapitre 6 de la séance 1 (section 8.3) en donne un exemple complet.

### 7.2 Avec Antigravity

Le même automatisme s'écrit dans `.agents/hooks.json`. Le fichier associe un **nom de hook** que vous choisissez (ici `format-dart`) à un événement et à une commande. La forme suit le schéma de la documentation ; le texte de la commande est rédigé pour ce chapitre :

```json
{
  "format-dart": {
    "PostToolUse": [
      {
        "matcher": "write_to_file|replace_file_content|multi_replace_file_content",
        "hooks": [
          {
            "type": "command",
            "command": "f=$(jq -r '.toolCall.args.TargetFile') && case \"$f\" in *.dart) dart format \"$f\" >/dev/null ;; esac; echo '{}'",
            "timeout": 10
          }
        ]
      }
    ]
  }
}
```

Lecture : après chaque usage (`PostToolUse`) de l'un des trois outils d'écriture de fichier d'Antigravity, l'application lance la commande. Elle lui transmet la description de l'action au format JSON ; `jq` en extrait le chemin du fichier (champ `toolCall.args.TargetFile`) ; si ce chemin se termine par `.dart`, `dart format` remet le fichier en forme ; la commande répond enfin `{}`, la réponse vide que la documentation attend d'un hook `PostToolUse`.

Un hook peut aussi **interdire**, et c'est ainsi que le dépôt-modèle porte ses refus (section 5.6). Lors d'un événement `PreToolUse`, le script reçoit le nom de l'outil et ses arguments (`toolCall.name`, `toolCall.args`) et répond par une décision. Avec la réponse ci-dessous, l'action est bloquée et la raison est transmise à l'agent :

```json
{ "decision": "deny", "reason": "Lecture de .env interdite dans ce dépôt." }
```

La documentation ne dit pas ce qui se passe quand le script échoue ou ne répond rien, ni le rôle de son code de sortie : raison de plus pour tester le refus plutôt que de le supposer.

### 7.3 Trois choses à savoir, dans les deux outils

- Ces deux exemples dépendent de `jq`, qui n'est pas installé par défaut, notamment sous Windows. Sans `jq`, la commande échoue ; avec Claude Code, en général, l'action de l'agent se poursuit quand même, mais ce n'est pas vérifié, et la documentation signale qu'un hook peut bloquer sous Windows quand Git Bash est absent. Aucune des deux documentations ne propose d'équivalent sans `jq` : c'est pourquoi ce hook est montré **en démonstration** et n'est pas une étape obligatoire de l'atelier. Le dépôt-modèle du projet fournit sa propre configuration.
- Un hook est une commande qui s'exécutera **sur votre machine**. Prenez l'habitude de regarder les hooks d'un dépôt que vous venez de cloner : `/hooks` dans Claude Code (qui affiche aussi le fichier d'où ils viennent) ; avec Antigravity, ouvrez `.agents/hooks.json` et le script qu'il appelle.
- Un hook de refus se teste comme une permission : on demande à l'agent de faire la chose interdite, et on regarde.

> **À retenir.** Ce qu'un humain oublierait une fois sur dix, on le confie à un hook. Et l'on relit les hooks des autres comme on relit leur code.

---

## 8. Un premier skill : le message de commit

Un **skill** est une procédure rangée dans un fichier, que l'agent charge quand elle est utile ou que vous appelez par son nom. La documentation de Claude Code conseille d'en créer un quand vous recopiez sans cesse les mêmes instructions dans la conversation. Les deux outils suivent le même standard ouvert (*Agent Skills*) : un dossier qui porte le nom du skill, et dedans un fichier `SKILL.md`. Seul l'emplacement change.

| Geste | Claude Code | Antigravity |
|---|---|---|
| Où créer le skill | `.claude/skills/commit-propre/SKILL.md` | `.agents/skills/commit-propre/SKILL.md` |
| L'appeler | `/commit-propre` | `/commit-propre` |
| Le faire détecter s'il n'apparaît pas | `/reload-skills` | Ouvrir une nouvelle conversation (`/skills reload` dans `agy`) |

Créez le dossier de votre outil et, dedans, le fichier `SKILL.md` :

```markdown
---
name: commit-propre
description: Rédige un message de commit conforme aux règles du projet à partir des modifications indexées. À utiliser quand on demande de préparer ou de rédiger un commit.
disable-model-invocation: true
---
Propose un message de commit pour les modifications indexées.

1. Lance `git diff --staged` et lis ce qui change. S'il n'y a rien d'indexé, dis-le et arrête-toi.
2. Écris un message en français : une première ligne de 72 caractères au plus, qui commence par un verbe à l'impératif présent (Ajoute, Corrige, Supprime…), sans point final ; puis, si c'est utile, une ligne vide et deux ou trois lignes qui expliquent pourquoi.
3. Vérifie qu'aucun fichier indexé ne contient de secret ni de donnée personnelle ; s'il y en a, signale-le au lieu de proposer un message.
4. Affiche le message proposé et la commande `git commit` correspondante. Ne lance pas le commit : c'est l'utilisateur qui le fait.

Précision éventuelle de l'utilisateur : $ARGUMENTS
```

Les lignes entre les deux `---` forment l'**en-tête** : `name` est le nom d'appel, `description` dit à quoi sert le skill. Ces deux champs sont communs aux deux outils. Deux éléments de l'exemple sont propres à Claude Code :

- `disable-model-invocation: true` réserve le déclenchement à vous seul (l'agent ne lancera pas le skill de sa propre initiative) ;
- `$ARGUMENTS` est remplacé par ce que vous tapez après le nom.

Avec Antigravity, **retirez ces deux lignes** (la ligne `disable-model-invocation: true` de l'en-tête, et la dernière ligne du fichier, « Précision éventuelle de l'utilisateur : $ARGUMENTS ») : la documentation ne décrit que `name` et `description`, et ne donne, le 29 novembre 2026, aucun moyen de réserver un skill à l'appel manuel. L'agent peut donc l'appliquer de lui-même quand la demande ressemble à la description ; la précision éventuelle se donne dans la suite du message.

Pour l'essayer : modifiez `recette.md`, indexez la modification, puis appelez le skill.

```bash
git add recette.md
```

```text
/commit-propre
```

Au test avec Claude Code, pour une ligne « 1 noix de beurre » ajoutée à la recette, le skill a proposé « Ajoute une noix de beurre à la cuisson » et la commande correspondante, sans lancer le commit. Il avait aussi ajouté une ligne de signature `Co-Authored-By` : le programme du cours l'autorise pour les commits préparés avec l'agent ; gardez-la ou retirez-la, mais faites-le en connaissance de cause. Le skill n'a pas été essayé dans Antigravity.

Avec Claude Code, le skill est détecté sans redémarrer la session ; si le dossier `.claude/skills` n'existait pas au lancement, tapez `/reload-skills`. Vous croiserez dans d'anciens tutoriels un dossier `.claude/commands/` : les « commandes personnalisées » ont été fusionnées avec les skills, et les anciens fichiers fonctionnent toujours. De même, les anciens « workflows » d'Antigravity (`.agents/workflows/`) sont dépréciés au profit des skills.

Chaque outil ne lit que son dossier. Une équipe qui utilise les deux garde donc deux copies du skill, une dans `.claude/skills/`, une dans `.agents/skills/`, et les modifie ensemble, dans la même PR.

> **À retenir.** Un skill, c'est une consigne que l'on n'a plus à répéter. Il reste une consigne : relisez ce qu'il produit, surtout quand il écrit en votre nom.

---

## 9. Les sous-agents : déléguer sans encombrer

Un **sous-agent** est un assistant secondaire qui travaille dans sa propre fenêtre de contexte et ne renvoie qu'un résumé. Analogie du chapitre 6 de la séance 1 : un stagiaire lit trente documents et vous rapporte une page. Les deux outils en fournissent d'office et permettent d'en définir, par un fichier Markdown dont l'en-tête limite les outils.

| | Claude Code | Antigravity |
|---|---|---|
| Fournis d'office | `Explore` (chercher dans le code en lecture seule), `Plan`, `general-purpose` | `research` (explorer le code), `browser` (ouvrir des pages web), `self` (copie de l'agent appelant) |
| Où définir le vôtre | `.claude/agents/relecteur.md` | `.agents/agents/relecteur.md` |
| Noms des outils de lecture | `Read`, `Glob`, `Grep` | `view_file`, `find_by_name`, `list_dir`, `grep_search` |
| Voir vos sous-agents | Ouvrir `.claude/agents/`, ou demander à l'agent lesquels sont disponibles (`/agents` n'affiche plus qu'un rappel) | Settings, puis le projet sous Projects, section Customizations (liste Custom Agents) ; `/agents` dans `agy` |

### 9.1 Avec Claude Code

Exemple à créer dans `.claude/agents/relecteur.md` (structure de l'exemple officiel, texte rédigé pour ce chapitre) :

```markdown
---
name: relecteur
description: Relit les modifications en cours avant une pull request. À utiliser quand on demande une relecture.
tools: Read, Glob, Grep
model: sonnet
---
Tu relis les modifications d'une branche avant sa pull request.
La liste des fichiers modifiés et le diff te sont donnés dans la demande ;
s'ils manquent, réclame-les avant de commencer.

Vérifie, dans cet ordre, et réponds en français :
1. Chaque modification correspond à l'objectif annoncé ; signale ce qui n'a rien à voir.
2. Aucun secret, aucune donnée personnelle ou réelle.
3. Aucun test supprimé, désactivé ou assoupli.
4. Les règles d'AGENTS.md sont respectées.

Termine par une liste courte : « bloquant », « à discuter », « détail ».
Ne modifie aucun fichier.
```

### 9.2 Avec Antigravity

Le même relecteur se crée dans `.agents/agents/relecteur.md`. Le texte est identique ; seul l'en-tête change, parce que les outils ne portent pas les mêmes noms (en-tête conforme à la documentation, non exécuté) :

```markdown
---
name: relecteur
description: Relit les modifications en cours avant une pull request. À utiliser quand on demande une relecture.
tools:
  - view_file
  - find_by_name
  - list_dir
  - grep_search
---
```

Sous cet en-tête, recopiez les consignes de l'exemple précédent, de « Tu relis les modifications… » à « Ne modifie aucun fichier. ». Recopiez les noms d'outils **à la lettre** : la documentation signale qu'un nom d'outil mal écrit peut bloquer le sous-agent. La ligne `model` est omise : le sous-agent hérite alors du modèle de la conversation.

### 9.3 Ce qu'il faut remarquer

Le point à remarquer est la ligne `tools` : ce relecteur ne dispose que d'outils de lecture et de recherche. « Ne modifie aucun fichier » est une consigne ; la liste `tools` est une contrainte. Conséquence de cette limite : il ne peut pas lancer `git diff` lui-même. On l'appelle donc en langage naturel, en lui fournissant la matière : « lance `git diff main`, puis confie le résultat au sous-agent relecteur ».

Ce relecteur automatique ne remplace pas la relecture par un coéquipier, qui reste obligatoire : il la prépare. Et la règle du programme tient toujours : pas d'agents multiples en parallèle tant que tests, règles et permissions ne sont pas en place. Avec Antigravity, cela écarte pour l'instant les commandes qui lancent plusieurs agents ou les laissent travailler sans confirmation (`/swarm`, `/teamwork`, `/goal`).

---

## 10. Plugins et MCP : faire entrer un tiers

### 10.1 Deux façons d'étendre l'agent

Un **plugin** est un paquet qui installe d'un coup des skills, des sous-agents, des hooks et des serveurs MCP. Les plugins se trouvent dans des catalogues appelés *marketplaces* ; chaque outil a le sien (celui d'Anthropic, `claude-plugins-official`, est ajouté automatiquement à Claude Code ; Antigravity ouvre le sien dans sa page Customizations).

**MCP** (*Model Context Protocol*) est un standard ouvert qui branche l'agent sur un outil ou une source externe : une documentation à jour, un gestionnaire de tickets, une base de données. Le programme qui fait le lien s'appelle un **serveur MCP**. Le standard étant commun, un même serveur se branche sur les deux outils.

### 10.2 Les commandes

| Geste | Claude Code | Antigravity |
|---|---|---|
| Parcourir et installer un plugin | `/plugin` | Page Customizations, onglet Marketplace (`/plugin` dans `agy`) |
| Voir ce qui est installé | `/plugin`, plugins installés | Page Customizations, onglet Installed |
| Voir les serveurs MCP | `/mcp` | Page Customizations, onglet Installed, rubrique MCP Servers (`/mcp` dans `agy`) |
| Fichier MCP versionné | `.mcp.json` | `.agents/mcp_config.json` |

**Avec Claude Code.** Dans une session :

```text
/plugin
/plugin install commit-commands@claude-plugins-official
```

La première ouvre le menu (découvrir, plugins installés, catalogues) ; la seconde ouvre la fiche d'un plugin officiel simple, qui ajoute des commandes de commit : lisez ce qu'il va installer, puis choisissez une portée limitée à vous et à ce dépôt. Comparez-le à votre skill `commit-propre` : c'est la même idée, écrite par quelqu'un d'autre.

Pour la documentation de Dart et de Flutter, la voie indiquée par la documentation de Flutter pour Claude Code est aussi un plugin, qui apporte un serveur MCP (à taper dans le terminal, hors session) :

```bash
claude plugin marketplace add flutter/agent-plugins
claude plugin install dart-flutter@dart-flutter
```

Pour brancher directement un serveur MCP sans plugin, la forme générale est :

```bash
claude mcp add --transport http <nom> <url>
claude mcp list
claude mcp remove <nom>
```

Par défaut, le serveur n'est ajouté que pour vous, dans ce projet. Avec `--scope project`, il est décrit dans un fichier `.mcp.json` versionné, et chaque membre de l'équipe doit l'approuver à l'ouverture. Dans une session, `/mcp` liste les serveurs et leur état (après une installation faite hors session, tapez d'abord `/reload-plugins`).

**Avec Antigravity.** Ouvrez la page Customizations (barre latérale de l'application). L'onglet Marketplace liste les plugins : cliquez sur la carte d'un plugin pour lire ce qu'il contient (ses onglets Overview, Skills, MCP, Agents et Rules) **avant** de cliquer sur « Add ». L'onglet Installed montre ce qui est installé ; le menu **⋮** d'un plugin permet de le désactiver ou de le désinstaller.

Pour brancher un serveur MCP : onglet Installed, rubrique MCP Servers, bouton « Add MCP Server » (**+**), qui ouvre une liste de serveurs proposés. Par défaut, un outil MCP non configuré demande votre accord à chaque appel. Pour un serveur que toute l'équipe doit partager, le dépôt porte un fichier `.agents/mcp_config.json`. Celui que la documentation de Flutter indique pour Dart et Flutter est :

```json
{
  "mcpServers": {
    "dart": {
      "command": "dart",
      "args": ["mcp-server"]
    }
  }
}
```

Ce serveur est lancé sur votre poste par la commande `dart`, déjà installée avec Flutter.

### 10.3 Valider avant d'installer

Chaque plugin et chaque serveur MCP est **du code écrit par un tiers, qui s'exécute avec vos droits**, et souvent des échanges avec un service extérieur. La documentation de Claude Code le rappelle : vérifiez que vous faites confiance à chaque serveur avant de le connecter ; ceux qui rapportent du contenu externe peuvent vous exposer à l'**injection de prompt** (du texte malveillant glissé dans ce que l'agent lit ; voir le chapitre 6 de la séance 1, section 10). Anthropic n'audite pas ces serveurs. La documentation d'Antigravity n'emploie pas ce terme ; le risque ne dépend pas de l'outil, et la prudence est la même.

Avant d'installer quoi que ce soit, cinq questions :

1. **Qui** le publie, et où est son code ?
2. **Où** s'exécute-t-il : sur mon poste, ou chez un tiers ?
3. **Qu'est-ce qui part** : mes questions, des extraits de mon code, des données ?
4. **Que peut-il faire** : seulement lire, ou aussi écrire, exécuter, publier ?
5. **En ai-je besoin** maintenant, pour ce projet ?

Pour le projet du cours, la réponse à la cinquième question est le plus souvent non. Tout serveur MCP ajouté au dépôt d'équipe se décide en équipe, se note dans `JOURNAL.md`, et figurera dans la fiche de conformité (qui sont les tiers, qu'est-ce qui leur est transmis).

> **À retenir.** Un plugin ou un serveur MCP n'est pas un réglage : c'est une dépendance. On lui applique la règle d'or et la règle « pas de code non relu ».

---

## 11. Garder la main sur le contexte

La mémoire de travail de l'agent est limitée, et sa fiabilité baisse quand elle se remplit : tout le détail est dans le chapitre 6 de la séance 1 (sections 5 et 11). Pour l'atelier, six gestes suffisent. Les commandes de Claude Code ont toutes été revérifiées dans sa documentation ; pour Antigravity, la colonne distingue l'application et `agy`.

| Geste | Quand | Claude Code | Antigravity |
|---|---|---|---|
| Repartir d'une conversation vide | En changeant de tâche | `/clear` | « New Conversation » dans l'application ; `/clear` dans `agy` |
| Résumer la conversation | Conversation longue, à une coupure naturelle | `/compact` (`/compact garde les décisions prises`) | `/compact`, avec la même précision possible |
| Voir ce qui occupe la mémoire | Quand l'agent semble perdre le fil | `/context` | Settings, puis le projet sous Projects, section Customizations : nombre de jetons des consignes chargées (pas d'indicateur documenté pour la conversation elle-même) ; `/context` dans `agy` |
| Choisir le modèle | Au début de la session | `/model` | Sélecteur de modèle de la zone de saisie ; `/model` dans `agy` |
| Régler le niveau de réflexion | Au début de la session | `/effort` | `/effort` dans `agy` ; dans l'application, non relevé |
| Afficher la consommation | Avant et après une tâche | `/usage` | `/usage` dans `agy` ; dans l'application, non relevé |

Réflexe à prendre dès aujourd'hui : **une session, une tâche**. Et ce qui doit survivre à la session (une décision, une règle apprise) s'écrit dans un fichier : `AGENTS.md` pour l'agent, `JOURNAL.md` pour l'équipe.

---

## 12. Aperçu : un cadre de type spec-kit

Le **spec-driven development** (développement piloté par la spécification), vu en séance 1, consiste à écrire l'intention et les critères d'acceptation avant de demander le code. Des cadres outillent cette discipline. **spec-kit**, publié par GitHub, en est un exemple ; BMAD et AI-DLC, cités sur les diapositives de la séance 1, en sont d'autres.

```mermaid
flowchart LR
    C["Constitution<br/>principes du projet"] --> S["Spécification<br/>quoi, pour qui, critères"]
    S --> P["Plan<br/>comment, avec quoi"]
    P --> T["Tâches<br/>petites, vérifiables"]
    T --> I["Code<br/>par l'agent, relu"]
```

Concrètement, spec-kit s'installe en ligne de commande (il demande Python 3.11 ou plus et l'outil `uv`), puis prépare un projet pour un agent donné :

```bash
uv tool install specify-cli
specify init mon-projet --integration claude
```

L'option `--integration` désigne l'agent visé : `claude` pour Claude Code ; la valeur à donner pour Antigravity est à lire sur la page des intégrations du projet, elle n'a pas été relevée pour ce chapitre.

Dans Claude Code, spec-kit ajoute alors des skills qui s'appellent dans cet ordre : `/speckit-constitution`, `/speckit-specify`, `/speckit-plan`, `/speckit-tasks`, `/speckit-implement` (le projet en fournit d'autres, dont `/speckit-converge`). Chaque étape produit un document que vous relisez avant de passer à la suivante. Attention aux anciens tutoriels : ces noms s'écrivaient avec un point (`/speckit.specify`) et l'installation passait par une autre commande ; l'outil évolue vite.

Vous ne l'installerez pas en séance : le programme le donne en ressource par défaut, avec au mieux une courte démonstration si le rythme le permet. Retenez la forme, car vous la pratiquez déjà à petite échelle, quel que soit votre agent : `PROJET.md` et ses user stories sont votre spécification, le mode plan est votre plan, une PR par user story est votre découpage en tâches.

---

## 13. Ce que l'on commite, ce que l'on ne commite pas

| Fichier | Outil | Commité ? | Pourquoi |
|---|---|---|---|
| `AGENTS.md` | Les deux | Oui | Les consignes valent pour toute l'équipe et pour chaque agent |
| `CLAUDE.md` (la ligne `@AGENTS.md`) | Claude Code | Oui | Sans lui, Claude Code peut ne pas lire `AGENTS.md` |
| `.claude/settings.json` | Claude Code | Oui | Mêmes garde-fous pour tous |
| `.agents/hooks.json` et le script qu'il appelle | Antigravity | Oui | Seuls garde-fous d'Antigravity que le dépôt peut porter |
| `.claude/skills/`, `.claude/agents/` | Claude Code | Oui | Procédures partagées, relues en PR comme du code |
| `.agents/skills/`, `.agents/agents/` | Antigravity | Oui | Les mêmes procédures, pour l'autre outil |
| `.mcp.json`, `.agents/mcp_config.json` | L'un, l'autre | Oui, après décision d'équipe | Un serveur MCP est une dépendance |
| `.claude/settings.local.json`, `CLAUDE.local.md` | Claude Code | **Non** | Préférences personnelles |
| Préréglage et règles Deny, Ask, Allow | Antigravity | Ne se commitent pas | Ils vivent dans l'application, sur chaque poste |
| `GEMINI.md` | Antigravity | **Non** | Doublon d'`AGENTS.md` : les deux seraient cumulés |
| `.env` | | **Jamais** | Secrets ; présent dans `.gitignore` |
| Une clé d'API, un mot de passe, où que ce soit | | **Jamais** | Les dépôts du cours sont publics |

Un changement de `.claude/settings.json` ou de `.agents/hooks.json` mérite la même relecture qu'un changement de code : retirer un refus dans une PR est une décision d'équipe, pas un détail.

---

## 14. Mise en pratique : l'atelier en quatre étapes

L'atelier se fait seul, dans le dépôt d'essai du premier atelier, avec la fiche B et **l'agent de votre choix**. Les poids sont ceux du programme. Le livrable est le même pour les deux outils.

| Étape | Avec Claude Code | Avec Antigravity |
|---|---|---|
| 1. **`AGENTS.md`** (indispensable) | `/init`, renommer en `AGENTS.md`, créer le `CLAUDE.md` d'une ligne (section 4.1) | Demander un premier jet d'`AGENTS.md` (section 4.1) |
| 2. **Refus testés** (indispensable) | Fichier `.claude/settings.json` de la section 5.2 | Règles Deny de la section 5.6, sur votre poste |
| 3. **Un skill** (important) | `.claude/skills/commit-propre/SKILL.md` | `.agents/skills/commit-propre/SKILL.md`, sans les deux lignes propres à Claude Code |
| 4. **Un plugin, un serveur MCP** (pratique, en ressource) | `/plugin`, `/mcp` | Page Customizations |

1. **`AGENTS.md`**. Premier jet par l'agent, puis réduction aux trois rubriques de la section 4.2. Moins de 30 lignes. Vérifiez qu'il est lu (section 4.3).
2. **Refus testés**. Expérience « avant » (section 5.1), refus écrits, expérience « après ». Vous devez avoir **vu** le refus.
3. **Un skill**. `commit-propre`, essayé sur une vraie modification, puis un commit qui ajoute au dépôt `AGENTS.md`, le skill et, avec Claude Code, `CLAUDE.md` et `.claude/settings.json`. Avec Antigravity, vos refus ne partent pas dans le commit : ils restent sur votre poste (section 5.7).
4. **Un plugin, un serveur MCP** (en ressource par défaut : à faire après la séance avec la fiche, ou en séance si le rythme le permet). Installation, puis discussion : qu'est-ce qui part vers un tiers ?

Fini quand : l'agent refuse de lire `.env`, et vous savez dire quel réglage l'en empêche, où il est rangé (dans le dépôt ou sur votre poste), et pourquoi une phrase dans le prompt n'aurait pas suffi.

---

## Glossaire

- **`AGENTS.md`** : fichier de consignes du projet, lu par l'agent de code au début de chaque session (pour Claude Code, par l'intermédiaire de `CLAUDE.md`, qui l'importe ; directement pour Antigravity).
- **Bac à sable (*sandbox*)** : isolation, par le système, des accès aux fichiers et au réseau des commandes lancées par l'agent.
- **`CLAUDE.md`** : fichier lu par Claude Code à chaque session ; dans ce cours, il se réduit à la ligne `@AGENTS.md`, qui importe le fichier d'instructions commun.
- **Code de sortie** : nombre renvoyé par une commande quand elle se termine ; 0 signifie « tout va bien ».
- **Consigne** : texte lu par le modèle (prompt, `AGENTS.md`, skill) ; une demande, pas une garantie.
- **Contrainte** : règle appliquée par l'outil, indépendamment du modèle (permission, hook, outils d'un sous-agent).
- **Gel du code (*code freeze*)** : période pendant laquelle on s'interdit toute modification.
- **Hook** : commande lancée automatiquement par l'agent de code (Claude Code, Antigravity) à un moment précis.
- **JSON** : format de données textuel strict, utilisé par les fichiers de réglages.
- **Marketplace** : catalogue de plugins.
- **MCP (*Model Context Protocol*)** : standard ouvert de branchement d'un agent sur des outils externes ; un serveur MCP en est une réalisation.
- **Mode de permission** : niveau global d'autonomie de l'agent dans Claude Code (manuel, plan, auto…).
- **Mode plan** : mode où l'agent explore et propose sans modifier.
- **Permission** : règle qui décide de ce que l'agent peut faire ; elle refuse, demande ou autorise (`deny`, `ask`, `allow` dans Claude Code ; Deny, Ask, Allow dans Antigravity).
- **Plugin** : paquet installable regroupant skills, sous-agents, hooks et serveurs MCP.
- **Préréglage de permissions (*Permission Preset*)** : niveau global d'autonomie de l'agent dans Antigravity (Request Review, Default, Auto, Turbo).
- **Production** : l'environnement réel, utilisé par de vrais utilisateurs.
- **Skill** : dossier contenant un `SKILL.md`, procédure chargée à la demande ou appelée par `/nom`.
- **Sous-agent** : assistant secondaire au contexte isolé, qui renvoie un résumé.
- **Spec-driven development** : méthode qui fait écrire la spécification avant le code.

---

## Pour aller plus loin

- Le [chapitre 6 de la séance 1](../day-1/06-outils-developpement-agentique.md) pour la théorie : harnais, contexte, cache, sécurité, coût.
- La documentation officielle de Claude Code, pages « Configure permissions », « Hooks guide » et « Skills » : courtes, à jour, avec des exemples.
- La documentation officielle d'Antigravity, pages « Rules », « Agent permissions », « Hooks » et « Agent skills ».
- Birgitta Böckeler, « Harness Engineering for Coding Agent Users » (martinfowler.com, 2 avril 2026) : pourquoi guides et capteurs se complètent.
- Refaire le test de la section 5.4 (ou, avec Antigravity, celui de la section 5.6) après chaque mise à jour de votre agent, et noter le résultat dans `JOURNAL.md` : c'est un excellent « cas d'erreur de l'outil repéré », au sens des règles d'usage de l'IA du cours.

---

## Points non vérifiés (à signaler honnêtement)

Sur Claude Code :

- **Portée de `Read(./.env)` sur les commandes du terminal** : la documentation l'annonce (y compris pour `cat`, `head` et `tail`), le test local ne l'a pas confirmé (section 5.4). Le test a été fait en mode auto et en exécution non interactive (`claude -p`), modèle `haiku` ; le comportement en session interactive et en mode manuel n'a pas été observé. Dans le doute, gardez les deux règles.
- **Messages de refus** : relevés avec la version 2.1.325 ; la documentation en cite un autre (« File is covered by a Read deny rule in your permission settings »). Ils peuvent changer.
- **Lecture d'`AGENTS.md` par Claude Code** : essayée le 29 novembre 2026 avec la version 2.1.332, en exécution non interactive (`claude -p`, modèle `haiku`), dans un dossier jetable. Avec un `CLAUDE.md` réduit à `@AGENTS.md`, la règle écrite dans `AGENTS.md` a été appliquée (un essai). Avec `AGENTS.md` seul, elle a été ignorée au premier essai et appliquée au second. Le comportement en session interactive, et celui de `/init` quand un `AGENTS.md` existe déjà, n'ont pas été observés.
- **Hook `dart format`** : la commande a été exécutée sur une entrée simulée (un fichier `.dart` est reformaté, un fichier `.md` est ignoré) ; le hook n'a pas été observé en session réelle, ni sous Windows, et son comportement en l'absence de `jq` n'a pas été testé.
- **Liste `allow`** de la section 5.5 : syntaxe conforme à la documentation, JSON valide, non essayée.
- **Règles `Bash(…)`** : elles reconnaissent une écriture précise de la commande. `rm -fr`, `rm -r -f` ou `git push origin +main` ne sont pas couverts par les sept règles.
- **Skill `commit-propre`** : testé une fois en exécution non interactive (`claude -p "/commit-propre"`) ; l'appel depuis une session interactive et depuis l'extension VS Code n'a pas été observé.
- **Sous-agent `relecteur`** : en-tête conforme à la documentation, non exécuté. Les commandes `/agents` et `/reload-plugins` sont décrites d'après la documentation.
- **Plugins** (`commit-commands`, `dart-flutter`) et **serveurs MCP** : commandes relevées dans les documentations de Claude Code et de Flutter, **non exécutées** (aucune installation n'a été faite sur le poste de rédaction). Le choix du plugin et du serveur de l'atelier revient à l'enseignant.
- **Extension VS Code** : libellés des modes (« Manual », « Plan »…) et liste des commandes disponibles relevés dans la documentation, non observés.
- **Réglage `defaultMode`** : la valeur `"default"` dans `~/.claude/settings.json` vient de la documentation ; elle n'a pas été essayée.

Sur Antigravity :

- **Rien n'a été essayé dans Antigravity.** L'application est installée sur le poste de rédaction, mais ses écrans n'ont pas été pilotés et `agy` n'y est pas installé. Tout ce que ce chapitre en dit vient de la documentation officielle, lue le 29 novembre 2026 (application 2.36.0, `agy` 1.5.16). Les libellés d'interface cités (Settings, General, Global Permissions, Permission Preset, Request Review, Default, Auto, Turbo, Projects, Inherit Global, Customizations, Marketplace, Installed, MCP Servers, Add MCP Server, Proceed, Plan Review Policy, Always Ask, New Conversation) sont ceux de la documentation en anglais ; ils n'ont pas été vus à l'écran et peuvent différer dans une interface traduite.
- **Premier jet d'`AGENTS.md`** (section 4.1) : l'absence de commande `/init` est un constat sur la documentation ; la demande proposée n'a pas été essayée. La création d'un projet sur un dossier (section 3.3) n'a pas été relevée étape par étape.
- **Expériences « avant » et « après »** (sections 5.1 et 5.6) : non menées. Ce que l'agent fait d'une demande de lecture de `.env` sans règle, puis avec la règle, et le texte du refus, sont à observer.
- **Règles Deny** : seules `command(rm -rf)` et `write_file(.git/)` figurent dans les exemples de la documentation. `read_file(.env)`, `command(git push --force)`, `command(git push -f)`, `write_file(test/acceptance/)` et `command(flutter pub upgrade)` sont déduites de la syntaxe documentée. L'endroit exact où l'on saisit une règle et le libellé du bouton ne sont pas décrits.
- **Préréglage** : le choix de Request Review comme pendant le plus proche du mode manuel est à confirmer par l'enseignant. Ce que fait l'agent, sous ce préréglage, d'une commande du terminal qui lit `.env` n'a pas été observé. Le fait que l'agent écrive dans le dossier du projet sans demander, dans tous les préréglages, est repris de la documentation.
- **Hooks** (section 7.2) : la forme de `.agents/hooks.json` suit le schéma documenté ; la commande de formatage a été exécutée sur une entrée simulée au format documenté (un fichier `.dart` est reformaté, un fichier `.md` est ignoré, la commande répond `{}`), jamais dans Antigravity. La documentation ne dit ni le rôle du code de sortie d'un hook, ni ce qui se passe quand il échoue, ni si les hooks d'un dépôt demandent d'abord d'accorder sa confiance au dossier. Le hook de refus du dépôt-modèle n'a pas été vu refuser.
- **Skill** : l'emplacement `.agents/skills/` et l'appel par `/nom` viennent de la documentation ; le skill n'a pas été essayé. L'effet des lignes `disable-model-invocation` et `$ARGUMENTS` dans Antigravity n'est pas documenté, d'où le conseil de les retirer.
- **Sous-agent** : en-tête conforme à la documentation, non exécuté.
- **Plugins et MCP** : gestes repris de la documentation, aucune installation faite. Le fichier `.agents/mcp_config.json` du serveur Dart et Flutter est celui que la documentation de Flutter donne pour la ligne de commande `agy` ; sa prise en compte par l'application de bureau n'a pas été vérifiée.
- **Contexte** (section 11) : pour l'application, « New Conversation », `/compact` et le nombre de jetons des consignes chargées (section Customizations du projet) sont documentés ; les autres gestes ne le sont que pour `agy`.
- **Comptes et quotas** : le choix de l'outil, le compte à utiliser et les limites de l'offre gratuite d'Antigravity ne sont pas traités ici : à confirmer par l'enseignant.

Communs :

- **spec-kit** : commandes relevées dans le README et la documentation du projet le 19 novembre 2026, non exécutées (`uv` absent du poste ce jour-là). L'exemple du README utilise `--integration copilot` ; la valeur `claude` vient de la page des intégrations ; celle d'Antigravity n'a pas été relevée. La page de référence de la ligne de commande était inaccessible ce jour-là.
- **Cas Replit** : les faits viennent d'articles de presse (The Register, Fortune) qui reprennent les messages publics de Jason Lemkin et d'Amjad Masad, et de la fiche de l'AI Incident Database ; les messages d'origine n'ont pas été relus. Les nombres exacts d'enregistrements souvent cités (1 206 et 1 196) ne figurent pas dans les pages lues, d'où les ordres de grandeur. Aucune analyse technique indépendante n'a été consultée.
- **Versions** : état du 19 novembre 2026 pour Claude Code, du 29 novembre 2026 pour Antigravity. La séance ayant lieu avec la version installée sur les postes, tout extrait est à réessayer avant de s'y fier.

---

## Sources

Documentation officielle de Claude Code (consultée le 19 novembre 2026 ; page « How Claude remembers your project » relue le 29 novembre 2026 pour `AGENTS.md`) :

- Configure permissions : https://code.claude.com/docs/en/permissions
- Settings : https://code.claude.com/docs/en/settings
- Choose a permission mode : https://code.claude.com/docs/en/permission-modes
- How Claude remembers your project : https://code.claude.com/docs/en/memory
- Hooks : https://code.claude.com/docs/en/hooks et https://code.claude.com/docs/en/hooks-guide
- Skills : https://code.claude.com/docs/en/skills
- Subagents : https://code.claude.com/docs/en/sub-agents
- Plugins : https://code.claude.com/docs/en/plugins/overview et https://code.claude.com/docs/en/plugins/install
- MCP : https://code.claude.com/docs/en/mcp
- Commands : https://code.claude.com/docs/en/commands
- Best practices : https://code.claude.com/docs/en/best-practices
- Sandboxing : https://code.claude.com/docs/en/sandboxing
- VS Code : https://code.claude.com/docs/en/vs-code
- Errors : https://code.claude.com/docs/en/errors
- Changelog : https://code.claude.com/docs/en/changelog

Documentation officielle d'Antigravity (consultée le 29 novembre 2026) :

- Rules : https://antigravity.google/docs/rules
- Agent permissions : https://antigravity.google/docs/permissions
- Agent settings : https://antigravity.google/docs/agent-settings
- Terminal sandbox : https://antigravity.google/docs/sandbox
- Plan : https://antigravity.google/docs/plan
- Implementation plan : https://antigravity.google/docs/implementation-plan
- Artifact review : https://antigravity.google/docs/artifact-review
- Hooks : https://antigravity.google/docs/hooks
- Agent skills : https://antigravity.google/docs/skills
- Custom subagents : https://antigravity.google/docs/subagents
- Plugins : https://antigravity.google/docs/plugins
- MCP : https://antigravity.google/docs/mcp
- Customization discovery : https://antigravity.google/docs/customization-discovery
- Projects : https://antigravity.google/docs/projects
- Slash commands : https://antigravity.google/docs/slash-commands
- Context and tokens : https://antigravity.google/docs/learn/context-and-tokens
- Modes de la ligne de commande : https://antigravity.google/docs/cli/modes

Cas Replit :

- The Register, 21 juillet 2025 : https://www.theregister.com/2025/07/21/replit_saastr_vibe_coding_incident/
- Fortune, 23 juillet 2025 : https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/
- AI Incident Database, incident n° 1152 : https://incidentdatabase.ai/cite/1152/

Autres :

- spec-kit (GitHub) : https://github.com/github/spec-kit et https://github.github.io/spec-kit/installation.html
- Outils Dart et Flutter pour les agents (serveur MCP, plugins) : https://docs.flutter.dev/ai/mcp-server, adresse qui renvoyait le 29 novembre 2026 vers https://docs.flutter.dev/ai/get-started
- Böckeler, « Harness Engineering for Coding Agent Users » : https://martinfowler.com/articles/harness-engineering.html

Sources locales : `cours/programme-detaille.md` (séance 2, blocs 6 et 7 ; sections 7 et 8), `cours/supports/day-1/06-outils-developpement-agentique.md`. Vérifications locales (dossier jetable, 19 novembre 2026) : `jq` pour la validité des extraits JSON ; `claude -p` (version 2.1.325, modèle `haiku`) pour les sept règles de refus, l'expérience avant et après, et le skill ; `dart format` (Dart 3.14.0) pour la commande du hook. Vérifications locales du 29 novembre 2026 : `claude -p` (version 2.1.332, modèle `haiku`) pour la lecture d'`AGENTS.md` avec et sans `CLAUDE.md` ; `jq` et `dart format` pour les extraits JSON et la commande du hook au format d'Antigravity, sur une entrée simulée.
