---
description: Quand le projet a une CI (GitHub Actions), c'est elle qui fait foi pour la validation complète. Les agents ne relancent pas toute la suite en local : ils testent ce qu'ils changent, poussent, puis lisent le verdict de la CI. Pas de fusion sans CI verte sur le dernier commit.
alwaysApply: true
---

# La CI fait foi

## Règle

Le projet a une CI quand `.github/workflows/` contient un workflow de validation, par exemple un appel au workflow réutilisable `AlexandreMaillot/ci-flutter`. Dans ce cas :

1. **L'exécutant** ne lance en local que les tests de ce qu'il change : le fichier de test de l'unité modifiée, le paquet touché, l'analyse des fichiers modifiés. Il pousse ensuite sa branche et lit le verdict de la CI :
   ```bash
   scripts/verdict-ci.sh <branche>
   ```
   Si la CI est rouge, il corrige à partir des seules lignes en échec, pousse et relit le verdict. La phase n'est finie que lorsque la CI est verte.
   Le verdict porte sur le **dernier commit qui touche autre chose que les chemins ignorés par la CI** (documentation : `**/*.md`, `docs/**`, `.claude/**`, `aidd_docs/**`, qui ne lancent pas d'exécution) ; tant que la dernière exécution ne contient pas ce commit, `verdict-ci.sh` répond « EN ATTENTE ».
2. **Le contrôleur** (relecture indépendante) part du verdict de la CI sur le commit à contrôler. Il ne relance en local que pour **reproduire un échec** ou **vérifier un point précis** (un scénario, un calcul, une mesure). Sa relecture porte sur le sens : spec, maquette, règles, risques.
3. **Aucune fusion** sans CI verte sur le **dernier commit** de la branche qui touche du code, après fusion de la branche principale. Le verdict (lien de l'exécution) est cité dans la PR.
4. **Les mesures coûteuses** ne passent pas par la CI tant qu'elle ne les fait pas : captures sur appareil, build signé, envoi sur un store. Elles restent des étapes à part.
5. **Ce que la CI exclut** (liste dans `CLAUDE.md`, par exemple des tests de golden) reste à jouer en local quand on touche ce domaine.

Si le projet **n'a pas de CI**, ou si la CI est en panne : validation complète en local, comme avant. Dire pourquoi dans le rapport.

## Dans un brief d'agent

> La CI fait foi (règle `5-ci-fait-foi`) : teste en local seulement ce que tu changes, pousse, puis rends-moi la sortie de `scripts/verdict-ci.sh <branche>`. Ne relance pas toute la suite en local.

## Pourquoi

Relancer la validation complète en local 5 à 10 fois par lot sature la machine (mémoire, swap, émulateurs qui ne répondent plus) et coûte des tokens à lire de longues sorties. Les runners de la CI font le même travail sans IA, en parallèle du poste de travail. Les agents lisent un verdict court et gardent leur jugement pour la relecture. Décidé par Alexandre le 4 décembre 2026.
