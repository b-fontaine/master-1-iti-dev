# Supports de cours · Séance 2 · Git, configurer son agent, lancer le projet

Quatre chapitres pour la séance du mercredi 2 décembre 2026, huit semaines après la séance 1. La séance s'ouvre sur la remise en route des postes, la présentation des trois thèmes (diaporama `cours/presentations/themes/`) et la constitution des équipes ; c'est ensuite une séance de pratique : les diapositives (`cours/presentations/day-2/`) cadrent les ateliers, ces chapitres expliquent chaque geste et le chapitre 4 rassemble les fiches à garder sous les yeux. Chaque chapitre contient un résumé, un glossaire, des sources et une liste des points non vérifiés.

Deux agents de code sont pris en charge, Claude Code et Antigravity : chaque geste propre à l'un a son pendant pour l'autre au même endroit, et le fichier d'instructions commun est `AGENTS.md` (`CLAUDE.md` se réduit à la ligne `@AGENTS.md`, qui l'importe pour Claude Code).

| # | Chapitre | Contenu | Blocs de la séance |
|---|---|---|---|
| 1 | [Git pas à pas](01-git-pas-a-pas.md) | Modèle mental, commandes, branches, pull request, résolution de conflit dans VS Code, erreurs fréquentes | 4 et 5 |
| 2 | [Configurer son agent](02-configurer-claude-code.md) | Pour Claude Code et pour Antigravity : `AGENTS.md` (et le `CLAUDE.md` qui l'importe), refus testés, mode plan, hooks, skills, sous-agents, plugins, MCP, aperçu spec-kit ; pourquoi la configuration prime sur la consigne | 6 et 7 |
| 3 | [Démarrer le projet d'équipe](03-demarrer-le-projet-d-equipe.md) | Constitution des équipes, thèmes et rôles, création des dépôts pendant la séance, pile et couches, contexte fourni, `PROJET.md`, première PR relue, protection de `main`, `JOURNAL.md`, la suite du calendrier | 3 et 8 à 10 |
| 4 | [Les fiches de la séance](04-fiches-de-seance.md) | Fiche de remise en route du poste (reprise après huit semaines), fiche git guidée, fiche de configuration, fiche d'initialisation, checklist de PR en cinq lignes, modèle de PR, dépannage | 1, 5, 7 et 9 |

Ces chapitres ne redisent pas ceux de la séance 1 (`cours/supports/day-1/`) : ils y renvoient pour l'histoire de git (chapitre 1), Flutter (chapitre 4), le dojo et le TDD (chapitre 5), les outils agentiques, le contexte et les jetons (chapitre 6), la CI/CD et les protections de branche (chapitre 8), les patrons d'architecture (chapitre 9).

## Lecture conseillée

- Avant le vendredi 27 novembre : chapitre 4, fiche 0 (la reprise du poste en dix minutes, après huit semaines sans séance).
- Avant la séance : chapitre 1, sections 1 à 3 (le modèle mental et l'identité), et le chapitre 6 de la séance 1 si vous ne l'avez pas lu.
- Pendant la séance : le chapitre 4, fiche après fiche. C'est le seul à imprimer.
- Quand un geste coince : chapitre 1, section 9, et la fiche F.
- Après la séance : chapitre 2 (pour comprendre ce que vous avez configuré) et chapitre 3 (pour le projet).

## Ce que la séance vise

| Objectif du programme | Où le travailler |
|---|---|
| 1. Retrouver un poste opérationnel après huit semaines et savoir énoncer la règle d'or | Chapitre 4, fiche 0 |
| 2. Connaître les trois thèmes, faire partie d'une équipe constituée en séance, avec un thème, un numéro et un rôle | Diaporama des thèmes ; chapitre 3, section 2 |
| 3. Réaliser un cycle git complet et résoudre un conflit simple | Chapitre 1 ; fiche A |
| 4. Configurer son agent de code (Claude Code ou Antigravity) ; savoir ce que sont un plugin, un serveur MCP et un cadre de type spec-kit (en ressource) | Chapitre 2 ; fiche B |
| 5. Expliquer pourquoi une consigne ne suffit pas, alors qu'une permission configurée suffit, et où cette permission est rangée dans son outil | Chapitre 2, sections 1, 2 et 5 |
| 6. Dépôt d'équipe cloné et fonctionnel, contribution à `PROJET.md` et à une première PR relue et fusionnée | Chapitre 3, sections 7 à 10 ; fiches C, D et E |
| 7. Situer où ranger quoi dans le projet | Chapitre 3, sections 3 à 6 |

## Réserves

Rédigés et relus avec l'aide d'un assistant, les chapitres sont sourcés, mais **chaque chapitre signale ses points non vérifiés** en fin de document. Six réserves valent pour l'ensemble.

- **Rien n'a été essayé dans Antigravity.** Les chapitres ont été rendus valables pour deux agents de code le 29 novembre 2026. Tout ce qui concerne Claude Code a été relevé dans sa documentation et, pour les règles de refus, le skill et l'import d'`AGENTS.md`, essayé sur le poste de rédaction. Tout ce qui concerne Antigravity vient de sa documentation officielle, lue le même jour (application 2.36.0, `agy` 1.5.16) : aucun écran n'a été vu, aucun refus n'a été observé. Chaque passage concerné le dit, et le chapitre 2 en dresse la liste dans ses points non vérifiés.
- **Les outils changent vite.** L'état décrit est celui du 19 novembre 2026 (git 2.53, gh 2.100, Claude Code 2.1.325 à 2.1.328), complété le 29 novembre 2026 (Claude Code 2.1.332, documentation d'Antigravity). Les commandes git locales, les sept règles de refus et le skill ont été essayés sur le poste de rédaction (hors session interactive) ; le reste est repris de la documentation : voir les points non vérifiés de chaque chapitre. Réessayez les extraits sur la version installée avant de vous y fier.
- **Presque rien n'a été exécuté sur GitHub.** Un seul essai réel a eu lieu, le 27 novembre 2026 : le script de création des dépôts, lancé pour une équipe d'essai (numéro 99) à un seul membre, le compte de l'essai étant administrateur de l'organisation de la formation. Il a confirmé la création du dépôt depuis le modèle, la protection de `main` (push direct refusé, fusion sans approbation refusée) et la CI. Restent non vérifiés : la réception et l'acceptation d'une invitation par un étudiant (aucune n'a été créée, le délai entre le formulaire et l'invitation n'est donc pas mesuré), l'affichage du modèle de PR dans le formulaire web, les écrans de relecture et de fusion de l'interface web, les commandes `gh pr create --web`, `gh pr merge` et `gh repo create` (dépôt d'essai personnel), l'envoi d'un tag et le comportement du script avec 8 équipes. Les autres étapes qui passent par GitHub sont décrites d'après la documentation et le programme.
- **Le dépôt-modèle est vérifié sous Linux seulement.** Écrit après les chapitres, il a été relu et ses commandes exécutées le 26 novembre 2026 avec Flutter 3.50.1 (32 tests verts, `flutter analyze` sans remarque, build web ouvert dans Chrome) ; les chapitres 3 et 4 ont été alignés sur lui le même jour (Flutter 3.50 ou plus récent, `flutter upgrade` en remise en route, import `material_ui`, Gherkin français avec `# language: fr`, vraie structure de `PROJET.md`, modèle de PR en quatre rubriques). Il n'a été essayé ni sous Windows ni sous macOS. Il est publié depuis le 27 novembre 2026 dans l'organisation de la formation comme dépôt modèle (« Template repository »), et sa CI y a tourné en ligne pour la première fois : verte du premier coup, environ 3 minutes.
- **Les dates.** Le programme date la séance du mercredi 2 décembre 2026 (le calendrier a glissé : la séance était d'abord prévue le 9 octobre) ; ces chapitres ont été rédigés et vérifiés le 19 novembre 2026, puis mis à jour pour le nouveau calendrier, puis, le 26 novembre, pour le dépôt-modèle, et enfin, le 27 novembre, pour l'essai réel du script. Les dates citées sont celles du programme, qui fait foi : 27 novembre, 4, 16 et 18 décembre, soutenance le vendredi 29 janvier 2027 après-midi.
- **Un écart avec la documentation a été constaté** : avec Claude Code, la règle de refus `Read(./.env)` n'a pas, à elle seule, empêché la lecture du fichier par une commande du terminal (chapitre 2, section 5.4). Les fiches en tiennent compte.
