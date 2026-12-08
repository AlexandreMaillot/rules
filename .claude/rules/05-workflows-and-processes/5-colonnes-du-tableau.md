---
description: APPLIQUER cette règle quand le projet suit ses tickets dans un GitHub Project, à chaque étape d'un ticket - choisi, commencé, pull request ouverte, fusionné, déployé. Colonnes - Backlog, Ready, In progress, To Deploy, In review, Done. Un ticket fusionné passe en « To Deploy », jamais directement en « Done » ; seul Alexandre le passe en « Done », après son essai.
alwaysApply: true
---

# Colonnes du tableau du projet

## Principe

Le champ `Status` du GitHub Project dit où en est chaque ticket. Un ticket fusionné n'est pas fini : il reste à déployer, puis à essayer par Alexandre.

## Parcours d'un ticket

| Moment | Colonne |
| --- | --- |
| Le ticket attend dans le backlog | `Backlog` |
| Il est choisi pour être fait (prochain travail retenu) | `Ready` |
| Le travail commence (branche ou worktree créé) | `In progress` |
| La pull request est fusionnée | `To Deploy` |
| Le build qui le contient est envoyé aux testeurs | `In review` |
| Alexandre l'a essayé | `Done` |

- À la fusion, `Closes #n` ferme le ticket et le projet le met en `Done` tout seul : le remettre en `To Deploy` aussitôt. Le ticket reste fermé, seule la colonne change.
- `Done` appartient à Alexandre : un agent n'y passe jamais un ticket à sa place.
- Exception : un ticket sans rien à déployer ni à essayer (documentation, règle, outil de développement) reste en `Done` après la fusion.

## Epic

- L'Epic suit ses Stories : `Ready` quand il est choisi, `In progress` dès qu'une de ses Stories commence.
- Il passe en `To Deploy` quand toutes ses Stories sont fusionnées, et reste ouvert.
- Il passe en `In review` une fois déployé ; il est fermé et passé en `Done` après l'essai d'Alexandre.

## Façon de faire

- Changer la colonne dans le même tour que l'événement (choix, début, fusion, déploiement), puis vérifier :
  ```bash
  gh issue view <n> --json projectItems
  ```
- Dire dans le compte rendu quels tickets ont changé de colonne.
- Si une colonne manque dans le projet, le dire à Alexandre et ne pas la créer.
- Identifiants et commandes du projet : sa mémoire (`aidd_docs/memory/backlog.md`) quand elle existe.

## Pourquoi

Un ticket fermé tombait en `Done` à la fusion, alors qu'il n'était ni déployé ni essayé : le tableau ne montrait plus ce qui restait à faire (demande d'Alexandre, 8 décembre 2026).
