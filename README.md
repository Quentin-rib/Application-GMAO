# GMAO Hôtels

Application de gestion de la maintenance pour les hôtels : locaux, équipements et leurs exemplaires,
préventifs (semaines de passage), bons de travail, d'inspection et correctifs, demandes, inventaire,
fournisseurs, équipe, export Excel.

Elle fonctionne **sans Claude et sans réseau** : tout est enregistré dans le navigateur de l'appareil.

## Mettre l'application en ligne avec GitHub Pages

1. Créez un compte sur https://github.com (gratuit).
2. Cliquez sur **New repository**, nommez-le par exemple `gmao`, puis **Create repository**.
3. Sur la page du dépôt, cliquez sur **uploading an existing file** et glissez **tout le contenu** de ce dossier
   (index.html, sw.js, manifest.webmanifest, .nojekyll, README.md et les dossiers `lib` et `icons`).
   Cliquez sur **Commit changes**.
4. Allez dans **Settings → Pages**. Sous *Build and deployment*, choisissez **Deploy from a branch**,
   branche **main**, dossier **/ (root)**, puis **Save**.
5. Après une à deux minutes, l'adresse s'affiche en haut de la page Pages :
   `https://VOTRE-NOM.github.io/gmao/`

## Installer sur un téléphone ou une tablette

- **iPhone / iPad (Safari)** : ouvrez l'adresse, touchez **Partager → Sur l'écran d'accueil**.
- **Android (Chrome)** : ouvrez l'adresse, menu **⋮ → Installer l'application**.
- **Ordinateur (Chrome ou Edge)** : icône d'installation dans la barre d'adresse.

Ouvrez l'application une fois avec du réseau : ensuite elle fonctionne hors ligne.

## Vos données

- Les données restent **sur l'appareil**, dans le navigateur. Rien n'est envoyé sur Internet.
- Chaque appareil a ses propres données. Pour passer d'un appareil à l'autre ou garder une copie :
  **Réglages → Télécharger une sauvegarde**, puis **Restaurer une sauvegarde** sur l'autre appareil.
- Faites une sauvegarde régulièrement : vider les données du navigateur efface l'application.
- Pour ajouter un hôtel : **Réglages → Importer un hôtel depuis Excel** (ou le menu des hôtels en haut).
  Le format utilisé, à l'import comme à l'export, est celui de GMAO_ADT2 : feuilles Locaux, Équipements,
  Exemplaires, Préventifs, Bons, Tâches, Demandes, Notes, Inventaire, Fournisseurs, Commandes, Équipe.
  Vous choisissez le nom de l'hôtel. Les feuilles et colonnes masquées sont ignorées.
  Aucun fichier Excel n'est dans ce dépôt.

## Confidentialité

Avec un compte GitHub gratuit, le dépôt et le site sont **publics** : n'y ajoutez aucune donnée d'hôtel
(fichiers Excel, sauvegardes). Le code de l'application ne contient que le gabarit générique 002.

## Mettre à jour l'application

Remplacez `index.html` dans le dépôt (Add file → Upload files), puis changez la ligne `VERSION`
dans `sw.js` (par exemple la date du jour) pour que les appareils récupèrent la nouvelle version.
Les données des appareils sont conservées.
