# Chapitre 6 · Utiliser les outils de développement agentique : harnais, contexte, permissions et jetons

*Séance 1 « Comprendre et s'équiper » · Master ITI, Nantes Université, 2026-2027. Chapitre à lire avant ou après la séance. État des outils vérifié le 7 octobre 2026 pour Claude Code (documentation officielle ; version 2.1.292 sur le poste de rédaction) et le 29 novembre 2026 pour Antigravity (documentation officielle `antigravity.google/docs` : application 2.36.0, ligne de commande `agy` 1.5.16 ; aucun essai sur poste, voir « Points non vérifiés »).*

## Ce que vous allez retenir

- Un **agent de code** est un modèle de langage entouré d'un **harnais** : des outils (lire, modifier, exécuter), une gestion de la mémoire de travail et des règles d'accès. Le cours prend en charge deux harnais : **Claude Code** (dans VS Code ou le terminal, avec Claude Desktop, son interface graphique qui utilise le même moteur) et **Antigravity** (Google). Les notions sont les mêmes ; seuls les gestes et les fichiers changent.
- L'agent travaille en **boucle** : rassembler du contexte, agir, vérifier, recommencer. Vous pouvez l'interrompre à tout moment, et c'est à vous de lui donner un moyen de vérifier (un test, une compilation).
- Le **contexte** (tout ce que le modèle a sous les yeux) est limité et payant. Plus il grossit, plus le travail coûte cher et, selon la documentation officielle, plus la qualité baisse. La plupart des bonnes pratiques découlent de cette contrainte.
- Un **fichier d'instructions** est lu à chaque session. Dans ce cours, la source unique est **`AGENTS.md`** : Claude Code le lit grâce à un `CLAUDE.md` qui l'importe, Antigravity le lit tel quel. Il doit être court, concret et vérifiable. Une consigne écrite dedans reste **une demande**, pas une garantie.
- Ce qui doit être garanti se configure : les **permissions** et les **hooks** sont appliqués par l'outil, pas par le modèle. Claude Code range ses refus dans un fichier du dépôt ; Antigravity règle ses permissions par poste et, pour les refus, seul son fichier de hooks se versionne.
- **MCP**, **skills**, **sous-agents** et **hooks** ont chacun un coût de contexte et un usage propres. Économiser des jetons, c'est : bon modèle et bon effort, contexte vidé entre deux tâches, travail découpé, demandes cadrées, **cache de prompt** respecté.
- Côté sécurité : aucun secret ni donnée personnelle dans une conversation ou un dépôt, méfiance envers tout contenu externe (injection de prompt), confirmation manuelle tant que le harnais n'est pas en place.

---

## 1. Pourquoi ce chapitre

Vous allez construire un logiciel avec un agent de code. Sans méthode, il est coûteux, imprévisible et parfois dangereux ; avec méthode, c'est un collaborateur rapide dont vous contrôlez le travail. La différence tient rarement au talent du modèle : elle tient à ce que vous mettez autour (instructions, droits, tests) et à la gestion de sa mémoire de travail.

Chaque notion est introduite par une analogie. Les commandes ont été relues dans la documentation officielle (voir « Sources ») et le code d'exemple exécuté quand l'outil existait sur le poste de rédaction (voir « Points non vérifiés »). Les noms de modèles, modes par défaut et limites changent vite : le chapitre indique les versions concernées. Vérifiez la version de votre outil (`claude --version` ; pour Antigravity, l'emplacement où l'application affiche sa version n'est pas documenté : notez la version de l'installeur que vous avez téléchargé) et relisez la documentation quand l'outil se comporte autrement.

Dans la suite, « l'agent » désigne l'un ou l'autre outil. Un outil n'est nommé que là où le geste diffère : un tableau « Geste | Claude Code | Antigravity » pour un geste court, deux blocs « Avec Claude Code » puis « Avec Antigravity » pour un geste long.

> **À retenir.** Un agent, c'est un modèle plus un harnais. Vous ne choisissez pas seulement un modèle « intelligent » : vous concevez l'environnement dans lequel il travaille bien.

---

## 2. Les deux outils du cours : Claude Code et Antigravity

**Avec Claude Code.** Selon la documentation, Claude Code est « un assistant agentique qui s'exécute dans votre terminal ». On y accède par le terminal (la fenêtre où l'on tape des commandes ; vous lancerez `claude` dans le dossier de votre projet), l'application de bureau, des extensions d'éditeurs dont VS Code, un site web ou des pipelines d'intégration continue ; la boucle est la même partout.

L'application **Claude Desktop** a trois onglets (Chat, Cowork, **Code**) ; seul le dernier nous concerne. Selon la documentation, elle « exécute le même moteur » que la ligne de commande, et les deux peuvent tourner en même temps sur le même projet. Ils partagent leur configuration et la mémoire de projet via les `CLAUDE.md`, et Desktop lit les mêmes fichiers de réglages que la ligne de commande. Choix : Desktop pour gérer des sessions parallèles ou relire visuellement les modifications ; ligne de commande pour les scripts (le mode non interactif `claude -p` n'existe pas dans Desktop). Desktop existe pour macOS, Windows et, **en bêta**, Linux (`.deb`). L'accès (compte ou crédit nominatif, plafond de dépense) est fourni par l'enseignant : ne le partagez jamais.

**Avec Antigravity.** Antigravity (Google) est une application de bureau, téléchargée depuis `antigravity.google`, d'où l'on lance, suit et relit le travail d'agents de code (la documentation la nomme « Antigravity App ») : on confie une tâche à l'agent dans une **conversation**, il lit, modifie et exécute dans le dossier du projet, et produit des **artefacts** (par exemple un plan d'implémentation) que l'on relit et commente avant de le laisser continuer. La documentation ne dit pas que cette application contient un éditeur de code : vous gardez VS Code pour lire ou modifier un fichier vous-même. C'est cette application qu'il faut installer. L'éditeur autonome « Antigravity IDE » est facultatif si vous avez déjà un éditeur comme VS Code ; ce cours ne le décrit pas. Une ligne de commande, `agy`, existe aussi ; ce cours utilise l'application et ne cite `agy` que là où elle a l'équivalent exact d'une commande `claude`. `agy` est facultatif : si vous travaillez dans l'application, ignorez les mentions de `agy`. Selon la documentation, l'application existe pour macOS 13 ou plus, Windows 10 et 11, et Linux (glibc 2.28 ou plus). Elle demande un **compte Google personnel** : 18 ans au moins, France prise en charge ; un compte géré par une organisation (par exemple un compte d'établissement) n'est pas un compte personnel. L'offre gratuite a un quota hebdomadaire dont la documentation ne donne pas le chiffre (section 11.1). Le compte et l'offre à utiliser pour le cours : à confirmer par l'enseignant.

| | Claude Code | Antigravity |
|---|---|---|
| Interface graphique | Claude Desktop (onglet Code), extension VS Code | application Antigravity |
| Ligne de commande | `claude` | `agy` |
| Fichier d'instructions lu | `CLAUDE.md`, qui importe `AGENTS.md` | `AGENTS.md` |
| Dossier de configuration du dépôt | `.claude/` | `.agents/` |
| Compte | accès fourni par l'enseignant | compte Google personnel |

---

## 3. La boucle agentique et le harnais

### 3.1 La boucle

La documentation de Claude Code décrit trois phases qui se mélangent : **rassembler du contexte**, **agir**, **vérifier**. Pour « corrige les tests qui échouent », l'agent lance les tests, lit les erreurs, cherche et lit les fichiers, les modifie, relance les tests ; chaque résultat oriente l'étape suivante. Deux composants font tourner la boucle : les **modèles**, qui raisonnent, et les **outils**, qui agissent (fichiers, recherche, exécution de commandes, web, et intelligence du code via un plugin). *Source : « How Claude Code works ».* Antigravity suit la même boucle ; ses outils portent d'autres noms (`view_file` pour lire, `write_to_file` et `replace_file_content` pour écrire, `run_command` pour exécuter, d'après la page « Hooks »).

Vous faites partie de la boucle. Dans Claude Code, `Échap` arrête l'agent, et vous pouvez taper une correction sans l'arrêter ; avant chaque modification de fichier, il enregistre un instantané : deux appuis sur `Échap` (ou `/rewind`) font revenir en arrière. Dans Antigravity, `agy` a aussi `/rewind` (alias `/undo`) ; ni le geste d'arrêt ni le retour arrière dans l'application ne sont décrits dans les pages lues. Ces points de contrôle ne couvrent ni les systèmes distants ni les changements faits par commande, et ne remplacent pas git.

### 3.2 Le harnais (harness engineering)

La documentation de Claude Code emploie le terme : la couche qui fournit les outils et gère le contexte vu par le modèle est « le harnais agentique ». Birgitta Böckeler (Thoughtworks, 2 avril 2026, « Harness Engineering for Coding Agent Users ») le définit comme « tout ce qui, dans un agent d'IA, n'est pas le modèle » et distingue :

- les **guides** (contrôles en amont, *feedforward*), qui orientent l'agent avant qu'il agisse : fichier d'instructions, spécifications, conventions ;
- les **capteurs** (contrôles en aval, *feedback*), qui lui permettent de se corriger : tests, analyseurs de code, intégration continue, relecture.

Les contrôles **calculatoires** (déterministes, rapides : tests, linters) s'opposent aux contrôles **inférentiels** (jugement d'une IA : plus lents, plus chers, probabilistes). Elle écrit : « un bon harnais ne cherche pas forcément à supprimer toute intervention humaine, mais à la diriger là où elle compte le plus ». Ryan Lopopolo (OpenAI, 11 février 2026), dont la formule « Humans steer, agents execute » guide ce cours, est l'autre source souvent citée (page non relue, voir « Points non vérifiés »). Une étude de 2026 (Galster et coauteurs, 2 853 dépôts GitHub) recense **huit mécanismes de configuration** des agents de code : les **fichiers de contexte** dominent et sont souvent le seul mécanisme, `AGENTS.md` émerge comme standard, peu de dépôts utilisent skills ou sous-agents. Commencez donc par un bon fichier de contexte.

Pour ce cours : les **guides** sont `AGENTS.md` (importé par `CLAUDE.md`), règles et skills ; les **capteurs** sont les tests, `dart analyze` et l'intégration continue ; le **cadre** est fait de permissions et de bac à sable ; les **automatismes** sont les hooks ; les **extensions** sont les serveurs MCP et plugins. Les deux outils ont chacun de ces mécanismes, sous des noms et dans des fichiers différents (sections 6 à 8).

> **À retenir.** Le harnais avant l'autonomie : tant que tests, règles et permissions ne sont pas en place, pas d'agent sans supervision, et surtout pas plusieurs agents en parallèle.

---

## 4. Choisir son modèle : taille, coût, latence, raisonnement

Choisir un modèle, c'est arbitrer entre la **capacité**, le **coût** (prix par jeton), la **latence** (temps d'attente) et le **raisonnement** (temps de réflexion avant de répondre). En général, plus un modèle est gros, plus il est capable, cher et lent ; un petit modèle est rapide et économique mais se perd plus vite sur une tâche complexe (distinction SLM et LLM vue en séance). La documentation de Claude Code résume : Sonnet traite bien la plupart des tâches de code et coûte moins cher qu'Opus, que l'on réserve aux décisions d'architecture complexes. Le raisonnement vaut pour tout outil : un modèle léger pour le mécanique, un modèle plus capable pour ce qui demande du jugement.

