# Spécialité enveloppe

Application web pour Android : on photographie une enveloppe, l'app lit le nom, le prénom et l'adresse
du destinataire (OCR Tesseract.js, en français, directement sur le téléphone), puis cherche la personne
dans l'annuaire des professionnels de santé de l'Assurance Maladie et affiche sa spécialité.

## Fichiers

- `index.html` : toute l'application (OCR, analyse de l'adresse, recherche, historique)
- `manifest.json`, `icon.svg`, `icon-192.png`, `icon-512.png` : pour l'installer comme une app sur l'écran d'accueil

## Mise en ligne (gratuite) avec GitHub Pages

1. Créer un dépôt GitHub et y déposer ces fichiers.
2. Dans le dépôt : Settings → Pages → Source « Deploy from a branch », branche `main`, dossier `/ (root)`.
3. Ouvrir l'adresse `https://<votre-compte>.github.io/<depot>/` dans Chrome sur le téléphone.
4. Menu ⋮ de Chrome → « Ajouter à l'écran d'accueil ».

Il faut une page en `https://` : la caméra et l'installation sur l'écran d'accueil ne fonctionnent pas
en ouvrant le fichier directement depuis le téléphone.

## Bon à savoir

- La photo n'est jamais envoyée : l'OCR s'exécute sur le téléphone. Seuls le nom et le code postal
  sont envoyés à l'annuaire (public.opendatasoft.com) pour la recherche.
- Premier usage : le moteur OCR (~15 Mo) se télécharge une fois, puis reste en cache.
- L'annuaire couvre les praticiens **libéraux** conventionnés (médecins, kinés, infirmiers, dentistes…).
  Un praticien uniquement hospitalier ou salarié peut ne pas y figurer.
- Pour une meilleure lecture : photo bien droite, nette, éclairée, adresse remplissant une bonne partie de l'image.
  Les champs restent modifiables avant la recherche.
