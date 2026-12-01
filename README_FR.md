# ARM TRACKER MG — version PWA hors connexion

## Contenu
- `index.html` : application ARM TRACKER MG originale, adaptée à l'installation PWA.
- `manifest.webmanifest` : nom, icônes et paramètres d'installation.
- `sw.js` : mise en cache pour le fonctionnement hors connexion.
- `icon-192.png` et `icon-512.png` : icônes de l'application.

## Mise en ligne avec GitHub Pages
1. Connectez-vous à https://github.com
2. Créez un nouveau dépôt nommé `arm-tracker-mg`.
3. Pour utiliser GitHub Pages gratuitement sans complication, choisissez **Public**.
4. Ne sélectionnez pas de licence si vous ne souhaitez pas accorder aux autres le droit de réutiliser votre code. MIT autorise largement la réutilisation.
5. Ouvrez le dépôt, choisissez **Add file > Upload files**.
6. Décompressez cette archive sur votre appareil, puis téléversez le contenu du dossier `ARM_TRACKER_MG_PWA` (tous les fichiers doivent être à la racine du dépôt : `index.html`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png` et `README_FR.md`).
7. Validez avec **Commit changes**.
8. Ouvrez **Settings > Pages**.
9. Dans **Build and deployment**, choisissez **Deploy from a branch**.
10. Sélectionnez la branche `main`, le dossier `/ (root)`, puis **Save**.
11. Attendez la publication et ouvrez l'adresse affichée par GitHub Pages.

## Installation sur Android
1. Ouvrez l'adresse GitHub Pages dans Chrome avec Internet.
2. Attendez que la page soit complètement chargée.
3. Ouvrez le menu ⋮ de Chrome.
4. Choisissez **Installer l'application** ou **Ajouter à l'écran d'accueil**.
5. Confirmez l'installation.
6. Ouvrez ARM TRACKER MG depuis l'icône créée.
7. Pour vérifier le mode hors connexion, ouvrez l'application une première fois en ligne, fermez-la, activez le mode avion, puis relancez-la.

## Données et sécurité — à lire
- Les trades, paramètres et notes sont stockés localement dans le navigateur du téléphone (`localStorage` / `IndexedDB`). Ils ne sont pas envoyés automatiquement à GitHub.
- Les captures d'écran sont stockées dans IndexedDB. Elles ne sont pas incluses dans le cache du site.
- Faites régulièrement une sauvegarde depuis les fonctions d'export de l'application et conservez le fichier ailleurs.
- La connexion par mot de passe est une protection côté interface, pas un chiffrement fort des données. Le code HTML et son empreinte de mot de passe sont visibles si le dépôt est public. Ne considérez pas ce système comme une protection contre un attaquant ayant accès au téléphone ou au code.
- Après le premier chargement réussi, le service worker met l'application en cache. Une mise à jour publiée peut nécessiter une reconnexion pour télécharger la nouvelle version.
- GitHub Pages nécessite HTTPS pour le service worker ; l'adresse GitHub Pages fournit HTTPS.

## Mise à jour ultérieure
Remplacez `index.html` et, si nécessaire, mettez à jour la version `CACHE_NAME` dans `sw.js` (par exemple `arm-tracker-mg-v2`) avant de téléverser les changements.
