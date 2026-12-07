# `copyWith` — sentinelle obligatoire pour pouvoir vider un champ

Un `copyWith` en `champ ?? this.champ` ne peut pas remettre un champ à `null`.

- `copyWith(champ: null)` = « ne change rien ».
- Aucune erreur, aucun log : no-op silencieux.
- Sentinelle `T? Function()? champ` pour tout champ purgeable.
- Sentinelle réservée aux champs qu'on vide réellement.

## ❌ Interdit

```dart
Releve copyWith({List<String>? cheminPhotos}) =>
    Releve(cheminPhotos: cheminPhotos ?? this.cheminPhotos);

// L'appelant croit purger, il ne se passe rien.
releve.copyWith(cheminPhotos: null);
```

## ✅ Obligatoire

```dart
Releve copyWith({List<String>? Function()? cheminPhotos}) =>
    Releve(
      cheminPhotos:
          cheminPhotos != null ? cheminPhotos() : this.cheminPhotos,
    );
```

| Appel | Effet |
| --- | --- |
| `copyWith()` | champ conservé |
| `copyWith(cheminPhotos: () => null)` | champ vidé |
| `copyWith(cheminPhotos: () => liste)` | champ remplacé |

## Portée

Le pattern vaut pour les states de blocs comme pour les **modèles de domaine**.

Ne pas l'appliquer à tous les champs nullables : seulement à ceux qu'un
appelant a réellement besoin de remettre à `null`. Sinon le bruit l'emporte
sur le signal.


## Détection dans un diff

Un `copyWith(<champ>: null)` ou `copyWith(<champ>: cond ? x : null)` sur un
modèle dont le `copyWith` utilise `??` → no-op à corriger.
