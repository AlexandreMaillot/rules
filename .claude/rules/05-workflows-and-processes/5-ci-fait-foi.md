---
description: Quand le projet a une CI (GitHub Actions), c'est elle qui fait foi pour la validation complète. Les agents ne relancent pas toute la suite en local : ils testent ce qu'ils changent, poussent et continuent sans attendre ; le verdict de la CI est lu une fois, à la fin, avant la fusion. Pas de fusion sans CI verte sur le dernier commit.
alwaysApply: true
---

# La CI fait foi

## Règle

Le projet a une CI quand `.github/workflows/` contient un workflow de validation, par exemple un appel au workflow réutilisable `AlexandreMaillot/ci-flutter`. Dans ce cas :

1. **L'exécutant** ne lance en local que les tests de ce qu'il change : le fichier de test de l'unité modifiée, le paquet touché, l'analyse des fichiers modifiés. Il pousse ensuite sa branche et **passe à la phase suivante sans attendre la CI**. Le verdict se lit **une seule fois, quand tout le travail est poussé**, avant la relecture et la fusion :
   ```bash
   scripts/verdict-ci.sh <branche>
   ```
   Si la CI est rouge, il corrige à partir des seules lignes en échec, pousse et relit le verdict. Le travail n'est fini que lorsque la CI est verte. Il lit le verdict plus tôt seulement quand une phase suivante dépend d'un point que seule la CI vérifie.
   Quand la CI du projet ne tourne que sur les pull requests (voir `CLAUDE.md`), c'est l'ouverture de la PR, en brouillon, qui lance la validation ; sans PR, il la lance à la main (`gh workflow run <workflow> --ref <branche>`).
   Le verdict porte sur le **dernier commit qui touche autre chose que les chemins ignorés par la CI** (documentation : `**/*.md`, `docs/**`, `.claude/**`, `aidd_docs/**`, qui ne lancent pas d'exécution) ; tant que la dernière exécution ne contient pas ce commit, `verdict-ci.sh` répond « EN ATTENTE ».
2. **Le contrôleur** (relecture indépendante) part du verdict de la CI sur le commit à contrôler. Il ne relance en local que pour **reproduire un échec** ou **vérifier un point précis** (un scénario, un calcul, une mesure). Sa relecture porte sur le sens : spec, maquette, règles, risques.
3. **Aucune fusion** sans CI verte sur le **dernier commit** de la branche qui touche du code, après fusion de la branche principale. Le verdict (lien de l'exécution) est cité dans la PR.
4. **Les mesures coûteuses** ne passent pas par la CI tant qu'elle ne les fait pas : captures sur appareil, build signé, envoi sur un store. Elles restent des étapes à part.
5. **Ce que la CI exclut** (liste dans `CLAUDE.md`, par exemple des tests de golden) reste à jouer en local quand on touche ce domaine.

Si le projet **n'a pas de CI**, ou si la CI est en panne : validation complète en local, comme avant. Dire pourquoi dans le rapport.

## Quand GitHub Actions ne peut pas tourner (plus de minutes)

Signes : une exécution reste `queued` plus de 10 minutes ; GitHub affiche une erreur de facturation ou de plafond de dépense ; Alexandre le dit.

- Une exécution rouge en quelques secondes, sans aucune étape, n'est pas un échec du code : `gh run view --log-failed` ne rend rien, la cause se lit dans l'annotation du job (`gh api repos/<dépôt>/check-runs/<id du job>/annotations`).
- Une exécution `queued` avec zéro job : regarder <https://www.githubstatus.com> (composant Actions) avant d'attendre.

Dans ce cas :

1. **Ne rien relancer sur GitHub** (ni `gh workflow run`, ni nouvelle poussée pour déclencher) et annuler les exécutions en attente de la branche : `gh run cancel <id>`.
2. **Jouer le verdict local une seule fois**, quand tout le travail est poussé, sur le dernier commit, arbre de travail propre. Si le projet a un script de verdict local, c'est lui :
   ```bash
   scripts/verdict-local.sh
   ```
   Sinon, les contrôles de la CI un par un, dans l'ordre du workflow. Le verdict local joue aussi ce que la CI exclut (tests Flutter hors `main`, goldens).
3. **Écrire le verdict dans la PR** : le commit validé et la sortie du script (une ligne par étape, étapes sautées dites). Il remplace le lien de l'exécution.
4. **La fusion** se fait sur ce verdict local vert, avec l'accord d'Alexandre. Une étape sautée ou en échec est dite, jamais passée sous silence.
5. Pendant le travail, rien ne change : l'exécutant ne teste que ce qu'il modifie ; la suite complète ne tourne en local qu'à la fin.
6. Dès que la CI tourne à nouveau, elle fait foi comme avant.

## Dans un brief d'agent

> La CI fait foi (règle `5-ci-fait-foi`) : teste en local seulement ce que tu changes, pousse à chaque phase et continue sans attendre la CI. À la fin, rends-moi la sortie de `scripts/verdict-ci.sh <branche>` sur le dernier commit. Ne relance pas toute la suite en local.

## Pourquoi

Relancer la validation complète en local 5 à 10 fois par lot sature la machine (mémoire, swap, émulateurs qui ne répondent plus) et coûte des tokens à lire de longues sorties. Les runners de la CI font le même travail sans IA, en parallèle du poste de travail. Les agents lisent un verdict court et gardent leur jugement pour la relecture. Décidé par Alexandre le 4 décembre 2026. Attendre la CI à chaque phase coûtait environ 20 minutes par phase : le verdict se lit une fois, avant la fusion (7 décembre 2026). Le même jour, les minutes de GitHub Actions ont manqué (938 consommées en deux jours) : le verdict local prend le relais, une fois, à la fin.
