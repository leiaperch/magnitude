<p align="center"><a href="https://leiaperch.github.io/magnitude/"><img src="docs/images/galaxy.jpg" alt="A spiral galaxy, with the scale reading 10 to the power of 21 metres" width="100%"></a></p>

<h1 align="center">Magnitude</h1>

<p align="center">Three journeys in one scrollbar.<br>
<a href="https://leiaperch.github.io/magnitude/">Live demo</a> · <a href="https://www.altaxia.fr/projets/magnitude/">Project page</a> · <a href="README.fr.md">Lire en français</a></p>

Scroll from the inside of a proton to the edge of the observable universe. Then press the button at the top right: the same scrollbar becomes the hours of a day at the beach, or a thousand years in the life of a town square.

| Journey | What scrolling does | What you see |
|---|---|---|
| Meters | Every 900 pixels, the view gets ten times wider | Thirteen scenes, from quantum foam to the cosmic web |
| Hour | Moves the clock from midnight to midnight | One beach, with its sun, moon, tide line and stars |
| Ages | Moves fifty years at a time, from 1000 to 2150 | One town square in 3D, where the camera never moves |

| | |
|---|---|
| ![The Earth, seen from above the clouds](docs/images/planet.jpg) | ![The beach at noon](docs/images/noon.jpg) |
| ![The beach at the golden hour](docs/images/golden-hour.jpg) | ![The square in 1400 and 1450](docs/images/town-1450.jpg) |

![The square in 1950 on the left and 2000 on the right](docs/images/town-2000.jpg)

In the ages, a vertical line crosses the screen as you scroll, so you can see two periods of the same square side by side.

The page is in English and French. It also has a menu of landmarks, links to any position, a hands-free mode called Voyage, and a generated sound whose pitch follows where you are.

## How it works

- The universe and the beach are drawn by fragment shaders. There is no picture and no video. See [`scene.frag`](assets/glsl/scene.frag).
- Each scene is compiled on its own, in the background, as the scroll gets near it. See [`gl.js`](assets/js/gl.js).
- The town is built in code from the same plan for every period. Each period restyles the buildings that already stand there. See [`town.js`](assets/js/modes/town.js).
- The line between two periods is a clipping plane that slides across the 3D scene, with both towns present at once. See [`ages.js`](assets/js/modes/ages.js).
- three.js is only loaded for the town, so the first journey starts without it.
- There is no build step. The browser loads the modules as they are.

On a first visit, a scene can take a few seconds to appear if you jump straight to it. The beach takes the longest, about twenty seconds on Windows. The page stays usable and says what it is preparing.

## Run it

Python is only used as a local server.

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

| Folder | Content |
|---|---|
| `assets/glsl` | Shaders |
| `assets/js` | The three axes, rendering, sound |
| `assets/data` | Texts in both languages, landmarks and periods |
| `tools` | Working scripts, some written for earlier versions of the town |

Built with WebGL 2, three.js and Web Audio.

## Rights

Designed and coded by Altaxia. This repository has no open source licence. You are welcome to read the code and run the demo; please ask before reusing it.
