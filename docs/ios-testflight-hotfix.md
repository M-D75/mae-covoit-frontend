# Covia iOS : compiler le correctif TestFlight

Ce correctif repart du dernier commit connu sur origin/codex/covia-dev (`d6c2d31`), pas des modifications Vue ou migrations SQL en cours. Ne pas lancer `supabase db push` pour ce correctif. L’état réel de la base de production doit être vérifié à part.

Sur le Mac qui archive :

1. Récupérer la branche du correctif. Garder la configuration Vue de production hors Git et placer le fichier Firebase iOS de Covia dans `ios/App/App/GoogleService-Info.plist` (sans le committer). Ce fichier doit correspondre à `com.maecovoit.app`.
2. À la racine : `npm ci`, `npm run build`, puis `npx cap sync ios`. Ne pas recopier le dossier `ios` de l’ancien checkout. Les Pods et le bundle web sont générés, les sources Xcode et les PNG référencés sont versionnés.
3. Ouvrir `ios/App/App.xcworkspace`. Garder l’identifiant iOS `com.maecovoit.app` et l’équipe de signature du build TestFlight existant. Vérifier démarrage à froid sur iOS 27, lien de connexion app fermée et app ouverte, notifications sur appareil, et les parcours de connexion et trajet sur la base de production.
4. Le correctif prépare le build 3. S’il est déjà utilisé, augmenter `ios.build` dans `release.json` et exécuter `node scripts/check-release.cjs --sync` avant de reconstruire le web et d’archiver. Distribuer ensuite sur TestFlight.

UIKit charge le storyboard Main dans une scène unique et conserve CoviaBridgeViewController, qui enregistre le plugin de suivi. Le pont Capacitor 6 reçoit les liens à froid et à chaud via ApplicationDelegateProxy ; Firebase et APNs restent gérés par AppDelegate.
