---
description: Isar — tout `.or()` doit être encapsulé dans un `.group()`, sinon il scinde toute l'expression et la requête devient silencieusement fausse.
globs:
  - "**/isar_firestore_cache/**/*.dart"
  - "**/*_isar_cache_repository.dart"
---

# Isar — `.or()` toujours dans un `.group()`

Les filtres chaînés d'une requête Isar sont des **ET**. Un `.or()` chaîné directement ne s'applique pas au prédicat adjacent : il scinde **toute** l'expression en deux branches.

## Règles

- Encapsuler chaque `.or()` dans un `.group((q) => …)`.
- Un `.or()` chaîné hors `group()` est interdit.
- Grouper l'alternance, puis chaîner les filtres communs.
- Relire toute requête contenant `.or()` avant merge.

## ❌ Interdit

```dart
.member((q) => q.uidEqualTo(uidMember))
.typeEqualTo(DocumentType.deliveryOrder)
.or()
.typeEqualTo(DocumentType.invoice)
.createdDateGreaterThan(dateChargement)
.group((q) => q.stateEqualTo(StateDocument.delivered))
```

Expression réellement évaluée :

```
(member == X ET type == deliveryOrder)
OU
(type == invoice ET createdDate > date ET (state == delivered))
```

→ tous les bons de livraison du membre **sans filtre de date ni d'état**, plus les factures **de tous les membres**.

## ✅ Correct

```dart
.member((q) => q.uidEqualTo(uidMember))
.group(
  (q) => q
      .typeEqualTo(DocumentType.deliveryOrder)
      .or()
      .typeEqualTo(DocumentType.invoice),
)
.createdDateGreaterThan(dateChargement)
.group((q) => q.stateEqualTo(StateDocument.delivered))
```

## Détection

- Aucune erreur, aucun log : la requête renvoie simplement un jeu trop large ou trop étroit.
- Les tests unitaires sur les méthodes de mapping ne l'attrapent pas.
- Grep de contrôle : `grep -rn "\.or()" --include="*_isar_cache_repository.dart"` puis vérifier que chaque occurrence est bien à l'intérieur d'un `group(`.
