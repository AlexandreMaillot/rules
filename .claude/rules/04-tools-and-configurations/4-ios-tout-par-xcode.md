# iOS — tout ce que Xcode sait faire passe par Xcode

## Règle

- Signature, capacités (App Groups, Sign in with Apple, App Attest, notifications…), identifiants d'app et d'extension, profils : **par Xcode**, jamais en renvoyant l'utilisateur sur developer.apple.com.
- En CLI : `xcodebuild … -allowProvisioningUpdates` avec la **signature automatique** et le compte Apple connecté dans Xcode (Réglages › Comptes). Xcode crée lui-même l'App ID, le groupe et le profil manquants.
- Nouvelle capacité ou nouvelle cible (extension, widget) : l'ajouter dans le projet (`Signing & Capabilities`, entitlements, équipe), puis archiver avec `-allowProvisioningUpdates` ; c'est Xcode qui l'enregistre chez Apple.
- La clé API App Store Connect (`-authenticationKey*`) sert à l'envoi et à la signature courante ; si elle est refusée pour **créer** un identifiant ou un groupe (« Authentication failed »), relancer l'archive **sans** la clé, avec le compte Xcode, avant toute autre piste.
- Le portail Apple Developer n'est proposé qu'en dernier recours, quand Xcode a échoué avec le compte connecté, en citant l'erreur exacte.

## Pourquoi

Vécu sur une première extension WidgetKit : la clé API a refusé de créer l'App Group et l'App ID de l'extension, et l'utilisateur a été renvoyé à tort vers le portail. Xcode, avec le compte connecté, sait créer tout cela lui-même : c'est plus rapide, reproductible et sans saisie manuelle.
