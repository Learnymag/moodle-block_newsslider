# News Slider — `block_newsslider`

🇬🇧 English version: [README.md](README.md)

Le plugin « News Slider » pour Moodle ajoute aux pages un bandeau d'actualités défilantes
personnalisable, qui peut par exemple afficher les annonces d'un cours ou du site. Il est commun
aux plateformes Septeo Academy, YPareo LMS et YPareo NEO LMS.

## Fonctionnalités

1. **Simplicité et compatibilité** : un bloc simple à mettre en place, compatible avec les
   différents thèmes Moodle.
2. **Couleur personnalisable** : la couleur d'accentuation est paramétrable pour s'adapter à
   votre charte graphique (label, catégories, points de navigation).
3. **Jusqu'à 6 actualités simultanées** : chaque actualité peut contenir un titre/catégorie, un
   texte descriptif, et un lien facultatif (même onglet ou nouvel onglet).
4. **Images avec carrousel** : chaque actualité accepte jusqu'à 5 images. Si plusieurs images
   sont présentes, des flèches de navigation et des indicateurs apparaissent à l'intérieur de
   l'actualité pour naviguer entre elles.
5. **Prise en charge de la vidéo** : chaque actualité peut inclure une vidéo. Sources prises en
   charge :
   - YouTube (l'URL est automatiquement convertie en intégration `youtube-nocookie.com`,
     respectueuse de la vie privée) ;
   - Vimeo (l'URL est automatiquement convertie en intégration) ;
   - fichier vidéo direct (mp4, webm, ogg), rendu avec l'élément natif `<video>`.
6. **Hauteur uniforme** : si au moins une actualité possède un média (image ou vidéo), toutes les
   actualités — y compris celles qui n'ont que du texte — adoptent la même hauteur fixe, ce qui
   évite que le bloc change de taille pendant les transitions.
7. **Affichage en liste** : au lieu du carrousel, les actualités peuvent s'afficher en liste
   datée. Chaque entrée montre sa catégorie, sa date, son titre et un extrait, l'une sous
   l'autre. Les images et vidéos ne s'affichent pas dans ce mode, mais elles sont conservées et
   réapparaissent au retour du carrousel.
8. **Page de toutes les actualités** : un lien facultatif « Toutes les actualités », en pied du
   bloc dans les deux modes, ouvre une page (`/blocks/newsslider/news.php`) qui liste chaque
   actualité avec son média et son contenu complet.
9. **Ciblage par champ de profil utilisateur** : chaque actualité peut être réservée aux
   utilisateurs qui ont certaines valeurs dans un champ de profil personnalisé. L'actualité n'est
   alors affichée que si la valeur du champ de profil de l'utilisateur connecté figure parmi les
   valeurs autorisées. Les administrateurs du site voient toujours toutes les actualités, quel
   que soit le filtre. La même règle s'applique sur la page de toutes les actualités.
10. **Compatible FilterCodes** : le contenu des actualités passe par les filtres de texte de
    Moodle ; le filtre FilterCodes peut donc y injecter des informations propres à
    l'utilisateur.

Le bloc peut être ajouté à la page d'accueil du site, au tableau de bord et aux pages de cours.

## Configuration

Les réglages sont globaux : ils valent pour toutes les instances du bloc. Les administrateurs du
site les trouvent sous _Administration du site > Plugins > Blocs > News Slider_. Les
gestionnaires qui ne sont pas administrateurs du site modifient les mêmes réglages sur
`/blocks/newsslider/managesettings.php`.

### Réglages globaux

| Réglage | Description |
|---|---|
| Couleur personnalisable | Couleur d'accentuation utilisée pour le label, les catégories et les points de navigation. |
| Intitulé du bloc | Texte affiché dans le label à gauche (ou en haut). |
| Temps de cycle | Délai en millisecondes avant le passage à l'actualité suivante (6000 par défaut). |
| Affichage en liste | Affiche les actualités en liste datée au lieu du carrousel. Désactivé par défaut. |
| Page de toutes les actualités | Ajoute le lien et la page « Toutes les actualités ». Désactivé par défaut. |

### Réglages par actualité (actualités 1 à 6)

Les actualités 2 à 6 sont repliées par défaut et se déplient en cliquant sur leur en-tête. Le
titre et le contenu de l'actualité 1 sont obligatoires.

| Réglage | Description |
|---|---|
| Titre de l'actualité | Libellé de catégorie affiché au-dessus du contenu. |
| Couleur de l'étiquette | Couleur nommée facultative de l'étiquette de cette actualité (bleu, cyan, vert, jaune, rose, rouge, orange, bleu canard, violet, indigo, neutre). Laissée sur « Couleur par défaut du bloc », l'étiquette garde la couleur personnalisable. |
| Date de l'actualité | Date affichée en mode liste. |
| Titre de l'actualité (mode liste) | Titre affiché en gras en mode liste, au-dessus du contenu utilisé comme extrait. S'il est vide, le contenu sert de titre et aucun extrait n'est affiché. |
| Contenu de l'actualité | Texte principal de l'actualité. |
| Lien de l'actualité | URL vers laquelle pointe l'actualité (`#` pour aucun lien). |
| Ouvrir dans un nouvel onglet | Si le lien s'ouvre dans un nouvel onglet. |
| Images de l'actualité | Gestionnaire de fichiers – jusqu'à 5 images (JPG, PNG, GIF, WebP) ; un carrousel s'affiche s'il y a plus d'une image. |
| URL Vidéo de l'actualité | URL YouTube, Vimeo, ou d'un fichier vidéo direct. |
| Filtrage utilisateur | Voir ci-dessous. |

### Filtrage par champ de profil utilisateur

1. **Activer** : cocher « Activer le filtrage par champ de profil utilisateur ».
2. **Champ** : sélectionner l'un des champs de profil personnalisés disponibles (les types
   `menu`, `checkbox` et `text` sont proposés).
