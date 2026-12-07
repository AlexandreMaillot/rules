# Avant toute fusion : `main` à jour et tout récupéré

## Règle

Avant **chaque** fusion (`gh pr merge`, `git merge`, `git rebase` sur la
branche principale, fusion d'une pile de PR), vérifier dans l'ordre, et
s'arrêter au premier contrôle qui échoue :

1. **Tout récupérer** : `git fetch --all --prune` (branches et étiquettes
   distantes, branches supprimées nettoyées).
2. **`main` local = `main` distant** : `git rev-parse main origin/main` donne
   deux fois le même commit. Sinon `git pull --ff-only` sur `main` (dans un
   worktree si un autre agent travaille dans le dépôt principal) ; un échec
   du fast-forward veut dire que `main` local a divergé : s'arrêter et le
   signaler.
   Exception, quand l'avance est refusée parce qu'une autre session a des
   fichiers modifiés dans le dépôt principal (`would be overwritten`) : ce
   n'est pas une divergence. Ne rien toucher en local, faire les contrôles
   suivants contre `origin/main`, fusionner sur GitHub et signaler à
   Alexandre que `main` local reste en retard.
3. **La branche à fusionner contient le dernier `main`** :
   `git merge-base --is-ancestor origin/main <branche>` sort 0. Sinon,
   rebaser ou fusionner `origin/main` dans la branche, relancer analyse et
   tests, pousser, puis recommencer au point 1.
   Exception, quand `main` a reçu des commits **pendant la CI** de la
   branche : la fusion est admise sans refusionner ni relancer si GitHub dit
   `MERGEABLE` et `CLEAN`, que la CI de la branche est verte et que les
   commits arrivés ne touchent **aucun fichier** modifié par la branche
   (`git diff --name-only <branche>...origin/main` comparé à
   `git diff --name-only origin/main...<branche>`). Un seul fichier commun :
   pas d'exception. Annoncer l'écart à Alexandre avant de fusionner.
   Une PR qui ne contient que de la documentation ne lance aucune CI :
   l'exception ne s'applique pas, fusionner `origin/main` dans la branche,
   pousser, puis recommencer au point 1.
4. **Rien d'oublié en local** : `git status` propre sur la branche,
   `git log origin/<branche>..<branche>` vide (tout est poussé), aucune
   remise (`git stash list`) qui concerne la branche.
5. **Pile de PR** : la branche de base de la PR est elle aussi récupérée et
   à jour ; appliquer ensuite `5-gh-pr-merge-stack-delete-branch`.
6. **GitHub d'accord** : `gh pr view <n> --json mergeable,mergeStateStatus,statusCheckRollup`
   → `MERGEABLE`, état `CLEAN` (pas `BEHIND`, `DIRTY` ni `UNKNOWN` : attendre
   quelques secondes et relire), vérifications vertes.

Dire à Alexandre, avant de fusionner, le commit de `origin/main` vérifié et
le résultat de chaque contrôle.

## Branche longue et agents en parallèle

- Quand d'autres agents fusionnent dans `main` pendant un lot, fusionner
  `origin/main` dans la branche **tôt et souvent** (après chaque PR arrivée),
  pas seulement à la fin : un retard de plusieurs PR donne des dizaines de
  conflits de sens (vécu : six PR arrivées pendant un lot,
  47 puis 27 conflits).
- Revérifier `git merge-base --is-ancestor origin/main HEAD` **juste avant
  de lancer la relecture finale**, pas seulement avant la fusion.
- Une suppression transverse (classe, réglage, fichier utilisé ailleurs)
  peut passer la fusion sans conflit textuel et casser la compilation de
  l'autre branche. Après la fusion, prévenir
  l'autre agent par un mot listant ces suppressions et les fichiers à
  reprendre.
- Mesurer les conflits d'une autre branche sans y toucher :
  `git merge-tree --write-tree --name-only origin/main <branche>`.
- Avancer `main` local sans le checkout (s'il n'est ouvert dans aucun
  worktree) : `git fetch origin main:main` (refuse un non fast-forward).

## Pourquoi

Fusionner sur un `main` local en retard ou sans avoir tout récupéré fait
perdre ou écraser le travail d'un autre agent ou d'une autre machine, et
fait passer des conflits sans qu'on les voie. Demandé par Alexandre le
3 décembre 2026, pour toutes les fusions à venir.

## Dans un brief d'agent qui fusionne

> Avant toute fusion : `git fetch --all --prune`, `main` local égal à
> `origin/main`, branche contenant `origin/main`, tout poussé, PR
> `MERGEABLE` / `CLEAN` (règle `5-verifier-main-avant-fusion`).
