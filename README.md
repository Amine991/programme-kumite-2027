# Programme Kumite 2027

Petite application web pour suivre le programme d'entraînement Senior & Junior 2027 sur téléphone.
Gratuite, sans compte, sans serveur et sans publicité.

## Ce qu'elle fait

- **Aujourd'hui** : les séances du jour (08h00 / 16h00) avec l'objectif, le contenu, les consignes de suivi et le thème de la semaine. On change de jour avec les flèches ou en glissant le doigt.
- **Calendrier** : une vue par mois avec une couleur par type de séance, les jours de stage et les compétitions. Le bouton « Télécharger le programme du mois (PDF) » crée un PDF à imprimer ou à envoyer, semaine par semaine.
- **Compétitions** : les compétitions seniors et juniors et les stages, avec un compte à rebours.
- **Équipe** : les athlètes ciblés avec leur classement, et la semaine type.
- **Rappels** : crée un fichier agenda (.ics) à importer dans le calendrier du téléphone. Les alertes sonnent la veille à 20h00 et X minutes avant chaque séance, même quand l'application est fermée.

## Deux modes

À la première ouverture, l'application propose deux choix :

- **Consulter le programme (lecture seule)** : on voit tout (séances, calendrier, compétitions), on peut télécharger le fichier agenda et les PDF, mais on ne peut rien modifier.
- **Connexion entraîneur** : avec l'identifiant et le mot de passe de l'entraîneur, on peut tout modifier et publier. Rien d'autre n'est demandé.

Le bouton en haut à droite (« Lecture seule » ou « ✓ Entraîneur ») permet de changer de mode.

> L'autorisation de publier sur GitHub est stockée dans `admin.json`, **chiffrée avec l'identifiant et le mot de passe** de l'entraîneur. Les bons identifiants la déchiffrent, et sans eux personne ne peut publier. Un mot de passe plus long renforce cette protection.

## Activer la publication (une seule fois, par le propriétaire du compte GitHub)

Ouvrir `https://amine991.github.io/programme-kumite-2027/activer.html` et suivre les 2 étapes : créer l'autorisation GitHub, puis la coller avec le mot de passe de l'entraîneur. À refaire seulement si l'autorisation expire (l'application le signale) ou pour changer le mot de passe.

## Installer sur le téléphone

- **iPhone** : ouvrir le lien dans Safari, bouton Partager, puis « Sur l'écran d'accueil ».
- **Android** : ouvrir le lien dans Chrome, menu ⋮, puis « Installer l'application ».

Une fois installée, l'application marche sans internet.

## Mettre à jour le programme pour tout le monde (chaque trimestre)

En mode entraîneur, dans l'onglet **Rappels** : « Importer et publier un fichier Excel », puis choisir le nouveau fichier.

Le programme est enregistré dans le fichier `programme.json` du dépôt. Tous les téléphones le reçoivent automatiquement à la prochaine ouverture de l'application, en général d'ici 1 à 2 minutes. Ni serveur ni ordinateur allumé ne sont nécessaires.

## Modifier à la main (entraîneur uniquement)

En mode entraîneur, sans passer par Excel :

- **Une séance ou le thème de la semaine** : dans le Calendrier (ou l'écran Aujourd'hui), choisir le jour puis **✎ Modifier ce jour**. On peut modifier, ajouter ou supprimer des séances (heure, type, objectif, contenu, suivi) et changer le thème de la semaine.
- **Une compétition ou un stage** : dans l'onglet Compétitions, **+ Ajouter une compétition ou un stage**, ou le bouton **✎** sur une carte pour la modifier ou la supprimer.

« Enregistrer et publier » envoie la modification à tout le monde. Un jour modifié porte la mention « ✎ Modifié à la main », visible seulement en mode entraîneur. Le bouton « Annuler mes modifications de ce jour » remet le jour comme dans l'Excel.

> Si un nouvel Excel publié couvre un jour modifié à la main, c'est l'Excel qui l'emporte pour ce jour.
Il doit garder **les mêmes colonnes** que le fichier janvier–mars :

`Date | Jour | Horaire | Type | Objectif | Contenu détaillé | Volume indicatif | Intensité (RPE) | Récupération | Adaptation / suivi`

Les lignes qui ouvrent chaque semaine s'écrivent ainsi : `05/04/2027 – Thème : description`.

Ensuite, télécharger à nouveau le fichier agenda. Avant de l'importer, supprimer l'ancien calendrier pour éviter les doublons.

## Contenu du dossier

| Fichier | Rôle |
|---|---|
| `index.html` | L'application (le programme est inclus dans le fichier) |
| `manifest.webmanifest`, `icon-*.png` | Installation sur l'écran d'accueil |
| `sw.js` | Fonctionnement hors ligne |
| `admin.json` | Autorisation de publication, chiffrée avec les identifiants de l'entraîneur |
| `activer.html` | Page d'activation de la publication (une seule fois) |
