---
description: APPLIQUER cette règle quand un besoin, un lot de retours ou un projet doit devenir des tickets dans GitHub - un sujet devient un Epic rédigé, ses User Stories, un milestone, un ticket parent et ses sous-tickets. Rien n'est créé dans GitHub sans l'accord d'Alexandre.
alwaysApply: true
---

# Découpage d'un besoin en Epics, milestones et Stories

## Principe

Un besoin ne devient jamais des tickets en vrac. Chaque sujet suit le même chemin : il est clarifié, rédigé dans le dépôt, puis créé dans GitHub sous la forme d'un Epic, de son milestone et de ses Stories.

## Parcours

1. **Recueillir** : noter tous les sujets dans un seul fichier de cadrage, `aidd_docs/tasks/<aaaa_mm>/<aaaa_mm_jj>_<sujet>/brainstorm.md` (skill `01-brainstorm`), un point numéroté par sujet.
2. **Clarifier un point à la fois**, dans l'ordre du fichier : poser les questions ouvertes, proposer un récapitulatif, attendre l'accord d'Alexandre, puis mettre à jour le fichier de cadrage.
3. **Rédiger l'Epic** du point (skill `07-epic`) dans `aidd_docs/backlog/epics/<slug>.md` : valeur attendue, ce qui est inclus et exclu, preuve de réussite, dépendances et hypothèses.
4. **Rédiger ses Stories** (skill `02-user-stories`) dans `aidd_docs/backlog/stories/<slug>.md`, ordonnées, chacune avec ses critères d'acceptation, son `parent` (l'Epic) et ses `depends_on`.
5. **Créer dans GitHub**, après l'accord d'Alexandre sur l'Epic et ses Stories (skill `04-issue-create`) :
   - un milestone par Epic, nommé `<Thème> · <titre court>` ;
   - un ticket parent `Epic · <titre>` ;
   - un sous-ticket par Story, `[Story <n>] <titre>`, rattaché au ticket parent ;
   - le même milestone sur le parent et sur chaque sous-ticket ;
   - tous ajoutés au GitHub Project du dépôt, quand il en a un.
6. **Vérifier**, puis passer au point suivant.

## Règles

- Un point = un Epic = un milestone. Un sujet trop gros se coupe en deux points, pas en un Epic à tiroirs.
- Avant d'écrire une Story, chercher dans le code ce qui existe déjà sur le sujet et le citer.
- Chaque ticket cite en référence le fichier de cadrage et son fichier d'Epic ou de Story.
- Pendant ce travail, ne toucher ni au code ni aux documents de référence du projet : seuls `aidd_docs/` et GitHub changent.
- Un sujet mis en attente reste dans le fichier de cadrage, marqué comme tel, sans Epic ni ticket.
- Une décision qui change un Epic déjà créé se reporte dans son fichier et dans ses tickets, pas seulement dans la conversation.

## Façon de faire

```bash
# Milestone
gh api repos/{owner}/{repo}/milestones -f title="<Thème> · <titre court>"

# Ticket parent, puis une Story
gh issue create --title "Epic · <titre>" --milestone "<Thème> · <titre court>" --body-file <fichier>
gh issue create --title "[Story 1] <titre>" --milestone "<Thème> · <titre court>" --body-file <fichier>

# Rattacher la Story au parent
gh api repos/{owner}/{repo}/issues/<parent>/sub_issues \
  -F sub_issue_id="$(gh api repos/{owner}/{repo}/issues/<story> --jq .id)"

# Vérifier
gh api repos/{owner}/{repo}/issues/<parent>/sub_issues --jq '.[].number'
```

- Ajouter au GitHub Project : `gh issue create --project "<titre>"` demande le droit `project` (`gh auth refresh -s project`).
- Dire dans le compte rendu les numéros créés : milestone, ticket parent, sous-tickets.

## Pourquoi

Des retours d'essais ont été transformés ainsi, point par point, en Epics suivis dans GitHub : chaque sujet garde sa décision écrite, son périmètre et ses tickets regroupés, au lieu d'une liste de tickets sans lien (demande d'Alexandre, 8 décembre 2026).
