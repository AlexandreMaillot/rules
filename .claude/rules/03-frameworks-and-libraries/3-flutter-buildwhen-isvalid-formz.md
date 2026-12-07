---
paths:
  - "**/lib/**/*.dart"
---

# Flutter — `buildWhen` doit couvrir tous les champs qui alimentent `bloc.isValid`

Un `BlocBuilder` qui pilote l'état actif/inactif d'un widget via `bloc.isValid` (FormzMixin) doit surveiller dans son `buildWhen` **chaque** champ du state listé dans `get inputs`, pas seulement `status`.

## Pourquoi

`bloc.isValid` (FormzMixin) recalcule sa valeur à partir des `inputs` du bloc. Si le `buildWhen` ne compare que `status`, un changement d'input qui rend le formulaire valide **n'émet pas** de rebuild : le widget reste figé dans son état précédent (bouton grisé `onPressed: null`) alors que `isValid == true`. Aucune erreur, aucun log — bug silencieux.

Exemple : un bouton de confirmation avec `buildWhen: (p, c) => p.status != c.status`, dont `onPressed` dépend de `isValid`, lui-même vrai seulement quand un champ sélectionné est non nul. Sélectionner la valeur émet un `copyWith` sans changer `status` → bouton jamais réactivé.

## Règle

- `buildWhen` compare `status` **et** chaque `FormzInput` de `get inputs`.
- Les champs comparés doivent être dans les `props` Equatable du state (sinon `!=` ne détecte rien).
- Comparer l'état complet dont dépend le rendu, jamais un sous-champ partiel.

## ✅ Correct

```dart
BlocBuilder<LoadingBloc, LoadingState>(
  buildWhen: (previous, current) =>
      previous.status != current.status ||
      previous.vehiculeSelected != current.vehiculeSelected,
  builder: (context, state) => SubmitButton(
    onPressed: state.status.isNotInProgress &&
            context.read<LoadingBloc>().isValid
        ? () => context.read<LoadingBloc>().add(const LoadingValideStock())
        : null,
    child: Text(l10n.confirmLoadingButton),
  ),
)
```

## ❌ Interdit

```dart
// isValid dépend de vehiculeSelected, mais buildWhen ne surveille que status
buildWhen: (previous, current) => previous.status != current.status,
```

## Alternative acceptable

Omettre `buildWhen` (rebuild à chaque état) quand le coût de reconstruction du widget est négligeable.