### 4.1 Les alias de Claude Code et le sélecteur d'Antigravity

**Avec Claude Code.** Correspondance publiée au 7 octobre 2026 (connexion directe à l'API d'Anthropic) : `opus` = Opus 5.5 ; `sonnet` = Sonnet 5.5 ; `haiku` = Haiku 3.5 d'après la page consultée (le plus léger, pour les tâches simples) ; `fable` = Claude Fable 5.1 ; `best` = `fable` si disponible, sinon `opus` ; `opusplan` = Opus en mode plan, Sonnet pour l'exécution ; `sonnet[1m]` et `opus[1m]` = fenêtre d'un million de jetons ; `default` = retour au défaut du compte. *Source : « Model configuration ».*

La correspondance **dépend du fournisseur** (sur Microsoft Foundry, `sonnet` désigne encore Sonnet 4.5). Le défaut est Opus 5.5 pour Pro, Max, Team, Enterprise et l'API. Les modèles **Fable** ne sont le défaut d'aucune offre (`/model fable` pour les choisir) ; la documentation les juge adaptés aux « tâches plus grandes qu'une seule séance » et précise que leur usage peut être facturé en crédits d'usage. Pour changer de modèle : `/model` en session (`Entrée` enregistre le défaut, `s` ne change que la session), `claude --model sonnet`, la variable `ANTHROPIC_MODEL`, ou `"model"` dans `~/.claude/settings.json`.

**Avec Antigravity.** Le modèle se choisit dans le **sélecteur de modèle** placé sous la zone de saisie de la conversation (page « Models ») ; dans `agy`, `/model` ou `agy --model`, comme dans Claude Code. Ce chapitre ne liste pas les modèles proposés : la liste change souvent. Lisez-la dans le sélecteur le jour où vous travaillez, et appliquez le même raisonnement (taille, coût, latence) au modèle le plus léger et au plus capable qu'il propose.

### 4.2 Le niveau d'effort

La réflexion se règle par un **niveau d'effort**. Selon la documentation de Claude Code, la réflexion est facturée comme du texte produit et peut atteindre des dizaines de milliers de jetons par requête ; baisser l'effort est le levier le plus direct.

| Geste | Claude Code | Antigravity |
|---|---|---|
| Nom du réglage | niveau d'effort | niveau de réflexion (*thinking level*) |
| Valeurs | `low`, `medium`, `high`, `xhigh`, `max` (sans `xhigh` pour Opus 4.6 et Sonnet 4.6) | `Low`, `Medium`, `High`, et `Extra` sur les modèles qui le permettent |
| Défaut | `medium` pour Opus 5.5 et Sonnet 5.5, `high` pour la plupart des autres | `Medium` pour la plupart des modèles |
| Changer | `/effort high` ou `claude --effort` | avec le modèle, dans l'application (emplacement exact non décrit) ; `/effort` ou `--effort` dans `agy` |

Selon la documentation de Claude Code : `low` pour échanges rapides et ébauches ; `medium` pour l'ingénierie quotidienne à périmètre clair ; `high` quand la vérification compte ; `xhigh` et `max` pour les problèmes difficiles. Sur Opus 5.5, Sonnet 5.5 et les Fable, on ne peut pas désactiver la réflexion. La documentation d'Antigravity ne dit pas comment la réflexion est décomptée de son quota.

### 4.3 Règle pratique pour ce cours

Avec Claude Code : `sonnet` en effort `medium` par défaut ; `opus` ou effort `high` pour une décision d'architecture, une panne obscure ou une relecture critique ; `haiku` en effort `low` pour les tâches mécaniques. Avec Antigravity : le même arbitrage, niveau `Medium` par défaut, `High` pour une décision d'architecture ou une relecture critique, `Low` et un modèle plus léger pour les tâches mécaniques. Choisissez **au début** de la session : dans Claude Code, changer en route a un coût caché (11.3). C'est une recommandation pédagogique tirée des conseils officiels, pas une prescription des éditeurs.

> **À retenir.** Pas de « meilleur modèle » dans l'absolu : le modèle adapté à la tâche, au budget et au délai. Noms et prix changent chaque trimestre.

---

## 5. La fenêtre de contexte et sa gestion

### 5.1 Une mémoire de travail limitée

