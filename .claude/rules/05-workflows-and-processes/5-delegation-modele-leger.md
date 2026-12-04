---
description: Les tâches les plus basiques et vérifiables vont à un modèle léger (agent tache-basique, Haiku), lancées au moins deux fois et comparées. Jamais le code métier, les plans, les contrôles ni les fusions.
alwaysApply: true
---

# Délégation à un modèle léger

## Règle

1. **Ce qui peut partir sur un modèle léger** (agent `tache-basique`, `model: haiku`) : seulement les tâches **les plus basiques**, dont **un test ou une vérification simple montre le résultat**.
   - Lire un verdict de CI, résumer un échec.
   - Traduire des textes i18n, puis valider par la génération des traductions et les tests.
   - Chercher dans le code en lecture seule.
   - Mettre en forme un compte rendu ou une ligne de journal à partir de faits fournis.
   - Faire une passe mécanique de règles (lint, API dépréciées, noms).
2. **Lancer au moins deux fois** la même tâche et comparer les sorties.
   - Si les sorties diffèrent, si la vérification échoue ou si la réponse est `HORS PÉRIMÈTRE`, refaire la tâche sur le modèle principal.
3. **Jamais sur un modèle léger** : le code métier ou déterministe, les plans, l'exécution d'un lot, les contrôles indépendants, les fusions, les actions externes (push, PR, déploiement).
4. **Le dire dans le compte rendu du lot** : quelles tâches sont parties sur le modèle léger, et le résultat de la comparaison.

## Dans un brief d'agent

> Tâche basique et vérifiable : agent `tache-basique`. Lance-la deux fois, compare, et termine par la vérification demandée.

## Pourquoi

Une mesure sur deux lots a montré que plus de 90 % du coût en tokens vient du contexte relu par les longs agents. Confier les tâches simples à un modèle léger réduit ce coût. La double exécution et la vérification évitent les erreurs subtiles. Décidé par Alexandre le 4 décembre 2026.
