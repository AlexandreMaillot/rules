---
description: Firestore — `set(objetTypé)` remplace le document entier et efface silencieusement tout champ absent du modèle Dart.
globs:
  - "**/lib/**/*_api.dart"
  - "**/lib/**/repository/**/*.dart"
  - "**/lib/**/depots/**/*.dart"
---

# Firestore — `set()` efface les champs que le modèle ignore

`set()` sans `merge` **remplace le document entier**. Tout champ présent en base mais
absent du modèle Dart disparaît, sans erreur ni log.

## Règles

- Ne jamais `set(objetTypé)` sur un document écrit par plusieurs sources.
- Préférer `update()` avec les seuls champs modifiés.
- Sinon `set(..., SetOptions(merge: true))`.
- Le read-modify-write ne protège pas.

## ❌ Interdit

```dart
final membre = await getById(uidMember);
await firestore.doc(uidMember).set(
      membre.copyWith(indexList: membre.indexList.copyWith(idOrder: 12)),
    );
```

Le `getById` donne l'illusion de préserver l'existant : la donnée transite par le modèle,
qui **perd tout ce qu'il ne déclare pas**. Un seul champ à modifier, tout le document
réécrit.

## ✅ Correct

```dart
await firestore.doc(uidMember).update({'indexList.idOrder': 12});
```

## Quand le modèle est incontournable

```dart
await firestore.doc(uidMember).set(membre.copyWith(...), SetOptions(merge: true));
```

## Symptôme

Un champ « disparaît tout seul » entre deux consultations de la console, et `updatedDate`
porte une écriture récente de l'app. C'est toujours cette règle.

Cas typiques de champs perdus :

- champ ajouté à la main en console par l'exploitant ;
- champ écrit par une API externe qui alimente Firestore en direct ;
- champ ajouté au modèle sur **une seule ligne de version** — l'autre ligne continue de
  l'effacer à chaque écriture.

## Détection

```bash
grep -rn "\.set(" --include="*_api.dart" apps/*/lib apps/*/packages/*/lib
```

Pour chaque occurrence : le document peut-il contenir un champ hors modèle ? Si oui,
passer en `update()` ou en `merge: true`.
