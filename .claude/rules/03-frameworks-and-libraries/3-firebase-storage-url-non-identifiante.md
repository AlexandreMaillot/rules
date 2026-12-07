# Firebase Storage — l'URL n'identifie pas le fichier

Le `token` d'une URL de téléchargement change à chaque upload.

- Deux URLs du même objet ne sont jamais égales.
- Ne jamais dédupliquer sur l'URL entière.
- Comparer le chemin Storage, pas l'URL.
- Nommer les objets de façon déterministe.
- Un upload asynchrone doit être idempotent, pas conditionnel.

## ❌ Interdit

```dart
// Nom neuf à chaque rejeu → second objet Storage.
final nom = '${_uuid.v4()}.jpg';

// Le token diffère → la garde ne matche jamais → doublon.
if (urlsExistantes.contains(nouvelleUrl)) return;
```

## ✅ Obligatoire

```dart
// Nom déterministe : le même fichier vise toujours le même objet.
static String nomFichierStorage(String cheminLocal) =>
    cheminLocal.split('/').last;

// Comparaison sur le chemin Storage, token exclu.
static bool urlCorrespondAuFichier({
  required String url,
  required String nomFichier,
}) {
  final chemin = Uri.decodeComponent(url.split('?').first);
  return chemin.endsWith('/$nomFichier');
}
```

## Idempotence, pas condition

Une garde « ne pas réuploader si le serveur a déjà l'URL » ne protège pas :
quand un second enregistrement part, l'upload du premier est encore en vol, le
serveur n'a pas encore l'URL, et le fichier repart.

L'upload doit être **rejouable sans effet de bord** : nom déterministe +
déduplication par chemin. La condition n'est qu'une optimisation.
