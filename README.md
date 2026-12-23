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

## Vos données (partagées avec Firebase)

- Les données sont enregistrées dans la base Firebase du projet et se mettent à jour **en direct**
  sur tous les appareils connectés.
- **Sans réseau**, l'application continue de fonctionner : les modifications sont gardées sur l'appareil
  et envoyées automatiquement au retour du réseau (indicateur en haut : « Hors ligne · n en attente »).
- Pour ajouter un hôtel : **Réglages → Importer un hôtel depuis Excel** (format GMAO_ADT2), ou le menu des hôtels.
- Les données enregistrées sur un appareil avant la connexion Firebase peuvent être transférées avec
  **Réglages → Envoyer les données de cet appareil vers le serveur**.

## Gérer les accès (console Firebase)

1. **Créer une personne** : Authentication → Users → *Ajouter un utilisateur* (courriel + mot de passe).
   La personne se connecte avec son identifiant (partie avant le @) ou son courriel complet.
2. **Lui donner accès aux données** : ajoutez son courriel dans la liste des règles Firestore, puis *Publier*.
3. **Retirer un accès** : supprimez ou désactivez le compte, et retirez le courriel des règles.

Modèle de règles Firestore (Firestore Database → Règles), à compléter avec les courriels autorisés :

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function autorise() {
      return request.auth != null && request.auth.token.email in [
        'prenom.nom@exemple.com'
      ];
    }
    match /{document=**} {
      allow read, write: if autorise();
    }
  }
}
```

## Confidentialité

Avec un compte GitHub gratuit, le dépôt et le site sont **publics** : n'y ajoutez aucune donnée d'hôtel
(fichiers Excel, sauvegardes) ni liste de personnes. Le code ne contient que le gabarit générique 002 et la
configuration Firebase de l'application web : c'est la connexion et les règles Firestore qui protègent les données.

## Mettre à jour l'application

Remplacez `index.html` dans le dépôt (Add file → Upload files), puis changez la ligne `VERSION`
dans `sw.js` (par exemple la date du jour) pour que les appareils récupèrent la nouvelle version.
Les données des appareils sont conservées.
