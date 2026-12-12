# Programme Kumite 2027

Petite application web pour suivre le programme d'entraînement Senior & Junior 2027 sur téléphone.
Gratuite, sans compte, sans serveur et sans publicité.

## Ce qu'elle fait

- **Aujourd'hui** : les séances du jour (08h00 / 16h00) avec l'objectif, le contenu, les consignes de suivi et le thème de la semaine. On change de jour avec les flèches ou en glissant le doigt.
- **Calendrier** : une vue par mois avec une couleur par type de séance, les jours de stage et les compétitions. Le bouton « Télécharger le programme du mois (PDF) » crée un PDF à imprimer ou à envoyer, semaine par semaine.
- **Compétitions** : les compétitions seniors et juniors et les stages, avec un compte à rebours.
- **Équipe** : les athlètes ciblés avec leur classement, et la semaine type.
- **Rappels** : crée un fichier agenda (.ics) à importer dans le calendrier du téléphone. Les alertes sonnent la veille à 20h00 et X minutes avant chaque séance, même quand l'application est fermée.

## Installer sur le téléphone

- **iPhone** : ouvrir le lien dans Safari, bouton Partager, puis « Sur l'écran d'accueil ».
- **Android** : ouvrir le lien dans Chrome, menu ⋮, puis « Installer l'application ».

Une fois installée, l'application marche sans internet.

## Mettre à jour le programme (chaque trimestre)

Dans l'onglet **Rappels**, utiliser « Importer un fichier Excel » et choisir le nouveau fichier.
Il doit garder **les mêmes colonnes** que le fichier janvier–mars :

`Date | Jour | Horaire | Type | Objectif | Contenu détaillé | Volume indicatif | Intensité (RPE) | Récupération | Adaptation / suivi`

Les lignes qui ouvrent chaque semaine s'écrivent ainsi : `05/04/2027 – Thème : description`.

Ensuite, télécharger à nouveau le fichier agenda. Avant de l'importer, supprimer l'ancien calendrier pour éviter les doublons.

> Un fichier importé reste uniquement sur le téléphone qui l'a importé.

## Contenu du dossier

| Fichier | Rôle |
|---|---|
| `index.html` | L'application (le programme est inclus dans le fichier) |
| `manifest.webmanifest`, `icon-*.png` | Installation sur l'écran d'accueil |
| `sw.js` | Fonctionnement hors ligne |
