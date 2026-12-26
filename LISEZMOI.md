# Site personnel de Sylvestre AHOUANDJINOU

## Mettre en ligne sur GitHub Pages (5 minutes)

1. Sur GitHub, créez un **nouveau dépôt public** nommé exactement `sahouandjinou.github.io`.
2. Déposez-y les 4 fichiers : `index.html`, `sylvestre-ahouandjinou.jpg`, `robots.txt`, `sitemap.xml`
   (bouton « Add file » > « Upload files », puis « Commit changes »).
3. Dans le dépôt : Settings > Pages > Source : « Deploy from a branch », branche `main`, dossier `/ (root)`.
4. Après 1 à 2 minutes, le site est en ligne sur https://sahouandjinou.github.io/

## Le faire connaître à Google

1. Allez sur https://search.google.com/search-console et ajoutez la propriété
   « Préfixe d'URL » : `https://sahouandjinou.github.io/`.
2. Choisissez la validation par **balise HTML** : Google donne une ligne
   `<meta name="google-site-verification" content="...">`. Collez-la dans `index.html`
   juste après la ligne `<meta name="author" ...>`, renvoyez le fichier sur GitHub, puis cliquez sur « Valider ».
3. Menu « Sitemaps » : ajoutez `sitemap.xml`.
4. Menu « Inspection de l'URL » : collez l'adresse du site, puis « Demander l'indexation ».
5. Vérifiez les données structurées sur https://search.google.com/test/rich-results (collez l'adresse du site).

## Si vous achetez un nom de domaine (ex. sylvestre-ahouandjinou.com)

Remplacez `https://sahouandjinou.github.io/` par la nouvelle adresse dans `index.html`,
`robots.txt` et `sitemap.xml`, puis configurez le domaine dans Settings > Pages > Custom domain.

## Mettre à jour le site (après une modification de `index.html`)

1. Ouvrez https://github.com/sahouandjinou/sahouandjinou.github.io et connectez-vous.
2. « Add file » > « Upload files », puis glissez `index.html` et `sitemap.xml` depuis ce dossier.
3. « Commit changes ». Le site est à jour après 1 à 2 minutes sur https://sahouandjinou.github.io/
   (si l'ancienne version s'affiche encore, rechargez la page avec Cmd + Maj + R).

Dernière mise à jour du contenu : 26 décembre 2026 (alignée sur le CV de décembre 2026).
