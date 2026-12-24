# Éditeur de formulaires

Outil web pour remplir, annoter et signer des formulaires PDF ou images, puis exporter un PDF.

Tout se passe dans le navigateur : aucun document n'est envoyé sur un serveur.

## Fonctionnalités

- Ouverture de PDF multipages ou d'images (PNG, JPG), par bouton ou glisser-déposer
- Texte, date, case cochée, croix, dessin libre
- Date : choix de la date, du séparateur (/, -, ., espace ou aucun) et de l'écart entre jour, mois et année ; espacement des caractères réglable sur tous les textes (un chiffre par case)
- Formes : rectangle et ellipse, avec couleur de remplissage (ou sans), couleur et épaisseur de bordure. Un rectangle blanc permet de cacher une valeur déjà écrite et de poser un nouveau texte par-dessus
- Signature dessinée, tapée ou importée (fond blanc rendu transparent), avec une bibliothèque de signatures mémorisée dans le navigateur
- Ajout et redimensionnement d'images
- Export PDF (le PDF d'origine est conservé, les éléments sont ajoutés par-dessus)
- Annuler / Rétablir (Ctrl+Z, Ctrl+Maj+Z ou Ctrl+Y ; ⌘ sur Mac)
- Sauvegarde et rechargement du projet en `.json`

## Déploiement

Site statique, sans étape de build.

**GitHub**
```bash
git init
git add index.html netlify.toml README.md
git commit -m "Éditeur de formulaires"
git branch -M main
git remote add origin https://github.com/<votre-compte>/<nom-du-depot>.git
git push -u origin main
```

**Netlify** : soit glisser le dossier sur https://app.netlify.com/drop, soit « Add new site → Import an existing project » et choisir le dépôt GitHub (laisser la commande de build vide, dossier de publication `.`).

## Dépendances (CDN)

- pdf.js 3.11.174 (lecture et affichage des PDF)
- pdf-lib 1.17.1 (génération du PDF)
- Google Fonts (polices de signature)

## Limite

La signature apposée est une image. Elle n'a pas la valeur d'une signature électronique qualifiée au sens du règlement eIDAS.
