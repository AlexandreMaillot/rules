---
paths:
  - "**/lib/**/*.dart"
---

# Flutter — pas de `FutureBuilder` par item dans une liste scrollable

Une tuile bâtie sur un `FutureBuilder` change de hauteur entre deux frames et rend le scroll saccadé dans un seul sens.

## Règle

- Enrichir la liste en batch dans le bloc.
- Tuiles synchrones, jamais de `FutureBuilder` par ligne.
- Si inévitable : mémoriser le résultat, pas le `Future`.
- Réinjecter ce résultat via `initialData:`.
- Placeholder à hauteur stable, sauf tuile repliable.

## Pourquoi

`FutureBuilder` ne livre jamais la donnée à la première frame, même `Future` déjà résolu : il s'abonne dans `initState`, le callback part au microtask suivant. Chaque tuile recyclée passe donc une frame à `snapshot.data == null` et rend le loader (~40 px) au lieu de la carte (110-130 px).

Le symptôme est **asymétrique**, ce qui rend le diagnostic difficile :

- **scroll vers le bas** — les tuiles réapparaissent *après* l'ancre de layout du viewport ; une hauteur fausse en dessous ne décale pas l'affiché → fluide, pixel par pixel ;
- **scroll vers le haut** — elles réapparaissent *avant* l'ancre ; la hauteur passe de ~40 à ~130 à la frame suivante, repousse le contenu visible et force une correction du `scrollOffset` → défilement « bloc par bloc ».

Aucune erreur, aucun log : seul le ressenti utilisateur le révèle.

## Cacher le résultat, pas le Future

Un cache `Map<String, Future<T>>` évite de relancer le calcul mais **pas** la frame `null` : le bug persiste. Cacher le résultat résolu :

```dart
final Map<String, Future<Item>> _futureCache = {};
final Map<String, Item> _resultatCache = {};

Future<Item> _getOrCreateFuture(...) => _futureCache.putIfAbsent(
      key,
      () => state.afficheAvecRemiseEtPromoEtVerifStock(...).then((itemTransforme) {
        _resultatCache[key] = itemTransforme;
        return itemTransforme;
      }),
    );

FutureBuilder(
  future: widget.transformedItemFuture,
  initialData: widget.itemDejaTransforme,
  builder: (context, snapshot) { ... },
);
```

## Placeholder : uniquement si la tuile ne peut pas se replier

⚠️ Réserver la hauteur cible n'est valable que si la tuile occupera bien cette hauteur une fois chargée. Une tuile qui se replie à `SizedBox()` (filtre stock / promo / remise / prestation appliqué **après** résolution) produirait une correction `130 → 0`, pire que le `40 → 0` d'origine.

```dart
if (item == null) {
  if (_tuileDisparaitraApresChargement(state)) {
    return const SizedBox.shrink();
  }

  return SizedBox(
    height: widget.item.urlPhoto == null
        ? _hauteurTuileArticleSansImage
        : _hauteurTuileArticleAvecImage,
    child: const Center(child: CircularProgressIndicator.adaptive()),
  );
}
```

Les hauteurs sont des constantes privées nommées, jamais des nombres magiques (cf. `1-clean-code.md`).

## Limite

Si la saccade persiste au tout premier scroll (cache froid), les hauteurs réelles s'écartent des constantes → passer par `prototypeItem` ou `itemExtent` sur le `ListView`.

## Référence

- Voir aussi `3-flutter-listview-separated.md`, `01-widget-extraction.md`.
