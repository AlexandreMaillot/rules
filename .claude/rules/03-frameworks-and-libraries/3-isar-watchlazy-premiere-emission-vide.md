---
description: Isar — `watchLazy(fireImmediately: true)` émet d'abord le cache courant, souvent vide ; ne jamais y poser un verrou « appliqué une seule fois ».
globs:
  - "**/isar_firestore_cache/**/*.dart"
  - "**/lib/**/bloc/**/*.dart"
---

# Isar — ne pas verrouiller sur la première émission

`watchLazy(fireImmediately: true)` émet **immédiatement** le contenu courant du cache
local : vide au premier lancement, après un changement de base, ou pendant que la
synchronisation tourne encore.

## Règles

- Ne jamais poser un verrou sur la première émission.
- Ne verrouiller que sur une émission exploitable.
- Tester avec une première émission vide.

## ❌ Interdit

```dart
if (state.defautApplique) return state.copyWith(liste: liste);

return state.copyWith(
  liste: liste,
  selection: () => _correspondance(liste, code),
  defautApplique: true,          // posé même si `liste` est vide
);
```

La liste réelle arrive ensuite et tombe dans la branche déjà verrouillée : le défaut ne
s'applique **jamais** de toute la session. Aucune erreur, aucun log — l'écran reste
simplement sur sa valeur initiale.

## ✅ Correct

```dart
if (state.defautApplique) return state.copyWith(liste: liste);

if (liste.isEmpty && code != null) {
  return state.copyWith(liste: liste);   // pas de verrou sur une liste vide
}

return state.copyWith(
  liste: liste,
  selection: () => _correspondance(liste, code),
  defautApplique: true,
);
```

## Test de garde obligatoire

```dart
whenListen(stream, Stream.fromIterable([<Secteur>[], [secteurReel]]));
```

Un `blocTest` qui émet une liste **déjà peuplée** en première valeur passe au vert avec le
bug en place. C'est l'angle mort qui laisse passer cette régression.

## Portée

Vaut pour tout « appliquer un défaut une seule fois » branché sur un stream de cache
local : présélection de filtre, sélection initiale, hydratation d'un formulaire.
