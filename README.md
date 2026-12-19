# BLOCKTOWN

A browser-based arcade stacking game. Build your skyline one perfectly placed block at a time.

## Run locally

Open `index.html` in a modern browser. BLOCKTOWN uses a lightweight Canvas 2D game engine and has no build step or external runtime dependencies.

## Controls

- **Space** or **tap/click the playfield** — drop the moving block.
- **Enter** — start a game from the main menu.
- **Escape** — return to the main menu.
- **Sound button** — toggle game sounds.

## Gameplay

- Stack moving floors to grow your city.
- Keep the overlap between each floor; a missed block ends the run.
- Perfectly aligned drops earn combo bonuses.
- Your best score is saved locally in your browser.

## Project structure

- `index.html` — game interface and overlays.
- `resource/CSS/main.css` — BLOCKTOWN visual theme and responsive layout.
- `resource/JS/blocktown.js` — original Canvas 2D stacking engine.

## Inspiration and attribution

The stacking-game concept was informed by [Tower Game by iamkun](https://github.com/iamkun/tower_game), which is distributed under the MIT License. BLOCKTOWN's current Canvas engine and visual presentation are an independent implementation; no source files or artwork from that project are bundled here.
