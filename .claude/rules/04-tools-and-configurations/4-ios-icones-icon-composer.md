---
description: iOS 26 / Xcode 26 — une icône Icon Composer (`*.icon`, format Liquid Glass) liée au projet a priorité sur le jeu `AppIcon*.appiconset` du même nom. Le gabarit Very Good Ventures en livre trois (licorne, bandeau DEV) : remplacer les PNG de l'appiconset ne suffit pas, l'app garde l'icône du gabarit.
globs:
  - "apps/*/ios/**"
  - "ios/**"
alwaysApply: false
---

# iOS — les icônes Icon Composer passent avant l'appiconset

## Règle

- Depuis Xcode 26, une icône **Icon Composer** (`Runner/AppIcons/AppIcon*.icon`, un dossier avec `icon.json` et `Assets/`), référencée dans `project.pbxproj` (`folder.iconcomposer.icon`, ajoutée aux Resources), **a priorité** sur `Assets.xcassets/AppIcon*.appiconset` du même nom (`ASSETCATALOG_COMPILER_APPICON_NAME`).
- Le gabarit Very Good Ventures (`very_good create flutter_app` / `flame_game`) livre `AppIcon.icon`, `AppIcon-dev.icon` et `AppIcon-stg.icon` : son icône (licorne, bandeau « DEV » ou « STG »). Remplacer seulement les PNG de l'appiconset **ne change rien** à l'icône sur l'iPhone.
- Quand on pose l'icône du projet, faire l'un ou l'autre, **pour chaque flavor** :
  1. retirer les `*.icon` du gabarit : supprimer le dossier `Runner/AppIcons/` et, dans `project.pbxproj`, ses `PBXFileReference`, `PBXBuildFile`, le groupe `AppIcons` et les lignes de la phase Resources ; ou
  2. refaire les `*.icon` avec l'icône du projet dans Icon Composer (version Liquid Glass), validée comme tout visuel.
- Android n'est pas concerné (pas de format `.icon`).

## Vérifier

- Après une compilation, l'icône réelle est celle de l'app compilée, pas celle des sources :
  - `ls build/ios/iphonesimulator/Runner.app | grep -i appicon`, puis ouvrir le PNG ;
  - `xcrun --sdk iphoneos assetutil --info Runner.app/Assets.car | grep -E "Flag|Logo|Environment"` : des calques `Flag`, `Logo` ou `Environment` trahissent une icône Icon Composer.
- Faire cette vérification **avant** tout envoi TestFlight ou App Store.
- iOS garde l'ancienne icône en cache : supprimer l'app de l'appareil avant de juger.