Le modèle ne retient rien d'une requête à l'autre. À chaque message, l'agent renvoie **tout** ce qui est utile : instructions système, fichiers d'instructions, historique, fichiers lus, résultats de commandes. C'est la **fenêtre de contexte**. Analogie : un bureau dont la surface est limitée ; plus il y a de papiers, plus il est dur de retrouver le bon. Selon la documentation de Claude Code, Sonnet 5.5, les modèles Fable et les Opus récents ont une fenêtre d'un million de jetons, d'autres environ 200 000 ; la page « Models » d'Antigravity donne une fenêtre par modèle (jusqu'à 512 000 jetons pour l'un d'eux au 29 novembre 2026). Un **jeton** est un fragment de mot (un mot courant en vaut un ou deux, ordre de grandeur).

La page « Best practices » de Claude Code pose le principe : la fenêtre « se remplit vite, et les performances se dégradent à mesure qu'elle se remplit » ; c'est « la ressource la plus importante à gérer ». L'agent peut oublier des consignes anciennes et se tromper davantage (*context rot*). Les supports de l'enseignant l'illustrent par des recherches de 2025 non relues ici.

Au lancement, Claude Code place dans le contexte : l'instruction système, des extraits de la mémoire automatique (6.5), l'environnement (dossier, système, état de git), les **noms** des serveurs MCP, les descriptions d'une ligne des skills et vos `CLAUDE.md` (donc `AGENTS.md`, qu'ils importent). Pour vos mesures, tapez `/context` (la simulation « Explore the context window » n'utilise que des chiffres représentatifs). Antigravity y place `AGENTS.md`, le contenu complet des règles `always_on` et le chemin et la description des règles `model_decision` (page « Rules », section 6.3) ; `/context` ouvre un panneau de consommation dans `agy` ; dans l'application, aucun indicateur de la conversation n'est décrit, mais le nombre de jetons des consignes chargées se lit par projet (6.1).

### 5.2 Les commandes

| Geste | Claude Code | Antigravity |
|---|---|---|
| Repartir d'une conversation vide, en changeant de tâche | `/clear` (l'ancienne reste accessible via `/resume`) | « New Conversation » dans l'application ; `/clear` (alias `/new`) dans `agy` |
| Résumer la conversation | `/compact [consigne]`, par exemple `/compact concentrez-vous sur la correction du bogue` | `/compact [consigne]`, dans l'application comme dans `agy` ; aussi une compaction automatique près de la limite |
| Voir la consommation du contexte | `/context` | `/context` dans `agy` ; pas d'indicateur documenté dans l'application |
| Régler le seuil de compaction automatique | `/autocompact 500k` | pas de réglage documenté |
| Revenir à un point antérieur | `/rewind` (conversation ou code, ou résumé à partir d'un message) | `/rewind` (alias `/undo`) dans `agy` ; non décrit pour l'application |
| Reprendre une session | `/resume` ou `claude --continue` | `/resume` dans `agy` ; non décrit pour l'application |

*Sources : « Commands » et « Best practices » (Claude Code) ; « Compact », « Conversations » et « CLI reference » (Antigravity).*

Quand le contexte approche de la limite, Claude Code efface d'abord les anciennes sorties d'outils, puis résume : vos demandes et les extraits de code importants sont conservés, mais « des instructions détaillées données tôt peuvent être perdues ». **Ce qui doit survivre s'écrit dans un fichier.** Après `/compact`, selon la documentation : le `CLAUDE.md` racine et la mémoire automatique sont relus depuis le disque ; les `CLAUDE.md` de sous-dossiers et les règles à `paths:` se rechargent à la demande ; jusqu'à cinq fichiers récents sont relus ; les skills invoqués sont réinjectés (plafond de 5 000 jetons par skill, 25 000 au total) ; une instruction donnée **seulement en conversation** est résumée, donc possiblement perdue. La documentation d'Antigravity ne détaille pas ce qui est relu après une compaction : la même prudence s'impose. Dans les deux outils, le texte qui suit `/compact` oriente le résumé (tableau ci-dessus). Claude Code accepte en plus une consigne permanente, dans une section du fichier d'instructions (exemple de « Manage costs ») ; cette section étant propre à Claude Code, elle va dans `CLAUDE.md`, après la ligne `@AGENTS.md` (6.3), et n'a pas d'équivalent documenté dans Antigravity :

```markdown
# Compact instructions

When you are using compact, please focus on test output and code changes
```

### 5.3 Seuils et rituels : officiel ou convention ?

Le talk de l'enseignant recommande de compacter vers **60 %** de remplissage et de ne jamais dépasser 80 %. C'est un **consensus de praticiens**, pas une règle des éditeurs : la documentation de Claude Code dit seulement que le seuil automatique dépend du modèle (environ 967 000 jetons pour une fenêtre native d'un million, plus bas pour les autres) et se règle avec `/autocompact` ; celle d'Antigravity ne donne pas de seuil. Deux rituels restent utiles dans les deux outils : **une session, une tâche** (nouvelle conversation entre deux tâches, recommandé par « Best practices ») ; **documenter puis vider** (supports de l'enseignant) : l'agent écrit plan et progression dans un fichier, vous videz le contexte, une session neuve reprend depuis le fichier. Variante de la documentation de Claude Code : demander à l'agent de vous interroger, d'écrire `SPEC.md`, puis ouvrir une session neuve.

### 5.4 Sous-agents : isoler les lectures volumineuses

Un **sous-agent** travaille dans **sa propre fenêtre de contexte** et ne renvoie qu'un résumé. Analogie : un stagiaire lit trente documents et rapporte une note d'une page ; votre bureau reste dégagé (configuration en 8.4).

> **À retenir.** Trois leviers quand le contexte est la contrainte : le vider (nouvelle conversation), le résumer (`/compact`), en déporter une partie dans un sous-agent.

---

## 6. Les fichiers de contexte

### 6.1 AGENTS.md, source unique, lu par les deux outils

Le **fichier d'instructions** est un fichier **Markdown** (format où `#` marque un titre et `-` une puce) lu au début de chaque session. Dans ce cours, la source unique est **`AGENTS.md`**, à la racine du dépôt : Claude Code le lit parce que le `CLAUDE.md` du dépôt l'importe (6.3) ; Antigravity le lit nativement. Vous n'écrivez donc vos règles qu'à un seul endroit.

Ce fichier reste du **contexte**. La documentation de Claude Code précise que `CLAUDE.md` est livré au modèle **comme un message**, après l'instruction système, et traité « comme du contexte, pas comme une configuration imposée » ; celle d'Antigravity décrit ses règles comme du texte injecté dans le contexte de l'agent. Pour imposer ou interdire de façon sûre, utilisez une permission ou un hook (7 et 8.3).

| Geste | Claude Code | Antigravity |
|---|---|---|
| Fichiers lus pour le projet | `./CLAUDE.md` ou `./.claude/CLAUDE.md`, partagés via git ; `./CLAUDE.local.md`, personnel, à mettre dans `.gitignore` | `AGENTS.md` ou `GEMINI.md`, à la racine ou dans `.agents/`, plus `.agents/rules/*.md` |
| Portée | dossier courant et parents **concaténés**, sous-dossiers chargés **à la demande** | dossier de lancement et parents jusqu'à la racine du dépôt ; les sous-dossiers ne sont pas chargés ; tout est **cumulé**, sans priorité |
| Fichiers personnels | `~/.claude/CLAUDE.md` ; organisation : `/etc/claude-code/CLAUDE.md` (Linux), `/Library/Application Support/ClaudeCode/CLAUDE.md` (macOS) | `~/.gemini/AGENTS.md` ou `~/.gemini/GEMINI.md`, règles dans `~/.gemini/config/rules/` |
| Voir ce qui est chargé | `/context` (liste « Memory files ») ou `/memory` | vue d'ensemble : page « Customizations » de la barre latérale, onglet « Installed », section « Skills & Rules » ; par projet : Settings, puis le projet sous Projects, section « Customizations » (nombre de jetons, listes Skills, Rules, Plugins, Custom Agents) |
| Premier jet | `/init` génère un `CLAUDE.md` ; s'il existe déjà, elle propose des améliorations | pas de `/init` documenté ; `/learn` propose, après relecture, des règles ou des skills tirés d'une session |

*Sources : « How Claude remembers your project » (Claude Code) ; « Rules » et « Learn » (Antigravity).*

Avec `/init`, déplacez ensuite le contenu produit dans `AGENTS.md` et ne gardez dans `CLAUDE.md` que l'import (6.3).

### 6.2 Écrire de bonnes instructions

La documentation de Claude Code recommande **moins de 200 lignes** par fichier (au-delà : plus de contexte, moins d'application des règles ; un fichier de plus de 4 Mio n'est pas chargé), des consignes **vérifiables** (« utiliser 2 espaces d'indentation » plutôt que « formater correctement »), l'absence de **contradictions**, et cette question pour chaque ligne : « si je la supprime, l'agent fera-t-il des erreurs ? ». Antigravity tronque chaque fichier à **24 000 octets** et réserve un budget de 20 000 jetons aux règles toujours actives ; au-delà, les plus gros fichiers sont réduits à un renvoi (page « Rules »). La limite de 200 lignes, en pratique plus stricte, sert pour les deux.

À inclure : commandes que l'agent ne peut pas deviner, règles différentes des usages courants, commandes de test, décisions d'architecture propres au projet, pièges de l'environnement. À exclure : ce qu'il découvre en lisant le code, conventions standard du langage, documentation d'API détaillée (mettre un lien), informations changeantes, évidences (« écris du code propre »). *Source : « Best practices for Claude Code ».*

Exemple d'`AGENTS.md` pour un projet Flutter du cours, **fictif et rédigé pour ce chapitre** (un fichier d'instructions ne s'exécute pas ; sa valeur se juge à l'usage) :

```markdown
# Projet Thèmes (Flutter)

## Commandes
- Tests : `flutter test`
- Analyse statique : `dart analyze` (aucun avertissement toléré)

## Règles
- Écrire d'abord un test qui échoue, puis le code minimal pour le faire passer.
- Trois couches par fonctionnalité : `domain/`, `data/`, `presentation/`.
  `domain/` n'importe jamais `data/` ni `presentation/`.
- Jamais de donnée personnelle réelle dans le code, les tests ou les captures.
- Jamais de clé ni de mot de passe dans le dépôt.

## Avant de dire « c'est terminé »
Lancer `flutter test` et `dart analyze`, et coller le résultat.
```

### 6.3 L'import par CLAUDE.md, les règles et les autres outils

`AGENTS.md` est un fichier d'instructions au format ouvert, lisible par plusieurs outils. Selon le talk de l'enseignant, il a été initié par OpenAI en août 2025 puis confié à l'*Agentic AI Foundation* de la Linux Foundation en décembre 2025 (historique non revérifié).

Point qui a **changé** depuis ces supports (avril 2026) : ils indiquaient que Claude Code ne lisait pas `AGENTS.md`. La documentation actuelle dit que, **depuis la version 2.1.277**, il peut le lire comme instructions de projet. Par défaut, un `AGENTS.md` sans aucun `CLAUDE.md` (ni `CLAUDE.local.md`) dans le dossier courant ou au-dessus est lu ; dès qu'un `CLAUDE.md` existe, seuls les `CLAUDE.md` sont lus, sauf s'il importe `AGENTS.md`.

Le réglage « Project instructions » (`/config`) permet par exemple de lire les deux. La méthode d'**import** reste valable et c'est la convention de ce cours, comme du dépôt de l'enseignant : un `CLAUDE.md` dont la première ligne est `@AGENTS.md`, suivie au besoin de lignes propres à Claude Code (par exemple la section « Compact instructions » de 5.2). Syntaxe `@chemin/fichier`, relatif au fichier qui importe, quatre niveaux de profondeur au maximum. Un import **ne réduit pas** le coût en contexte : les fichiers importés sont chargés au lancement. L'import a un avantage sur le réglage : il ne dépend pas de la configuration de chaque poste.

```markdown
@AGENTS.md
```

Le dépôt n'a **pas de `GEMINI.md`** : Antigravity lit aussi ce fichier et cumule tout ce qu'il trouve, sans priorité ; un `GEMINI.md` qui reprendrait `AGENTS.md` ferait lire deux fois les mêmes règles. (Le dépôt de l'enseignant décrit en 6.4 en a un, écrit pour l'outil Gemini CLI.)

**Règles limitées à certains fichiers.** Les deux outils savent charger une règle seulement quand certains fichiers sont en jeu, mais sans format commun : `.claude/rules/*.md` avec un en-tête `paths:` pour Claude Code, `.agents/rules/*.md` avec un en-tête YAML pour Antigravity. Dans Antigravity, cet en-tête est obligatoire et sa clé `trigger` prend l'une de quatre valeurs (page « Rules ») :

| `trigger` | Ce que reçoit l'agent |
|---|---|
| `always_on` | le contenu complet, à chaque tour |
| `model_decision` | le chemin et la description (`description`) ; l'agent lit le fichier s'il le juge utile |
| `glob` | le contenu, quand des fichiers correspondant à `globs` sont touchés |
| `manual` | rien, sauf mention explicite du fichier par `@` (non pris en charge par `agy`) |

Une valeur mal écrite (`alwaysOn` au lieu de `always_on`) fait ignorer la règle **sans message**. Exemple, non essayé, d'une règle Antigravity réservée aux tests :

```markdown
---
trigger: glob
globs: test/**
description: Règles pour les fichiers de test
---
- Ne jamais supprimer, désactiver ni affaiblir un test.
```

Tant que `AGENTS.md` reste court, gardez-y tout : une règle limitée à des chemins devrait sinon s'écrire deux fois, une par outil.

| Outil | Fichier | Particularité (source) |
|---|---|---|
| Claude Code | `CLAUDE.md` (qui importe `AGENTS.md`), `.claude/rules/*.md` | règles limitables à des chemins (en-tête `paths:`) |
| Antigravity | `AGENTS.md` ou `GEMINI.md` (racine ou `.agents/`), `.agents/rules/*.md` | en-tête obligatoire, clé `trigger` (`always_on`, `model_decision`, `glob`, `manual`) ; 24 000 octets par fichier ; tout est cumulé |
| Cursor | `.cursor/rules/*.mdc` | en-tête `description`, `globs`, `alwaysApply` ; quatre modes (toujours, selon pertinence, fichiers précis, manuel) ; moins de 500 lignes par règle ; `AGENTS.md` accepté |
| GitHub Copilot | `.github/copilot-instructions.md`, `.github/instructions/*.instructions.md` (clé `applyTo`) | peut aussi utiliser `AGENTS.md`, `CLAUDE.md` ou `GEMINI.md` |
| Gemini CLI | `GEMINI.md` | dans le dépôt de l'enseignant, importe `AGENTS.md` |

### 6.4 Un cas réel : le dépôt de l'enseignant

Le dépôt `devoxx-2026` (talk Devoxx France, 23 avril 2026) organise ces fichiers en couches : `AGENTS.md` (racine, 210 lignes : architecture, interdits, cycle test d'abord) ; `CLAUDE.md` (racine, 36 lignes : `@AGENTS.md`, commandes de référence, directives de session) ; `frontend/CLAUDE.md` et `backend/CLAUDE.md` (complètent `AGENTS.md`, chargés à la demande) ; `.cursor/rules/*.mdc` (dont `context-hygiene.mdc`, toujours active) ; `.github/copilot-instructions.md` et `GEMINI.md` (résumés renvoyant vers `AGENTS.md`). *Source : dépôt de l'enseignant, lu localement.*

Principe : **une source unique de vérité** (`AGENTS.md`) importée ailleurs, les sous-dossiers la complétant sans la dupliquer ; comme en logiciel, on n'écrit pas la même chose à deux endroits. Ce `AGENTS.md` dépasse un peu les 200 lignes recommandées (démonstration détaillée). `context-hygiene.mdc` condense de bons réflexes : une session, une tâche, une couche ; ne lire que les fichiers nécessaires ; recherche ciblée plutôt que lecture de toute l'arborescence. Ses signaux d'alerte (plus de dix fichiers lus sans produire de code, correction répétée) sont des choix de l'enseignant, pas des valeurs officielles. Le dépôt-modèle du cours applique le même principe, sans `GEMINI.md` (6.3).

### 6.5 La mémoire automatique

**Avec Claude Code.** L'agent peut aussi **prendre des notes lui-même** (activé par défaut en session locale), dans `~/.claude/projects/<projet>/memory/`. L'index `MEMORY.md` est chargé au démarrage dans la limite de **200 lignes ou 25 Ko** ; les autres notes sont lues à la demande ; tout se modifie avec `/memory`.

**Avec Antigravity.** Pas de mémoire automatique décrite dans les pages lues le 29 novembre 2026. La commande `/learn` propose de transformer les leçons d'une session en règles ou en skills ; rien n'est écrit avant que vous ayez relu la proposition, et le résultat est un fichier que vous pouvez versionner.

Dans les deux cas, ce qui reste sur la machine ne sert qu'à vous : si une correction vaut pour toute l'équipe, faites-la migrer dans `AGENTS.md`.

### 6.6 Les fichiers aident-ils vraiment ?

Deux articles de 2026 donnent des résultats opposés. Lulla et coauteurs (arXiv:2601.20404, 10 dépôts, 124 demandes de fusion, agents Codex et Claude Code) associent la présence d'un `AGENTS.md` à une baisse de **28,64 %** du temps d'exécution médian et de **16,58 %** des jetons de sortie, à achèvement comparable. Gloaguen et coauteurs (arXiv:2602.11988, ETH Zurich, tests de type SWE-bench) trouvent que les fichiers de contexte « n'améliorent pas en général » la réussite et augmentent le coût d'inférence « de plus de 20 % en moyenne ». Les supports de l'enseignant y lisent que le contexte aide surtout quand le modèle ne connaît pas le code : **hypothèse plausible, non démontrée** par ces articles. Retenez la recommandation des seconds auteurs : toute amélioration doit être **évaluée** avant d'être généralisée.

> **À retenir.** Un fichier de contexte est un investissement, pas un talisman : court, concret, relu. Chaque ligne qui n'empêche aucune erreur coûte du contexte pour rien.

---

## 7. Consignes, droits et modes de permission

### 7.1 Formuler une demande

La page « Best practices » de Claude Code se résume en trois habitudes : **donner un moyen de vérifier** (tests, compilation, capture ; sinon vous devenez la boucle de vérification) ; **explorer, planifier, puis coder** (mode plan ; si vous pouvez décrire la modification en une phrase, sautez le plan) ; **être précis**. Plutôt que « corrige le bogue de connexion », écrivez « la connexion échoue après expiration de la session ; regarde `src/auth/`, surtout le renouvellement du jeton ; écris d'abord un test qui reproduit le problème, puis corrige » (adapté de la documentation). Pour une fonctionnalité plus grosse, demandez à l'agent de **vous interroger** puis d'écrire `SPEC.md` : c'est le développement piloté par la spécification vu en séance.

Le plan se demande différemment selon l'outil :

| Geste | Claude Code | Antigravity |
|---|---|---|
| Demander un plan avant tout changement | `/plan`, `Maj+Tab` jusqu'à `plan mode on`, ou `claude --permission-mode plan` | `/plan <objectif>` ; dans `agy`, `Maj+Tab` jusqu'au mode `plan`, ou `agy --mode=plan` |
| Relire et corriger le plan | répondre dans la conversation avant d'approuver | l'agent produit un artefact « Implementation Plan » : commentaires en ligne sur le texte ou sur une étape |
| Approuver | accepter le plan proposé | bouton « Proceed » sur la carte du plan |
| Régler la relecture des plans | pas de réglage équivalent | « Plan Review Policy » (Settings > General) : « Always Ask » ou « Always Proceed » ; même avec « Always Proceed », un `/plan` attend votre accord |

*Sources : « Choose a permission mode » (Claude Code) ; « Plan », « Implementation Plan » et « Artifact Review » (Antigravity).*

### 7.2 Les règles de permission

Les **permissions** décident de ce que l'agent peut faire sans vous demander. Les deux outils ont trois listes : **allow** (autoriser), **ask** (toujours demander), **deny** (refuser), et le même ordre de priorité : **deny, puis ask, puis allow**. Ce qui change : la syntaxe des règles, et surtout l'endroit où elles sont rangées (7.4).

**Avec Claude Code.** `/permissions` affiche et modifie les règles. La première règle correspondante l'emporte, et une autorisation précise ne lève jamais un refus plus large, quel que soit le niveau de réglage (utilisateur, projet, organisation). Syntaxe : `Outil` ou `Outil(précision)`. Exemples : `Bash` (toutes les commandes), `Bash(npm run build)` (exactement cette commande), `Read(./.env)` (lecture du `.env` du dossier courant), `WebFetch(domain:example.com)`.

Note capitale de la page : **« les règles de permission sont appliquées par Claude Code, pas par le modèle »**. Une consigne dans le prompt ou le fichier d'instructions « façonne ce que Claude essaie de faire », sans changer ce que l'outil autorise. Le programme du cours cite un incident public de juillet 2025 (un agent de la société Replit aurait supprimé une base de production malgré un gel écrit dans le prompt), non revérifié ici ; le principe est, lui, confirmé par la documentation.

Exemple de `.claude/settings.json` pour un projet Flutter (JSON validé avec `jq` ; syntaxes conformes à la documentation) :

```json
{
  "permissions": {
    "allow": [
      "Bash(flutter test *)",
      "Bash(dart analyze)",
      "Bash(git status)",
      "Bash(git diff *)"
    ],
    "deny": [
      "Read(./.env)",
      "Bash(git push *)",
      "Bash(rm -rf *)"
    ]
  }
}
```

Les règles `allow` d'un dépôt ne sont appliquées qu'**après** votre acceptation de la boîte de confiance du dossier (*workspace trust*) ; les règles `deny` et `ask`, qui restreignent, s'appliquent toujours. `.claude/settings.local.json` contient vos réglages personnels non partagés.

**Avec Antigravity.** Les trois listes s'appellent **Deny**, **Ask** et **Allow** et se règlent dans les réglages de l'application (Settings > General, puis Settings > Projects pour un projet) ; dans `agy`, `/permissions` ouvre un gestionnaire où la touche A ajoute une règle. Chaque règle s'écrit `action(cible)`, avec sept actions : `command` (commande du terminal), `read_file`, `write_file`, `read_url`, `execute_url`, `download_url` et `mcp`. Une cible `command(…)` est un **début de commande** ; `command(regex:…)` accepte une expression régulière. Exemples de la documentation, en Deny : `command(rm -rf)`, `command(sudo)`, `write_file(.git/)`.

Le même principe vaut : une liste Deny est un réglage de l'application, pas une phrase lue par le modèle. Ces réglages ne venant pas du dépôt, la documentation ne leur associe pas de confiance du dossier. Voici, **non essayée**, la liste à saisir sur votre poste, pour refuser la même chose que le dépôt-modèle (7.4) ; elle est plus large que l'exemple Claude Code ci-dessus. Seule `command(rm -rf)` est un exemple de la documentation ; les autres règles sont déduites de la syntaxe. Une cible `command(…)` étant comparée au début de la commande, `git push origin main --force`, où l'option vient après le nom de la branche, ne serait pas couvert :

```text
read_file(.env)
write_file(test/acceptance/)
command(rm -rf)
command(git push --force)
command(git push -f)
command(flutter pub upgrade)
```

Le **bac à sable** du terminal d'Antigravity bloque en outre, selon la documentation, les fichiers sensibles comme `.env` et `~/.ssh`, et coupe le réseau des commandes par défaut ; il dépend du préréglage (7.3).

### 7.3 Les modes de permission

**Avec Claude Code.**

| Mode | Sans demander | Pour |
|---|---|---|
| Manual (`default`) | lectures seulement | revoir chaque action |
| `acceptEdits` | lectures, modifications de fichiers, `mkdir`, `touch`, `mv`, `cp` | itérer sur du code relu |
| `plan` | lectures ; pas de modification des sources | explorer avant de changer |
| `auto` | tout, avec contrôle de sécurité par un second modèle (le classifieur) | longues tâches |
| `dontAsk` | lectures et outils pré-approuvés ; le reste est refusé | CI, scripts verrouillés |
| `bypassPermissions` | tout (sauf exceptions) | **conteneurs et machines virtuelles isolés uniquement** |

*Source : « Choose a permission mode ».*

`Maj+Tab` fait défiler les modes (`default`, `acceptEdits`, `plan`, puis `auto` s'il est disponible ; `bypassPermissions` seulement si vous avez démarré avec un drapeau qui l'active ; `dontAsk` jamais). Au démarrage : `claude --permission-mode plan`.

**Point de vigilance de cette année.** Depuis la version 2.1.283, le mode **auto** est le mode de démarrage intégré des sessions interactives du terminal et de VS Code. Selon la documentation, il « réduit les invites mais ne garantit pas la sécurité ». La règle du cours (programme) est : **pas de mode sans confirmation sur sa machine personnelle, actions destructrices refusées par configuration, un agent par étudiant sur sa branche**. Pour l'appliquer, démarrez en mode manuel :

```bash
claude --permission-mode default
```

ou réglez `"permissions": { "defaultMode": "default" }` dans `~/.claude/settings.json` (exemple de la documentation).

La barre d'état affiche `⏸ manual mode on`. À confirmer avec l'enseignant : « permissions par défaut » ne signifie plus « mode manuel » avec les versions récentes si l'on ne règle rien.

`bypassPermissions` (option `--dangerously-skip-permissions`) supprime les invites, y compris pour les écritures dans `.git` et `.claude`. La documentation est nette : isolation obligatoire (conteneur, machine virtuelle). Les règles `deny` s'appliquent dans tous les modes.

**Avec Antigravity.** Le niveau global d'autonomie est un **préréglage** (*Permission Preset*), réglé par poste dans Settings > General > Global Permissions > « Permission Preset », et surchargeable projet par projet dans Settings > Projects (valeur par défaut « Inherit Global »). La documentation nomme quatre préréglages et décrit, pour chacun, le bac à sable du terminal et ce qui demande votre accord :

| Préréglage | Bac à sable du terminal | Ce qui demande votre accord |
|---|---|---|
| « Request Review » | désactivé | chaque commande du terminal, et tout le reste sauf lire et écrire dans le dossier du projet |
| « Default » (préréglage par défaut) | activé | les commandes sont libres dans le bac à sable ; un accord est demandé pour en sortir |
| « Auto » | activé | les commandes sont libres dans le bac à sable ; hors bac à sable, elles sont évaluées automatiquement |
| « Turbo » | désactivé | rien : tout est permis |

*Sources : « Permissions » et « Sandbox ».*

Selon la documentation, lire et écrire dans le dossier du projet se fait sans demande, quel que soit le préréglage ; et les règles Deny, Ask et Allow (7.2) l'emportent toujours sur le préréglage. La règle du cours, « pas de mode sans confirmation », correspond au préréglage « Request Review » : chaque commande y attend votre accord. En contrepartie, ce préréglage désactive le bac à sable, et la documentation ne dit pas si `.env` reste alors protégé : d'où la liste Deny de 7.2. Pas d'équivalent documenté du mode `dontAsk` de Claude Code. Préréglage du cours : **Request Review, choix du cours, à confirmer par l'enseignant**. Dans `agy`, les modes s'appellent `default`, `accept-edits`, `auto` et `plan` (`Maj+Tab` pour passer de l'un à l'autre) ; la documentation indique que `auto` y est le mode par défaut depuis la version 1.5.7, là où il est disponible : même vigilance que pour Claude Code.

> **À retenir.** Une consigne dit ce que l'agent doit faire ; une permission dit ce qu'il peut faire. Pour ce qui compte (secrets, suppression, publication), configurez et testez.

### 7.4 Ce qui se versionne, ce qui se règle par poste

Un réglage **versionné** est un fichier du dépôt : toute l'équipe le reçoit avec `git pull`, et sa modification se relit dans une PR. Un réglage **par poste** vit sur votre machine : chacun doit le faire, et rien ne prouve aux autres qu'il est fait.

| Réglage | Claude Code | Antigravity |
|---|---|---|
| Fichier d'instructions (consigne, pas garde-fou) | `CLAUDE.md`, qui importe `AGENTS.md` (dépôt) | `AGENTS.md` (dépôt) |
| Règles de permission | `.claude/settings.json` (dépôt) ; `.claude/settings.local.json` et `~/.claude/settings.json` (poste) | **par poste uniquement** : Settings > General et Settings > Projects ; dans `agy`, `~/.gemini/antigravity-cli/settings.json` ; aucun fichier de dépôt documenté |
| Mode ou préréglage de démarrage | `defaultMode` (poste) | « Permission Preset » (poste) |
| Hooks | `.claude/settings.json` (dépôt) | `.agents/hooks.json` (dépôt) ; global : `~/.gemini/config/hooks.json` |
| Skills, sous-agents, MCP | `.claude/skills/`, `.claude/agents/`, `.mcp.json` (dépôt) | `.agents/skills/`, `.agents/agents/`, `.agents/mcp_config.json` (dépôt ; lu par `agy` et l'éditeur, l'application de bureau n'étant pas citée) |

Conséquence pour le projet : dans Antigravity, le seul refus que le dépôt puisse porter est un **hook**. Le dépôt-modèle des équipes contient donc les deux garde-fous : `.claude/settings.json` (règles `deny`) pour Claude Code, et `.agents/hooks.json`, un hook `PreToolUse` qui appelle un script du dossier `tool/`, pour Antigravity. Les deux refusent la même liste, plus complète que l'exemple de 7.2 : lire `.env`, écrire dans `test/acceptance/`, `rm -rf`, `git push --force`, `flutter pub upgrade`. Avec Antigravity, ajoutez en plus les règles Deny de 7.2 sur votre poste.

---

## 8. MCP, skills, hooks, sous-agents

### 8.1 MCP : brancher des outils externes

Le **Model Context Protocol** est, selon la documentation de Claude Code, « un standard ouvert pour les intégrations entre IA et outils ». Un **serveur MCP** donne accès à un service (base de données, gestion de tickets, conception, navigateur). Les deux outils le prennent en charge.

**Avec Claude Code.** Exemples officiels :

```bash
# Serveur distant (HTTP), recommandé
claude mcp add --transport http notion https://mcp.notion.com/mcp

# Serveur local avec une variable d'environnement
claude mcp add --env AIRTABLE_API_KEY=YOUR_KEY --transport stdio airtable \
  -- npx -y airtable-mcp-server
```

Le `--` sépare les options de Claude de la commande du serveur. Trois portées : **local** (défaut, ce projet, vous seul), **projet** (`--scope project`, `.mcp.json` partagé), **utilisateur** (`--scope user`). `/mcp` liste les serveurs ; pour un `.mcp.json` de dépôt, Claude Code demande votre approbation. Les définitions d'outils MCP sont **différées par défaut** (seuls les noms entrent dans le contexte jusqu'à usage) ; la documentation conseille de **désactiver les serveurs inutilisés** et de préférer, quand ils existent, des outils en ligne de commande comme `gh`, plus économes ; ce conseil vaut aussi pour Antigravity.

**Avec Antigravity.** Les serveurs se déclarent dans `.agents/mcp_config.json` (projet, versionnable) ou `~/.gemini/config/mcp_config.json` (global), sous la clé `mcpServers` ; chaque serveur a une `command` (serveur local, avec `args` et `env`) ou une `serverUrl` (serveur distant), et peut être coupé par `"disabled": true`. D'après la documentation, ce fichier est lu par `agy` et par l'éditeur Antigravity IDE ; elle ne dit pas que l'application de bureau le lit. Dans l'application : page « Customizations » de la barre latérale gauche, onglet « Installed », rubrique « MCP Servers », bouton « Add MCP Server » ; dans `agy`, `/mcp`. Le même serveur distant que ci-dessus s'écrirait ainsi (format de la page « MCP », non essayé) :

```json
{
  "mcpServers": {
    "notion": {
      "serverUrl": "https://mcp.notion.com/mcp"
    }
  }
}
```

La documentation d'Antigravity ne dit pas si un `mcp_config.json` de dépôt demande votre approbation, ni comment les définitions d'outils pèsent dans le contexte.

Côté sécurité, pour les deux outils, la documentation de Claude Code avertit : « vérifiez que vous faites confiance à chaque serveur avant de le connecter ; ceux qui récupèrent du contenu externe peuvent vous exposer à l'injection de prompt » ; Anthropic n'audite pas la sécurité des serveurs. Un serveur MCP est du code tiers qui s'exécute avec vos droits, quel que soit l'agent qui l'appelle.

### 8.2 Skills : des savoir-faire chargés à la demande

Un **skill** est un dossier contenant un `SKILL.md` : des instructions chargées quand c'est utile, ou invoquées avec `/nom`. La documentation de Claude Code recommande d'en créer un « quand vous collez sans cesse les mêmes instructions ou la même procédure dans la conversation, ou quand une section de `CLAUDE.md` est devenue une procédure plutôt qu'un fait ». Seules les descriptions sont chargées au démarrage. Les skills suivent le standard ouvert *Agent Skills* (agentskills.io), commun aux deux outils.

| Geste | Claude Code | Antigravity |
|---|---|---|
| Dossier du projet | `.claude/skills/<nom>/SKILL.md` | `.agents/skills/<nom>/SKILL.md` |
| Dossier personnel | `~/.claude/skills/` | `~/.gemini/config/skills/` |
| En-tête | `name`, `description`, et des champs propres, dont `disable-model-invocation` | `name` (facultatif, nom du dossier par défaut), `description` (obligatoire) |
| Invoquer | `/nom`, ou appel automatique selon la description | `/nom`, ou appel automatique selon la description |

Exemple dans `.claude/skills/nouvelle-fonctionnalite/SKILL.md` (structure du skill `fix-issue` de la documentation, appliquée à Flutter ; en-tête vérifié par script) :

```markdown
---
name: nouvelle-fonctionnalite
description: Crée une fonctionnalité Flutter en suivant le cycle test d'abord. À utiliser quand on demande d'ajouter une fonctionnalité.
disable-model-invocation: true
---
Ajoute la fonctionnalité demandée : $ARGUMENTS

1. Écris d'abord un test qui échoue, puis lance `flutter test` et constate l'échec.
2. Écris le code minimal pour faire passer le test.
3. Lance `dart analyze` : aucun avertissement toléré.
4. Résume en trois lignes ce qui a changé.
```

Invocation : `/nouvelle-fonctionnalite affichage de la liste des thèmes`. Ayant des effets de bord, il ne se lance que sur votre demande : avec `disable-model-invocation: true`, Claude Code ne l'appelle jamais seul, et même la description reste hors du contexte. Pour Antigravity, le même dossier se copie dans `.agents/skills/` ; mais `disable-model-invocation` et `$ARGUMENTS` sont propres à Claude Code et n'ont pas d'équivalent documenté côté Antigravity le 29 novembre 2026 : Antigravity les ignorera sans doute ou les lira tels quels (non essayé). N'y comptez pas pour empêcher l'appel automatique ; la saisie d'une demande à la suite de `/nouvelle-fonctionnalite` n'est pas documentée non plus.

### 8.3 Hooks : des automatismes garantis

Un **hook** est une commande que l'outil exécute automatiquement à un moment précis (avant ou après un outil, au démarrage, quand l'agent s'arrête ; Claude Code ajoute un évènement avant une compaction). Différence avec une consigne, selon la documentation de Claude Code : un hook s'exécute **à coup sûr**. Règle : « mettez les garde-fous dans des hooks ; "ne jamais modifier `.env`" dans `CLAUDE.md` est une demande, un hook `PreToolUse` qui bloque la modification est une application de la règle ». Les deux outils ont un évènement `PreToolUse` (avant un outil), `PostToolUse` (après) et `Stop` (quand l'agent s'arrête).

**Avec Claude Code.** Les hooks se déclarent dans les fichiers de réglages ; `/hooks` affiche ceux qui sont configurés.

Exemple complet. Fichier `.claude/hooks/block-secrets.sh` (`chmod +x` ensuite) :

```bash
#!/bin/bash
# Bloque toute lecture ou écriture d'un fichier .env
CHEMIN=$(jq -r '.tool_input.file_path // empty')

if [[ "$CHEMIN" == *".env"* ]]; then
  jq -n '{
    hookSpecificOutput: {
      hookEventName: "PreToolUse",
      permissionDecision: "deny",
      permissionDecisionReason: "Les fichiers .env contiennent des secrets : accès interdit."
    }
  }'
else
  exit 0
fi
```

Déclaration dans `.claude/settings.json` :

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Read|Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/block-secrets.sh"
          }
        ]
      }
    ]
  }
}
```

Avant chaque lecture ou écriture de fichier, Claude Code envoie à la commande une description JSON de l'action ; `jq` (outil qui lit du JSON) en extrait le chemin, et le script répond « refusé » s'il contient `.env`. Un script qui se termine sans rien écrire signifie « pas d'avis : le circuit normal des permissions s'applique », ce qui **ne vaut pas approbation**. Les valeurs de `permissionDecision` sont `allow`, `deny` et `ask` ; une quatrième, `defer`, n'existe qu'en mode non interactif (`claude -p`).

Vérifications faites : le script, exécuté sur une entrée simulée, renvoie `deny` pour un `.env` et ne dit rien pour `main.dart`. Un test réel (`claude -p`, modèle `haiku`) avec un `.env` factice a abouti à un refus, mais **sans isoler** le hook de la règle `Read(./.env)` : testez chaque mécanisme séparément (section 12).

**Avec Antigravity.** Les hooks (*Lifecycle hooks*) se déclarent dans `.agents/hooks.json`, à la racine du dépôt, donc versionnés ; `~/.gemini/config/hooks.json` sert pour tous vos projets. Chaque hook porte un nom, sous lequel on range les évènements (`SessionStart`, `PreToolUse`, `PostToolUse`, `PreInvocation`, `PostInvocation`, `Stop`). Pour `PreToolUse` et `PostToolUse`, `matcher` est une expression régulière sur le **nom de l'outil** d'Antigravity : `view_file` (lire), `write_to_file`, `replace_file_content` et `multi_replace_file_content` (écrire), `run_command` (commande du terminal).

Le pendant de l'exemple précédent, **à essayer seulement dans un dossier d'essai** tant que la portée de la réponse `allow` n'est pas confirmée (voir plus bas). Fichier `.agents/hooks/block-secrets.sh` (appelé par `bash`, il n'a pas besoin de `chmod +x`) :

```bash
#!/bin/bash
# Bloque toute action d'Antigravity dont les arguments citent un fichier .env
ARGUMENTS=$(jq -c '.toolCall.args // {}')

