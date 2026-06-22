# Neon Snake Arena

A small, real, fully playable Snake game in plain HTML, CSS, and JavaScript — no build step, no dependencies. Open `index.html` in a browser and play.

![Neon Snake Arena screenshot](docs/screenshot.png)

## Play

Open `index.html` directly, or serve the folder with any static file host (or GitHub Pages).

**Controls**
- Arrow keys or `WASD`
- Swipe on touch screens
- The on-screen direction pad

## Features

- **Real gameplay** — grid-based movement, real collision detection (walls and self), real food spawning that never overlaps the snake
- **Score** — +10 per orb eaten
- **Level** — increases every 5 orbs eaten, and the arena speeds up each level
- **Best** — persisted in the browser via `localStorage`, survives reloads
- **Game over panel** — shows the run's score vs. best, with working **Play again** (full reset) and **Reset best** buttons
- Fully responsive canvas, works on mobile and desktop

## Project structure

```
neon-snake-arena/
├── index.html        # entire game: markup, styles, and logic
├── docs/
│   └── screenshot.png
└── README.md
```

## Deploying with GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Set the source to the `main` branch, root folder.
4. Your game will be live at `https://<your-username>.github.io/<repo-name>/`.

## License

MIT — do whatever you like with it.