3. **Valeurs autorisées** : cocher chaque valeur autorisée. Seuls les utilisateurs dont le champ
   de profil contient l'une des valeurs cochées verront cette actualité.

Le filtre est évalué côté serveur. Les administrateurs du site le contournent et voient toujours
toutes les actualités.

### Capacités

| Capacité | Accordée par défaut à | Effet |
|---|---|---|
| `block/newsslider:addinstance` | Enseignant, Gestionnaire | Ajoute le bloc à une page. |
| `block/newsslider:myaddinstance` | Utilisateur authentifié | Ajoute le bloc à son tableau de bord. |
| `block/newsslider:managesettings` | Gestionnaire | Modifie les réglages du bloc sans être administrateur du site. |

## Prérequis

- Moodle 4.5 à 5.2 (`requires = 2024100700`, `supported = [405, 502]`).
- Facultatif : le filtre de texte FilterCodes, pour personnaliser le contenu des actualités.

## Installation

### Installation via un fichier ZIP téléversé

1. Se connecter au site Moodle en tant qu'administrateur et aller dans _Administration du site >
   Plugins > Installer des plugins_.
2. Téléverser le fichier ZIP du plugin.
3. Vérifier le rapport de validation du plugin et terminer l'installation.

### Installation manuelle

Placer le contenu de ce dossier dans

    {votre/moodle/dirroot}/blocks/newsslider

ou, à partir de Moodle 5.1 :

    {votre/moodle/dirroot}/public/blocks/newsslider

Puis se connecter en tant qu'administrateur et aller dans _Administration du site >
Notifications_, ou lancer

    $ php admin/cli/upgrade.php

## Données personnelles

Le bloc ne stocke aucune donnée personnelle (`classes/privacy/provider.php` est un
`null_provider`). Le filtre de ciblage lit le champ de profil de l'utilisateur courant au moment
de l'affichage, et n'enregistre rien.

## Limites connues

- Les réglages valent pour tout le site : toutes les instances du bloc affichent les mêmes
  actualités.
- La page de réglages des gestionnaires, `/blocks/newsslider/managesettings.php`, n'est pas liée
  depuis le menu d'administration : elle s'ouvre par son adresse.

## Développement

- **Fichiers AMD compilés** : les fichiers de `amd/build/` doivent être régénérés après toute
  modification de `amd/src/`, depuis la racine de Moodle, un fichier à la fois :
  `npx grunt amd --files=blocks/newsslider/amd/src/<module>.js` (à partir de Moodle 5.1,
  `public/blocks/…`). Les fichiers compilés livrés dans ce dépôt sont équivalents aux sources et
  fonctionnent en mode développement comme en production.
- **CSS** : `styles.css` n'a pas de source SCSS dans ce dépôt et s'édite directement. Le
  `.gitignore` exclut `styles.scss` : en introduire un impose de retirer d'abord cette ligne, sinon
  seul le fichier compilé serait livré.
- **Zones de fichiers des images** : les images sont stockées dans le composant
  `block_newsslider`, zones de fichiers `newsimage01` … `newsimage06`, servies par la fonction
  `block_newsslider_pluginfile()` de `lib.php`.
- **Format des données de ciblage** : le filtre de ciblage stocke sa configuration en JSON :
  `{"enabled":true,"field":"service","values":["RH","IT"]}`.
- **Une seule définition des réglages** : `block_newsslider_populate_settings()`, dans `lib.php`,
  construit la page de réglages pour `settings.php` (administrateurs du site) comme pour
  `managesettings.php` (gestionnaires).
- **Un seul chargeur** : le bloc et la page de toutes les actualités lisent les actualités par
  `\block_newsslider\local\news_loader` ; le filtre de ciblage s'applique donc aux deux.

## Licence

2023 YMAG info@ymag.fr https://www.ymag.fr/

This program is free software: you can redistribute it and/or modify it under
the terms of the GNU General Public License as published by the Free Software
Foundation, either version 3 of the License, or (at your option) any later
version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY
WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A
PARTICULAR PURPOSE.  See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with
this program.  If not, see <https://www.gnu.org/licenses/>.