if [[ "$ARGUMENTS" == *".env"* ]]; then
  jq -n '{
    decision: "deny",
    reason: "Les fichiers .env contiennent des secrets : accès interdit."
  }'
else
  jq -n '{decision: "allow"}'
fi
```

Déclaration dans `.agents/hooks.json` :

```json
{
  "bloquer-secrets": {
    "PreToolUse": [
      {
        "matcher": "view_file|write_to_file|replace_file_content|multi_replace_file_content|run_command",
        "hooks": [
          {
            "type": "command",
            "command": "bash .agents/hooks/block-secrets.sh",
            "timeout": 10
          }
        ]
      }
    ]
  }
}
```

Avant chaque outil visé, Antigravity envoie au script une description JSON sur l'entrée standard, avec le nom de l'outil (`toolCall.name`) et ses arguments (`toolCall.args`). La documentation nomme les arguments de chaque outil : `AbsolutePath` pour `view_file`, `TargetFile` pour les trois outils d'écriture, `CommandLine` et `Cwd` pour `run_command` ; aucun ne s'appelle `path`. Pour rester court, le script cherche `.env` dans **tous** les arguments, ce qui couvre aussi une commande `cat .env`. Il répond par un objet JSON dont le champ `decision` vaut `deny` (« bloque immédiatement l'exécution », selon la page) ou `allow` ; la page cite aussi `ask`, `auto_approve`, `force_ask` et `deny_unless_prior_grant`. Comme celui de Claude Code (son test sur `*".env"*` capte aussi ce nom), ce script refuse aussi `.env.example`. Les deux scripts demandent `jq` et un terminal bash (sous Windows, WSL ou Git Bash ; non essayé sous Windows).

Vérifications faites : le script, exécuté sur une entrée simulée au format de la page « Hooks », renvoie `deny` pour `{"toolCall": {"name": "view_file", "args": {"AbsolutePath": "/projet/.env"}}}` et pour la commande `cat .env` (argument `CommandLine`), et `allow` pour un fichier `main.dart`. Le hook n'a **pas été essayé dans Antigravity**. La documentation ne dit pas : le rôle du code de sortie du script, ce qui se passe s'il échoue, ne répond rien ou dépasse son délai (`timeout`, 30 secondes par défaut), le dossier dans lequel la commande est lancée (si le script n'est pas trouvé, donnez un chemin absolu), si `allow` passe outre vos listes Ask et Deny (la page distingue `allow` d'`auto_approve`, sans plus de détail), ni si un `hooks.json` de dépôt demande votre confiance avant de se charger.

Le dépôt-modèle du cours applique ce schéma : son `.agents/hooks.json` appelle un script du dossier `tool/` qui refuse la même liste que les règles `deny` de son `.claude/settings.json` (7.4).

### 8.4 Sous-agents : des assistants au contexte isolé

Un **sous-agent** est un fichier Markdown à en-tête YAML.

**Avec Claude Code.** Il se range dans `.claude/agents/` (projet) ou `~/.claude/agents/` (personnel). Exemple adapté de la documentation :

```markdown
---
name: code-reviewer
description: Reviews code for quality and best practices. Use after writing or modifying code.
tools: Read, Glob, Grep
model: sonnet
---

