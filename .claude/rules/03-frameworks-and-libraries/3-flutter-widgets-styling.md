---
description: APPLIQUER ces contraintes de style LORS de la création de widgets Flutter
globs: apps/*/lib/**/*.dart
paths:
  - "apps/*/lib/**/*.dart"
alwaysApply: true
---

Widgets natifs:
- Utiliser AU MAXIMUM les widgets natifs de Flutter
- Privilégier les widgets Material ou Cupertino
- Éviter les widgets custom quand une alternative native, réglée par le thème, suffit
- Composer les widgets natifs pour créer des patterns

Widgets adaptatifs:
- Utiliser la version .adaptive() dès qu'elle existe, sauf si le projet a un composant commun pour cet élément
- Exemples: CircularProgressIndicator.adaptive(), Switch.adaptive(), Slider.adaptive()
- Assurer la cohérence visuelle iOS/Android automatiquement
- Préférer l'adaptabilité native aux widgets custom

Styling et thème:
- INTERDIRE les styles custom inline
- Utiliser exclusivement le thème de l'application
- Accéder au thème via `Theme.of(context)`
- Utiliser les propriétés du thème (colorScheme, textTheme, etc.)
- S'applique à tout fichier d'interface : page, vue, carte, champ, dialogue, fenêtre du bas

Où régler le style, dans cet ordre:
1. Le thème sait dessiner l'élément (bouton, champ, case, carte, dialogue, fenêtre du bas, barre d'avancement…) : le régler UNE SEULE FOIS dans le `ThemeData` (`filledButtonTheme`, `inputDecorationTheme`, `checkboxTheme`, `cardTheme`, `bottomSheetTheme`…)
2. Le thème ne sait pas le dessiner (forme d'un interrupteur, dégradé, dessin propre à la marque) : créer UN composant commun, qui lit ses valeurs dans le thème, et l'utiliser partout
3. Jamais dans un écran : un réglage local passe devant le thème, et l'écran ne suit plus quand le thème change

- INTERDIRE de passer couleur, forme, bordure, élévation ou `styleFrom` à un élément que le thème dessine, même avec une couleur lue dans le thème
- Un défaut de style se corrige dans le thème ou le composant commun, jamais écran par écran
- Une variante (action destructive, élément choisi) est un composant commun nommé, pas un réglage recopié
- La mise en page (espacement, alignement, largeur) reste dans l'écran
- Ajouter un test qui échoue quand un écran règle lui-même ce que le thème dessine

Espacements obligatoires:
- Utiliser UNIQUEMENT des multiples de 5
- Valeurs autorisées: 5, 10, 15, 20, 25, 30, etc.
- INTERDIRE: 8, 12, 16, 24, 32, etc.
- Remplacer 16 par 15, 8 par 10, 24 par 25

Interdictions strictes:
- Pas de nombres magiques dans le code
- Pas de valeurs hardcodées non multiples de 5
- Pas de styles inline (color, fontSize, etc.)
- Pas de widget custom pour ce que le thème sait dessiner

Constantes d'espacement:
- Créer des constantes si réutilisation
- Nommer explicitement (ESPACEMENT_PETIT, ESPACEMENT_MOYEN)
- Utiliser des constantes de classe ou globales
- Documenter l'usage des constantes

Exemples corrects:
```dart
const SizedBox(height: 5)
const SizedBox(height: 10)
const SizedBox(height: 15)
const SizedBox(height: 20)
padding: EdgeInsets.all(15)
const CircularProgressIndicator.adaptive()
const Switch.adaptive(value: true, onChanged: null)
const Slider.adaptive(value: 0.5, onChanged: null)

// Réglé une fois, dans le thème
ThemeData(
  cardTheme: CardThemeData(color: colorScheme.surfaceContainer),
)

// Dans l'écran : aucun réglage de style
Card(child: contenu)
```

Exemples interdits:
```dart
const SizedBox(height: 8)   // Utiliser 10
const SizedBox(height: 16)  // Utiliser 15
padding: EdgeInsets.all(24) // Utiliser 25
const CircularProgressIndicator()  // Utiliser .adaptive()
const Switch(value: true, onChanged: null)  // Utiliser .adaptive()
Card(color: colorScheme.surfaceContainer)  // Régler `cardTheme`
FilledButton(style: FilledButton.styleFrom(...))  // Régler `filledButtonTheme`
```
