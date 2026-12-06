APPLICATION TRESORERIE CEDS — VERSION iPHONE / iPAD

CONTENU
- index.html : application adaptée aux écrans iPhone/iPad
- manifest.webmanifest : informations d’installation PWA
- sw.js : cache hors connexion après le premier chargement
- icons/ : icônes de l’application

IMPORTANT
Une PWA iOS doit être publiée sur une adresse HTTPS. Le fichier HTML ouvert directement depuis Fichiers ne permet pas l’installation PWA ni le service worker.

MISE EN LIGNE GRATUITE AVEC GITHUB PAGES (depuis Windows)
1. Crée ou connecte-toi à un compte sur https://github.com
2. Crée un nouveau dépôt public, par exemple tresorerie-ceds.
3. Décompresse ce ZIP sur Windows.
4. Dans le dépôt GitHub, clique Add file > Upload files.
5. Téléverse TOUS les éléments du dossier (index.html, manifest.webmanifest, sw.js et dossier icons), puis clique Commit changes.
6. Ouvre Settings > Pages. Dans Build and deployment, choisis Deploy from a branch, branche main, dossier /(root), puis Save.
7. Attends la publication. GitHub affichera une adresse HTTPS du type https://TON-COMPTE.github.io/tresorerie-ceds/ .

INSTALLATION SUR IPHONE / IPAD
1. Ouvre Safari (pas un navigateur intégré à WhatsApp) et visite l’adresse HTTPS publiée.
2. Attends que la page se charge complètement une première fois avec Internet.
3. Appuie sur le bouton Partager de Safari.
4. Choisis Sur l’écran d’accueil. Active si proposé « Ouvrir comme app web », puis Ajouter.
5. Ouvre l’icône Trésorerie CEDS depuis l’écran d’accueil.
6. Après le premier chargement, l’interface et les données restent accessibles hors connexion.

UTILISATION ET DONNEES
- Créer une nouvelle trésorerie ou importer un classeur .xlsx existant.
- Les changements sont enregistrés automatiquement dans le stockage local du navigateur/app web de cet appareil.
- « Exporter le fichier Excel » crée une copie .xlsx à conserver dans Fichiers ou à partager.
- Pour transférer les données à un autre iPhone/iPad, exporte le classeur actualisé puis importe-le sur l’autre appareil. Il n’y a PAS de synchronisation automatique.
- Pour un PDF, utilise le bouton d’impression/export PDF du menu de consultation/récapitulation ; iOS propose ensuite l’aperçu et le partage PDF.

SAUVEGARDE
Exporte régulièrement le classeur Excel et conserve-le dans iCloud Drive ou un autre emplacement sûr. Effacer les données de Safari ou supprimer les données du site peut effacer la base locale.

LIMITES
Cette version est une PWA et non une application native App Store. Elle utilise IndexedDB pour la base locale. Les fichiers Excel sont importés et exportés ; l’application ne modifie pas directement le fichier original dans Fichiers.