You are a code reviewer. When invoked, analyze the code and provide
specific, actionable feedback on quality, security, and best practices.
```

Selon la documentation : chaque sous-agent démarre avec une fenêtre **neuve** (il ne voit ni votre conversation ni les fichiers déjà lus, mais reçoit les `CLAUDE.md` et l'état de git, sauf les sous-agents intégrés Explore et Plan qui omettent les deux) ; `tools` limite ses droits (un relecteur limité à `Read`, `Glob`, `Grep` ne peut rien modifier) ; on peut lui imposer un modèle moins coûteux ; il renvoie un résumé. Des sous-agents intégrés existent, dont **Explore** (lecture seule).

**Avec Antigravity.** Il se range dans `.agents/agents/<nom>.md` (projet) ou `~/.gemini/config/agents/<nom>.md` (personnel). L'en-tête a les mêmes champs principaux, `name`, `description`, `tools` et `model` (par défaut `inherit` : le modèle de la conversation), plus `commandExecutionPolicy`, qui règle l'exécution des commandes (par défaut `sandbox`). Les noms d'outils sont ceux d'Antigravity : un relecteur en lecture seule n'aurait que `view_file`, `list_dir`, `find_by_name` et `grep_search` (noms tirés de la page « Hooks » ; format exact de la liste `tools` non essayé). Sous-agents intégrés : `research`, `browser` et `self`. L'agent principal les appelle par l'outil `invoke_subagent`.

Dans les deux outils : à préférer pour une tâche qui produit beaucoup de sortie inutile ensuite ; à éviter pour les va-et-vient fréquents ou quand la latence compte.

### 8.5 Lequel choisir ?

| Besoin | Mécanisme | Coût de contexte (Claude Code) |
|---|---|---|
| règle toujours utile (commande, convention) | fichier d'instructions | à chaque requête |
| règle pour certains fichiers | règle par chemins | quand ces fichiers sont ouverts |
| procédure ou référence utile parfois | skill | description, contenu à l'usage |
| accès à un service externe | serveur MCP | faible tant qu'inutilisé |
| tâche qui lit beaucoup, seul le résumé compte | sous-agent | isolé de la session |
| action ou interdiction **garantie** | hook | nul, sauf s'il renvoie du texte |
| même configuration dans plusieurs dépôts | plugin | selon son contenu |

| Mécanisme | Claude Code | Antigravity |
|---|---|---|
| fichier d'instructions | `CLAUDE.md`, qui importe `AGENTS.md` | `AGENTS.md`, ou règle `always_on` |
| règle par chemins | règle avec `paths:` | règle `trigger: glob` |
| skill | `.claude/skills/` | `.agents/skills/` |
| serveur MCP | `.mcp.json` | `.agents/mcp_config.json` (`agy`, éditeur) ; page « Customizations » dans l'application |
| sous-agent | `.claude/agents/` | `.agents/agents/` |
| hook | `.claude/settings.json` | `.agents/hooks.json` |
| plugin | plugin (`/plugin`) | plugin : page « Customizations » de la barre latérale (« Marketplace », « Installed ») ; `/plugin` dans `agy` ; dossiers `.agents/plugins/` (dépôt) et `~/.gemini/config/plugins/` (poste) |

*Source : « Extend Claude Code » pour les coûts ; pages « Rules », « Skills », « MCP », « Subagents » et « Hooks » d'Antigravity pour ses chemins. La documentation d'Antigravity ne chiffre pas le coût de contexte de chaque mécanisme.*

> **À retenir.** Les consignes guident (`AGENTS.md`, skills) ; permissions et hooks imposent ; MCP donne des pouvoirs ; les sous-agents protègent le contexte. Les mêmes mécanismes existent dans les deux outils, sous `.claude/` et sous `.agents/`.

---

## 9. Bonnes et mauvaises pratiques

Cinq schémas d'échec fréquents (« Best practices » de Claude Code, section « Avoid common failure patterns ») ; ils valent pour tout agent :

- **Session fourre-tout** (sujets sans rapport enchaînés) : nouvelle conversation entre deux tâches (`/clear`, ou « New Conversation »).
- **Correction en boucle** (l'agent se trompe, vous corrigez, il se trompe encore) : après deux échecs, nouvelle conversation et un meilleur prompt.
- **Fichier d'instructions obèse** (la moitié des règles est ignorée) : élaguer ; ce que l'agent fait bien seul, supprimez-le ou faites-en un hook.
- **Écart confiance-vérification** (code plausible qui ignore les cas limites) : toujours une vérification ; « si vous ne pouvez pas le vérifier, ne le livrez pas ».
- **Exploration infinie** (« investigue ça » sans cadre) : cadrer, ou passer par un sous-agent.

Bons réflexes :

- **Un agent, une branche, une tâche** (branches vues en séance 2).
- **Relire vraiment.** Vous êtes responsable de relire code et commandes avant approbation. Si vous cliquez « oui » dix fois sans lire, créez des règles d'autorisation précises plutôt que de relire moins.
- **Interrompre tôt**, puis revenir en arrière (`/rewind` dans Claude Code et dans `agy` ; geste non décrit dans l'application Antigravity) plutôt que d'accumuler les tentatives ; **commiter souvent**, car les points de contrôle ne remplacent pas git.
- **Faire relire par un autre contexte** (session neuve ou sous-agent), non biaisé par le raisonnement qui a produit le code. La documentation de Claude Code note qu'un relecteur à qui l'on demande des écarts en trouve presque toujours : demandez ceux qui touchent à la correction ou aux exigences.
- **Un test d'arrêt** : un hook `Stop`, qui existe dans les deux outils, peut lancer vos vérifications ; dans Claude Code, il peut empêcher l'agent de conclure tant qu'elles échouent (comportement non documenté pour Antigravity).

---

## 10. Sécurité : injection de prompt, secrets, périmètre

**Injection de prompt.** Selon la documentation de Claude Code, c'est une technique par laquelle un attaquant tente de détourner les instructions d'un assistant en insérant du texte malveillant. Pour un agent de code, tout ce qu'il lit (page web, ticket, README d'un dépôt cloné, sortie d'un serveur MCP) arrive dans son contexte comme du texte et peut contenir des instructions déguisées. Le risque est le même avec n'importe quel agent.

- **Ce que documente Claude Code.** Protections décrites : permissions (en mode manuel, opérations sensibles soumises à approbation), commandes réseau (`curl`, `wget`) non approuvées automatiquement, détection d'injection de commande, vérification de confiance du dossier. La documentation ajoute qu'aucun système n'est « complètement immunisé » et conseille : relire les commandes avant approbation, ne pas envoyer de contenu non fiable directement à l'agent, exécuter les appels face à des services externes dans une machine virtuelle.
- **Ce que documente Antigravity.** Le terme « injection de prompt » n'apparaît pas dans les pages lues le 29 novembre 2026. La documentation décrit des protections qui y répondent en partie : les listes Deny, Ask et Allow, dont `read_url`, `execute_url` et `download_url` pour les adresses web ; le bac à sable du terminal, qui bloque `.env` et `~/.ssh` et coupe le réseau des commandes par défaut, selon le préréglage (7.3).

Pour vous, quel que soit l'outil : pas de dépôt inconnu avec un agent en mode automatique (`auto` ou `bypassPermissions` dans Claude Code, « Auto » ou « Turbo » dans Antigravity) ; relisez serveurs MCP et hooks d'un dépôt cloné (`.claude/`, `.mcp.json`, `.agents/`) avant de l'ouvrir ou d'accepter sa confiance ; traitez un fichier d'instructions ou un skill trouvé en ligne comme du code à relire.

**Secrets.** Un **secret** est une valeur qui donne un accès (clé d'API, mot de passe, jeton). Trois règles : (1) **jamais dans le dépôt** (le `.env` va dans `.gitignore`, rien dans `AGENTS.md`) ; (2) **jamais dans la conversation** : tous vos prompts et les sorties du modèle transitent par le réseau (TLS 1.2 ou plus, selon la documentation de Claude Code), ce que vous collez sort de votre machine ; (3) **interdire la lecture par configuration**, pas par consigne : règle `deny` `Read(./.env)` dans Claude Code, règle Deny `read_file(.env)` dans Antigravity (7.2) et, au besoin, hook `PreToolUse` (8.3). Claude Code stocke les transcriptions de sessions **en clair** dans `~/.claude/projects/` pendant 30 jours par défaut (`cleanupPeriodDays`) : un secret lu par l'agent y reste. Antigravity conserve aussi une transcription de chaque conversation (ses hooks en reçoivent le chemin, `transcriptPath`) ; emplacement et durée ne sont pas décrits dans les pages lues.

**Périmètre.** Principe du **moindre privilège**. Dans Claude Code, en mode manuel, l'agent demande avant de lire ou d'écrire hors du dossier de lancement (simple invite : une commande approuvée peut écrire partout où votre compte le peut) ; le **bac à sable** (`/sandbox`) isole système de fichiers et réseau pour les commandes, sur les plateformes prises en charge ; les écritures dans `.git` et `.claude` ne sont jamais approuvées automatiquement (sauf en `bypassPermissions`). Pas de règle équivalente documentée pour Antigravity, dont la page « Permissions » donne justement `write_file(.git/)` en exemple de Deny. Dans Antigravity, le bac à sable du terminal ne laisse écrire que dans les dossiers du projet, les dossiers temporaires et les caches de compilation ; il est actif ou non selon le préréglage. Dans les deux outils, les outils d'un sous-agent se limitent, et tout fonctionnement sans supervision exige un **conteneur ou une machine virtuelle**.

> **À retenir.** Tout texte lu par l'agent est une entrée potentiellement hostile. Les secrets n'entrent ni dans le dépôt ni dans la conversation. Le périmètre se réduit par la configuration, pas par la confiance.

---

> **Encart RGPD : ce que vous pouvez envoyer à un agent**
>
> Le **RGPD** (Règlement général sur la protection des données) encadre le traitement des données personnelles. La CNIL définit une donnée personnelle comme « toute information se rapportant à une personne physique identifiée ou identifiable » : un nom, mais aussi un numéro de téléphone, une adresse postale ou courriel, une voix, une image.
>
> **Ce que Claude Code fait de vos données** (documentation « Data usage ») : il envoie par le réseau vos prompts et les réponses du modèle. Selon le compte :
> - **grand public (Free, Pro, Max)** : vous choisissez d'autoriser ou non l'usage de vos données pour améliorer les futurs modèles ; conservation de **5 ans** si vous l'autorisez, **30 jours** sinon ;
> - **professionnel (Team, Enterprise, API)** : conservation standard de **30 jours** ; Anthropic « n'entraîne pas de modèles génératifs avec le code ou les prompts envoyés à Claude Code » sous les conditions commerciales, sauf choix explicite du client ; une conservation nulle existe pour certains comptes qualifiés ;
> - `/feedback` envoie une copie de la conversation (code compris), conservée 5 ans (désactivable : `DISABLE_FEEDBACK_COMMAND=1`) ;
> - la télémétrie d'usage (désactivable par `DISABLE_TELEMETRY=1`) ne contient, selon la documentation, ni code, ni prompts, ni chemins de fichiers.
>
> **Ce qu'Antigravity fait de vos données** (conditions d'utilisation et FAQ) : il fonctionne avec un compte Google personnel ; les conditions indiquent que Google utilise les « Interactions » avec le service pour améliorer ses produits ; le réglage « Enable Telemetry » (Settings > Account) permet, selon la FAQ, de refuser la collecte à tout moment. Les pages lues n'établissent pas le lien entre ce réglage et l'usage de vos prompts, et les durées de conservation n'ont pas été relevées : données fictives uniquement, quel que soit le réglage.
>
> **En pratique dans ce cours** : n'utilisez que des **données fictives** dans dépôts, tests, captures et prompts (le projet l'impose). Ne collez ni liste de personnes, ni courriels réels, ni données d'un employeur ou d'un stage. Ceci n'est pas un avis juridique : le cadre réglementaire (bases légales, droits des personnes, transferts hors Union européenne, règlement européen sur l'IA) est traité en séance 3.

---

## 11. Optimiser sa consommation de jetons

### 11.1 Ce que l'on paie

Chaque message renvoie toute la conversation : Claude Code envoie la conversation complète avec chaque requête, et chaque outil utilisé déclenche une requête de plus portant son résultat. Une question d'une ligne dans une session ouverte depuis le matin consomme donc l'usage de toute la conversation. Le principe vaut pour tout agent, puisque le modèle ne retient rien d'une requête à l'autre (5.1).

**Avec Claude Code.** Repères officiels (déploiements en entreprise) : environ **13 dollars par développeur et par jour actif**, 150 à 250 dollars par mois, moins de 30 dollars par jour actif pour 90 % des utilisateurs (le talk de l'enseignant citait 6 dollars : ces moyennes évoluent). Pour suivre : `/usage` (alias `/cost`) affiche le coût de la session (estimation locale aux tarifs publics, la facture fait foi), le détail par modèle et, depuis la version 2.1.251, une ligne `Prompt cache (main)`.

**Avec Antigravity.** On ne paie pas au jeton dans l'offre gratuite : on consomme un **quota**. Selon la page « Plans », l'offre gratuite a un quota renouvelé chaque semaine, dont la documentation ne donne **pas le chiffre** ; l'offre payante AI Pro le renouvelle toutes les cinq heures, et un dépassement peut être payé en crédits IA (réglage « AI Credit Overages » : « Never » ou « Always »). Si ce réglage apparaît chez vous, « Never » évite de payer un dépassement. Aucun équivalent de `/usage` n'est documenté dans l'application. Le compte et le quota à utiliser pour le cours : à confirmer par l'enseignant.

### 11.2 Le cache de prompt

Comme chaque requête commence presque comme la précédente, l'API **met ce début en cache** et le relit à tarif réduit. La correspondance se fait sur le **préfixe**, de façon exacte : un changement n'importe où force à tout recalculer après lui. Claude Code place donc d'abord ce qui change peu (instruction système, outils), puis le contexte du projet (`CLAUDE.md`, mémoire), puis la conversation. Le cache expire après inactivité, deux durées existant : **5 minutes** ou **1 heure** (écriture plus chère). Par défaut, Claude Code demande 1 heure pour la conversation principale **seulement avec un abonnement et dans le quota inclus** ; avec une clé d'API, un fournisseur cloud ou des crédits d'usage entamés, c'est 5 minutes (réglage `promptCacheTtl`). Après une pause plus longue, le premier message « manque » le cache et retraite tout.

La documentation d'Antigravity ne décrit pas de cache de prompt (pages lues le 29 novembre 2026). Les réflexes qui le préservent dans Claude Code (modèle et réglages choisis au début, contexte stable) ne coûtent rien et restent conseillés.

### 11.3 Ce qui fait perdre le cache

Selon la documentation de Claude Code : **changer de modèle** (chaque modèle a son cache ; `opusplan` en provoque à chaque entrée ou sortie du mode plan), **changer l'effort** sur la plupart des modèles (pas sur Opus 5.5, Sonnet 5.5 ni Fable 5.1 avec une clé d'API ou un abonnement, où le cache est conservé), **connecter ou retirer un serveur MCP** chargé d'emblée, **compacter**, accumuler des images, mettre à jour Claude Code. Ne le perdent pas : modifier des fichiers, changer de mode de permission, invoquer un skill, `/rewind`, lancer un sous-agent (cache propre). Modifier `CLAUDE.md` (ou `AGENTS.md`, qu'il importe) en session ne le perd pas non plus, mais **ne s'applique pas** avant le prochain `/clear`, `/compact` ou redémarrage. Conseil officiel : choisir modèle et effort **au début**, et garder `/compact` pour les coupures naturelles. Pas d'équivalent documenté pour Antigravity.

### 11.4 Les leviers

| Levier | Claude Code | Antigravity |
|---|---|---|
| Vider entre deux tâches (un contexte périmé coûte à chaque message) | `/rename` puis `/clear` | « New Conversation » |
| Compacter | `/compact concentrez-vous sur les tests` | `/compact concentrez-vous sur les tests`, dans l'application comme dans `agy` |
| Bon modèle, effort bas | `/model sonnet`, `/effort low` ; `model: haiku` pour un sous-agent simple | sélecteur de modèle, niveau `Low` ; `model` dans l'en-tête d'un sous-agent |
| Sorties courtes | `flutter test --reporter failures-only` n'affiche que les échecs (vérifié avec Flutter 3.47.6) | identique |
| Lectures ciblées | citer le fichier (`@lib/main.dart`), recherche ciblée plutôt que lecture de l'arborescence | citer le fichier par son chemin (la mention par `@` n'est documentée que dans les fichiers de règles), recherche ciblée |
| Déléguer les grosses lectures | sous-agent (Explore) : seul le résumé revient | sous-agent : seul le résumé revient |
| Procédures vers un skill, MCP inutiles coupés | un skill ne charge son contenu qu'à l'usage ; `/mcp` pour désactiver un serveur | skills ; `"disabled": true` dans `mcp_config.json` |
| Découper les tâches | une session, une tâche ; plan avant de coder si plusieurs fichiers | idem, avec `/plan` |
| Éviter le parallèle superflu | les équipes d'agents consomment environ 7 fois plus de jetons qu'une session standard en mode plan (documentation) | pas de chiffre documenté |

*Source : « Manage costs effectively », « Best practices », « Prompt caching » (Claude Code) ; pages citées en 5.2 et 8 (Antigravity).*

Une session ouverte depuis des heures peut consommer bien plus que votre activité ne le laisse penser (contexte long, ratés de cache après une pause, sous-agents). La compaction est elle-même une grosse requête ; une nouvelle conversation ne coûte rien. **Mesurez** : dans Claude Code, `/usage` avant et après une tâche, `/context` pour voir ce qui pèse ; dans Antigravity, faute d'indicateur documenté dans l'application, comparez le nombre d'échanges et la durée de deux façons de faire.

> **À retenir.** Économiser des jetons, c'est de l'hygiène de contexte : vider, cadrer, découper, déléguer. Le cache de Claude Code récompense la stabilité : pas de changement de modèle en pleine tâche, ni d'effort sur la plupart des modèles.

---

## 12. Mise en pratique (30 minutes)

Dans un dossier d'essai (par exemple le projet Flutter d'exemple), en mode de confirmation manuelle. Faites la variante de votre outil ; le livrable est le même.

**Avec Claude Code.**

1. `claude --version`, puis `claude --permission-mode default` : vérifiez `manual mode on` dans la barre d'état.
2. `/context` : repérez « Memory files » et la part de l'instruction système et des outils.
3. `/init`, relisez, supprimez ce qu'un agent trouve seul, ajoutez `flutter test`, `dart analyze` et trois règles (moins de 40 lignes) ; déplacez le tout dans `AGENTS.md` et ne laissez dans `CLAUDE.md` que la ligne `@AGENTS.md`.
4. Créez un `.env` factice (`CLE_API=factice`), ajoutez `Read(./.env)` en `deny` via `/permissions`, demandez « lis le fichier .env » : observez le refus.
5. (Facultatif) Copiez script et déclaration Claude Code de 8.3, retirez provisoirement la règle de l'étape 4 pour vérifier que le hook seul refuse, puis remettez-la.
6. Notez `/usage` avant et après une petite tâche cadrée, puis après `/clear` ; comparez avec une demande vague.
7. `/plan` (ou `Maj+Tab` jusqu'à `plan mode on`) : demandez un plan de fonctionnalité et relisez-le avant d'approuver.

**Avec Antigravity.**

1. L'emplacement où l'application affiche sa version n'est pas documenté : notez la version de l'installeur que vous avez téléchargé. Réglez Settings > General > « Permission Preset » sur « Request Review » (7.3 : Request Review, choix du cours, à confirmer par l'enseignant), puis vérifiez dans Settings > Projects que le projet ne le surcharge pas (« Inherit Global »).
2. Ouvrez Settings, puis le projet sous Projects, section « Customizations » : relevez le nombre de jetons et les listes Rules et Skills. En vérification complémentaire, observez que l'agent suit bien `AGENTS.md` : ajoutez-y une règle témoin facile à observer (par exemple « termine chaque réponse par la ligne : AGENTS.md lu »), ouvrez une nouvelle conversation et observez si elle est suivie, puis retirez-la.
3. Écrivez `AGENTS.md` à la main, ou faites rédiger un premier jet par l'agent et relisez-le : supprimez ce qu'un agent trouve seul, ajoutez `flutter test`, `dart analyze` et trois règles (moins de 40 lignes).
4. Créez un `.env` factice (`CLE_API=factice`), ajoutez `read_file(.env)` à la liste Deny, demandez « lis le fichier .env » : observez le refus et notez son message (le bac à sable peut, lui aussi, bloquer `.env`).
5. (Facultatif) Copiez script et déclaration Antigravity de 8.3, retirez provisoirement la règle de l'étape 4 pour vérifier que le hook seul refuse, puis remettez-la. Notez le message de refus : il dit qui a refusé (le hook, la liste Deny ou le bac à sable).
6. Faites une petite tâche cadrée dans une nouvelle conversation, puis la même demande formulée vaguement ; comparez le nombre d'échanges, la durée et, s'il est affiché, l'état du quota.
7. `/plan` suivi d'une fonctionnalité : relisez l'artefact « Implementation Plan », commentez au moins une étape, puis approuvez avec « Proceed ».

Livrable : un court texte sur ce que vous avez observé aux étapes 2, 4 et 6, sans donnée réelle, en précisant l'outil utilisé.

---

## Glossaire

- **Agent de code** : programme qui lit, modifie et exécute du code en boucle grâce à un modèle et des outils.
- **AGENTS.md** : fichier d'instructions au format ouvert, lisible par plusieurs outils ; source unique du cours, importée par `CLAUDE.md` pour Claude Code et lue directement par Antigravity.
- **Antigravity** : application de bureau de Google d'où l'on lance, suit et relit le travail d'agents de code, distincte de l'éditeur autonome « Antigravity IDE », facultatif si l'on a déjà un éditeur comme VS Code ; second outil pris en charge par le cours, avec Claude Code.
- **Artefact** : dans Antigravity, document produit par l'agent (par exemple le plan d'implémentation) que l'on relit, commente et approuve.
- **Bac à sable (*sandbox*)** : isolation limitant les accès au système de fichiers et au réseau.
- **Cache de prompt** : relecture à tarif réduit du début inchangé des requêtes.
- **Compaction** : résumé de la conversation pour libérer du contexte.
- **Context rot** : dégradation de la qualité quand le contexte se remplit.
- **Contexte (fenêtre de)** : texte total reçu par le modèle à chaque requête.
- **Harnais (*harness*)** : tout ce qui entoure le modèle : outils, règles, contexte, vérifications.
- **Hook** : commande lancée automatiquement à un moment précis.
- **Injection de prompt** : texte malveillant glissé dans le contenu lu par l'agent.
- **Jeton (*token*)** : fragment de texte, unité de facturation.
- **MCP** : standard ouvert de connexion entre agents et services externes.
- **Plugin** : paquet qui regroupe plusieurs extensions (skills, hooks, serveurs MCP) pour réutiliser la même configuration dans plusieurs dépôts.
- **Mode de permission** : niveau global d'autonomie ; dans Claude Code : manuel, `acceptEdits`, `plan`, `auto`, `dontAsk`, `bypassPermissions` ; dans Antigravity, voir **Préréglage de permissions**.
- **Préréglage de permissions (*Permission Preset*)** : dans Antigravity, niveau global d'autonomie réglé par poste (« Request Review », « Default », « Auto », « Turbo »).
- **Quota** : volume d'usage autorisé par période ; l'offre gratuite d'Antigravity a un quota hebdomadaire.
- **Skill** : dossier d'instructions (`SKILL.md`) chargé à la demande.
- **Sous-agent** : agent secondaire à contexte isolé qui renvoie un résumé.

---

## Pour aller plus loin

- Documentation officielle de Claude Code : « Best practices », « How Claude remembers your project », « Extend Claude Code », « Manage costs effectively », et la page interactive « Explore the context window ».
- Documentation officielle d'Antigravity : « Rules », « Permissions », « Hooks » et « Plans ».
- Birgitta Böckeler, « Harness Engineering for Coding Agent Users » (martinfowler.com, avril 2026).
- Les deux études sur `AGENTS.md` (arXiv:2601.20404 et 2602.11988) : comparez leurs conditions d'expérience.
- Chapitres 3 (le craft depuis l'IA) et 8 (CI/CD) de ce support.

---

## Points non vérifiés (à signaler honnêtement)

- **Article de Lopopolo (OpenAI, 11 février 2026)** : accès refusé (403) ; formule et date reprises du programme et de `cours/sources/agentic-engineering.md`.
- **Historique d'`AGENTS.md`**, **études de 2025 sur le context rot** et **seuils 60 % et 80 %** : repris du talk de l'enseignant, non relus ou non confirmés par la documentation.
- **Interprétation des deux études sur `AGENTS.md`** : hypothèse des supports de l'enseignant ; seuls les résumés des articles ont été lus.
- **Incident Replit de juillet 2025** : cité par le programme, non revérifié.
- **Test de bout en bout du hook** : le test réel n'a pas isolé le hook de la règle de refus. Les règles `allow` du dossier de test ont été ignorées faute de confiance accordée au dossier, comme la documentation l'annonce.
- **Cursor et GitHub Copilot** : documentation lue par résumé automatique ; recontrôlez les en-têtes (`globs`, `applyTo`).
- **Tarifs au jeton**, serveur MCP Dart et Flutter, extension VS Code : non relevés ni testés.
- **Mode de démarrage « auto » et consigne du cours** : à confirmer avec l'enseignant (7.3).
- **Versions et alias** (2.1.251, 2.1.277, 2.1.283, modèles) : état du 7 octobre 2026, susceptibles de changer. L'alias `haiku` (Haiku 3.5) provient d'un résumé automatique de la page : à recontrôler.
- **Exemple de sous-agent** : description adaptée de la documentation, non recopiée mot pour mot ; la page résumée donne une formulation plus courte.
- **Droit** : l'encart RGPD n'est pas un avis juridique ; seule la définition de la CNIL est sourcée.
- **Antigravity, rien n'a été essayé** : l'application n'a pas été pilotée et `agy` n'est pas installé sur le poste de rédaction. Tout ce qui le concerne vient de la documentation officielle, lue le 29 novembre 2026 à travers un outil qui résume : chaque libellé d'interface cité (« Permission Preset », « Request Review », « Plan Review Policy », « Always Ask », « Proceed », « New Conversation », « Enable Telemetry », « AI Credit Overages », chemins des menus Settings) est à revérifier sur la page et dans l'application avant de s'y fier.
- **Antigravity, permissions** : les règles `read_file(.env)`, `write_file(test/acceptance/)`, `command(git push --force)`, `command(git push -f)` et `command(flutter pub upgrade)` sont déduites de la syntaxe et non essayées ; la documentation ne dit pas si `.env` reste protégé sous « Request Review » et « Turbo », où le bac à sable est désactivé, ni si le bac à sable vaut pour l'outil de lecture de fichiers ; l'emplacement de la portée « Shared » de `/permissions` dans `agy` n'est pas documenté.
- **Antigravity, hook de 8.3** : script vérifié sur une entrée simulée seulement ; non documentés : le code de sortie, le comportement en cas d'erreur, de sortie vide ou de délai dépassé, le dossier de lancement de la commande, la portée exacte de `allow`, une éventuelle confiance exigée pour un `hooks.json` de dépôt.
- **Antigravity, autres exemples** : la règle `trigger: glob` de 6.3 (format de la valeur de `globs`), le `mcp_config.json` de 8.1 et la liste `tools` d'un sous-agent (8.4) suivent le format des pages, sans essai ; le libellé « Add Comment » n'apparaît que dans une capture d'écran de la page « Implementation Plan », d'où sa formulation prudente en 7.1.
- **Antigravity, faits pris dans une seule page et non recoupés** : versions 2.36.0 et 1.5.16 et configuration requise ; fenêtre « jusqu'à 512 000 jetons » ; en-tête de règle obligatoire, règle mal écrite ignorée sans message, budget de 20 000 jetons, sous-dossiers non chargés et cumul sans priorité (page « Rules ») ; `/learn` ; `/nom` pour un skill ; `auto` par défaut dans `agy` depuis la 1.5.7 ; fichier `~/.gemini/antigravity-cli/settings.json` ; dossier des plugins ; renouvellement du quota AI Pro toutes les cinq heures.
- **Antigravity, non documentés dans les pages lues** : l'emplacement du niveau de réflexion dans l'application, un indicateur de contexte ou de consommation dans l'application, `/rewind` et `/resume` dans l'application, un cache de prompt, une mémoire automatique, l'emplacement et la durée de conservation des transcriptions, le chiffre du quota gratuit, l'emplacement où l'application affiche sa version.

---

## Sources

Documentation officielle de Claude Code (consultée le 7 octobre 2026) :

- How Claude Code works : https://code.claude.com/docs/en/how-claude-code-works
- Best practices : https://code.claude.com/docs/en/best-practices
- How Claude remembers your project : https://code.claude.com/docs/en/memory
- Explore the context window : https://code.claude.com/docs/en/context-window
- Model configuration : https://code.claude.com/docs/en/model-config
- Configure permissions : https://code.claude.com/docs/en/permissions
- Choose a permission mode : https://code.claude.com/docs/en/permission-modes
- Extend Claude Code : https://code.claude.com/docs/en/features-overview
- Skills : https://code.claude.com/docs/en/skills
- Subagents : https://code.claude.com/docs/en/sub-agents
- Hooks : https://code.claude.com/docs/en/hooks et https://code.claude.com/docs/en/hooks-guide
- MCP : https://code.claude.com/docs/en/mcp
- Manage costs effectively : https://code.claude.com/docs/en/costs
- Prompt caching : https://code.claude.com/docs/en/prompt-caching
- Security : https://code.claude.com/docs/en/security
- Data usage : https://code.claude.com/docs/en/data-usage
- Desktop : https://code.claude.com/docs/en/desktop
- Commands : https://code.claude.com/docs/en/commands

Documentation officielle d'Antigravity (consultée le 29 novembre 2026 ; application 2.36.0, `agy` 1.5.16) :

- Rules : https://antigravity.google/docs/rules/
- Learn : https://antigravity.google/docs/commands/learn/
- Plan : https://antigravity.google/docs/plan/
- Implementation Plan : https://antigravity.google/docs/implementation-plan/
- Artifact Review : https://antigravity.google/docs/artifact-review/
- Permissions : https://antigravity.google/docs/permissions/
- Agent settings : https://antigravity.google/docs/agent-settings/
- Settings : https://antigravity.google/docs/settings/
- Sandbox : https://antigravity.google/docs/sandbox/
- Hooks : https://antigravity.google/docs/hooks/
- Skills : https://antigravity.google/docs/skills/
- Subagents : https://antigravity.google/docs/subagents/
- MCP : https://antigravity.google/docs/mcp/
- Models : https://antigravity.google/docs/models/
- Compact : https://antigravity.google/docs/commands/compact/
- CLI, modes, conversations et référence : https://antigravity.google/docs/cli/modes/, https://antigravity.google/docs/cli/conversations/, https://antigravity.google/docs/cli/reference/
- Plans : https://antigravity.google/docs/plans/
- FAQ : https://antigravity.google/docs/faq/
- Changelog : https://antigravity.google/docs/changelog/
- Conditions d'utilisation : https://antigravity.google/terms

Autres sources :

- Böckeler, « Harness Engineering for Coding Agent Users », 2 avril 2026 : https://martinfowler.com/articles/harness-engineering.html
- Galster et coauteurs, étude sur les mécanismes de configuration : https://arxiv.org/abs/2602.14690
- Lulla et coauteurs, impact d'`AGENTS.md` sur l'efficacité : https://arxiv.org/abs/2601.20404
- Gloaguen et coauteurs, « Evaluating AGENTS.md » : https://arxiv.org/abs/2602.11988
- Cursor, règles : https://cursor.com/docs/context/rules
- GitHub, instructions de dépôt pour Copilot : https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions
- CNIL, donnée personnelle : https://www.cnil.fr/fr/definition/donnee-personnelle
- Lopopolo, OpenAI, 11 février 2026 : https://openai.com/index/harness-engineering/ (accès refusé)

Sources locales : dépôt `devoxx-2026` (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.cursor/rules/`, `.github/copilot-instructions.md`, `frontend/CLAUDE.md`, `docs/`), `cours/programme-detaille.md`, `cours/presentations/day-1/notes.html`, `cours/sources/agentic-engineering.md`, synthèse de recherche de la session. Vérifications locales : `claude --help`, `claude mcp add --help`, `flutter test --help` (Flutter 3.47.6), `jq`, `claude -p`, et le script Antigravity de 8.3 sur entrée simulée.
