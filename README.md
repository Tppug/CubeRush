# Cube Rush 3D (Tsunami Edition)

A fast-paced 3D arcade endless runner built with **Three.js** and vanilla HTML5/CSS3/JavaScript, designed for both mobile (portrait touch controls) and desktop play.

![Cube Rush 3D Screenshot](screenshot.png)

## Features

* **3D Endless Runner Gameplay:** Switch across three lanes, jump over obstacles and oncoming hazards, or drop fast to stay in control.
* **Dynamic Hazard Events:**
  * **Tsunami / Avalanche / Rolling Log:** Stepping on hazard triggers can unleash a pursuing wave, avalanche, or log depending on the environment theme that you must jump over to survive.
  * **Nuclear Alert & Bunker Escape:** Rare nuclear alert buttons trigger sirens, a missile sequence, and a countdown to reach the open bunker lane—followed by a bunker radiation maze mini-game.
* **Progression & Extras:**
  * Coin collection, score tracking, high scores, and revive mechanics.
  * Upgrades, skins, daily rewards, challenges/missions, an Advent calendar, custom music selection, and a Christmas theme toggle.
* **Customizable Graphics & Audio:** Adjust shadow quality, resolution scaling, sound effects, music, vibration, and an optional FPS counter.

## Controls

### Touch & Mobile
* **Swipe Left / Right:** Change lanes
* **Swipe Up / Jump Button:** Jump
* **Swipe Down:** Fast-fall / drop
* **Fly Button:** Activate flight ability when ready

### Keyboard & Testing
* **Left / Right Arrows (or A / D):** Switch lanes
* **Up Arrow (or Space / W):** Jump
* **Down Arrow (or S):** Drop fast
* **`N`:** Trigger nuclear event test (as noted in the game source)

## Getting Started

Because the game runs as a standalone HTML file using Three.js and Google Fonts from a CDN, no build step is required:

1. Download or clone the project files (including `index1N.html` or `index.html`).
2. *(Optional)* Place custom `256x256` transparent PNG icons inside an `img/` folder next to the HTML file (such as `coin.png`, `jump.png`, `fly.png`, `magnet.png`, `shield.png`, `bonus.png`, `crown.png`, `target.png`, `help.png`, `sound.png`, `mute.png`, `pause.png`, `wave.png`, `gift.png`, `check.png`, `skins.png`, `shop.png`, `trophy.png`, `heart.png`, `city.png`, `desert.png`, `forest.png`, and `snow.png`). If omitted, the game falls back to built-in emojis and embedded UI graphics.
3. Open the HTML file in any modern web browser (or serve it via a local static web server).

## Built With

* **Three.js (r128)** for 3D rendering, lighting, shadows, and procedural textures
* **HTML5 Canvas & Web Audio / Vibration APIs** for procedural textures, mini-games, sound effects, and haptics
* **Google Fonts** (`Lilita One` and `Nunito`) for display and UI typography
