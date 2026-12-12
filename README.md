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
- **Connexion entraîneur** : avec l'identifiant et le mot de passe de l'entraîneur, on peut en plus importer un nouveau programme Excel.

Le bouton en haut à droite (« Lecture seule » ou « ✓ Entraîneur ») permet de changer de mode.

> Le site est statique, donc la connexion est vérifiée sur le téléphone. Seule l'empreinte du mot de passe est stockée dans le code, pas le mot de passe lui-même. Cette connexion empêche les modifications par erreur. Ce n'est pas une protection bancaire.

## Installer sur le téléphone

- **iPhone** : ouvrir le lien dans Safari, bouton Partager, puis « Sur l'écran d'accueil ».
- **Android** : ouvrir le lien dans Chrome, menu ⋮, puis « Installer l'application ».

Une fois installée, l'application marche sans internet.

## Mettre à jour le programme pour tout le monde (chaque trimestre)

En mode entraîneur, dans l'onglet **Rappels** :

1. **Une seule fois** : enregistrer la *clé de publication* GitHub (la marche à suivre est dans l'application, sous « Comment obtenir la clé ? »). Cette clé ne donne accès qu'à ce dépôt, avec la seule permission *Contents : Read and write*.
2. Utiliser « Importer et publier un fichier Excel » et choisir le nouveau fichier.

Le programme est enregistré dans le fichier `programme.json` du dépôt. Tous les téléphones le reçoivent automatiquement à la prochaine ouverture de l'application, en général d'ici 1 à 2 minutes. Ni serveur ni ordinateur allumé ne sont nécessaires.

Sans clé, l'import reste sur le téléphone de l'entraîneur, et un bouton « Publier pour tous » permet de l'envoyer plus tard.

## Modifier à la main (entraîneur uniquement)

En mode entraîneur, sans passer par Excel :

- **Une séance ou le thème de la semaine** : dans le Calendrier (ou l'écran Aujourd'hui), choisir le jour puis **✎ Modifier ce jour**. On peut modifier, ajouter ou supprimer des séances (heure, type, objectif, contenu, suivi) et changer le thème de la semaine.
- **Une compétition ou un stage** : dans l'onglet Compétitions, **+ Ajouter une compétition ou un stage**, ou le bouton **✎** sur une carte pour la modifier ou la supprimer.

« Enregistrer et publier » envoie la modification à tout le monde. Il faut la clé de publication. Un jour modifié porte la mention « ✎ Modifié à la main », visible seulement en mode entraîneur. Le bouton « Annuler mes modifications de ce jour » remet le jour comme dans l'Excel.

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
