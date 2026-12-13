# Site ENC France et VK Academy

Deux fichiers suffisent : `index.html` (tout le site, logos compris) et `donnees.js` (les données : joueurs, matchs, scrims).

## Mise en ligne
- Netlify sans GitHub : glissez le dossier sur app.netlify.com/drop.
- GitHub : créez un dépôt, "uploading an existing file", glissez ces fichiers, puis "Commit changes". Connectez ensuite le dépôt à Netlify (commande de build vide, dossier de publication `.`).

## Mettre à jour les résultats
1. Ouvrez le site, puis le lien "Espace staff" en bas de page.
2. Saisissez les scores, K/D/A, dégâts, puis cliquez sur "Enregistrer le brouillon".
3. Cliquez sur "Télécharger donnees.js" et remplacez `donnees.js` dans GitHub (Add file > Upload files, même nom).

Captures d'écran : ajoutez un dossier `captures` dans le dépôt et indiquez les chemins (ex : captures/r1s1-1.jpg) dans l'espace staff.

Le site n'est pas affilié à l'organisateur officiel de l'ENC.


## Réglages à renseigner (donnees.js, bloc config)
- liens.discord : lien d'invitation du serveur officiel (le bouton apparaît dans le pied de page dès qu'il est rempli).
- googleClientId et staffEmails : connexion Google de l'espace staff. Créez un identifiant client OAuth (type Application web) dans Google Cloud Console, ajoutez l'adresse du site Netlify dans les origines autorisées, puis listez les adresses Gmail du staff. Tant que ces champs sont vides, l'espace staff reste ouvert.
- Candidatures VK : elles arrivent dans Netlify, rubrique Forms, formulaire candidature-vk.
