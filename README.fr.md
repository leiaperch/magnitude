<p align="center"><a href="https://leiaperch.github.io/magnitude/"><img src="docs/images/galaxy.jpg" alt="Une galaxie spirale, avec une échelle de 10 puissance 21 mètres" width="100%"></a></p>

<h1 align="center">Magnitude</h1>

<p align="center">Trois voyages dans une seule barre de défilement.<br>
<a href="https://leiaperch.github.io/magnitude/">Démo en ligne</a> · <a href="https://www.altaxia.fr/projets/magnitude/">Page du projet</a> · <a href="README.md">Read in English</a></p>

On défile de l'intérieur d'un proton jusqu'au bord de l'univers observable. Puis on touche le bouton en haut à droite : la même barre de défilement devient les heures d'une journée à la plage, ou mille ans de la vie d'une place de village.

| Voyage | Ce que fait le défilement | Ce qu'on voit |
|---|---|---|
| Mètres | Tous les 900 pixels, la vue devient dix fois plus large | Treize scènes, de l'écume quantique à la toile cosmique |
| Heure | Fait avancer l'horloge, de minuit à minuit | Une plage, avec son soleil, sa lune, son rivage et ses étoiles |
| Âges | Avance de cinquante ans à la fois, de l'an 1000 à 2150 | Une place en 3D, où la caméra ne bouge jamais |

| | |
|---|---|
| ![La Terre, vue au-dessus des nuages](docs/images/planet.jpg) | ![La plage à midi](docs/images/noon.jpg) |
| ![La plage à l'heure dorée](docs/images/golden-hour.jpg) | ![La place en 1400 et en 1450](docs/images/town-1450.jpg) |

![La place en 1950 à gauche et en 2000 à droite](docs/images/town-2000.jpg)

Dans les âges, une ligne verticale traverse l'écran pendant le défilement : on voit deux époques de la même place côte à côte.

La page est en français et en anglais. Elle a aussi un menu de repères, des liens vers n'importe quelle position, un mode mains libres appelé Voyage, et un son généré dont la hauteur suit la position.

## Fonctionnement

- L'univers et la plage sont dessinés par des fragment shaders. Il n'y a ni image ni vidéo. Voir [`scene.frag`](assets/glsl/scene.frag).
- Chaque scène est compilée à part, en arrière-plan, quand le défilement s'en approche. Voir [`gl.js`](assets/js/gl.js).
- Le village est construit par le code, sur le même plan à chaque époque. Chaque époque transforme les bâtiments déjà en place. Voir [`town.js`](assets/js/modes/town.js).
- La ligne entre deux époques est un plan de coupe qui glisse dans la scène 3D, où les deux villages sont présents en même temps. Voir [`ages.js`](assets/js/modes/ages.js).
- three.js n'est chargé que pour le village, donc le premier voyage démarre sans lui.
- Il n'y a pas d'étape de construction. Le navigateur charge les modules tels quels.

À la première visite, une scène peut mettre quelques secondes à apparaître si on saute directement dessus. La plage est la plus longue, une vingtaine de secondes sous Windows. La page reste utilisable et indique ce qu'elle prépare.

## Lancer le projet

Python sert seulement de serveur local.

```bash
python -m http.server 8000
```

Puis ouvrir http://localhost:8000.

| Dossier | Contenu |
|---|---|
| `assets/glsl` | Shaders |
| `assets/js` | Les trois axes, le rendu, le son |
| `assets/data` | Textes dans les deux langues, repères et époques |
| `tools` | Scripts de travail, dont certains écrits pour d'anciennes versions du village |

Fait avec WebGL 2, three.js et Web Audio.

## Droits

Conçu et codé par Altaxia. Ce dépôt n'a pas de licence libre. Le code peut être lu et la démo lancée ; pour réutiliser quelque chose, merci de demander.
