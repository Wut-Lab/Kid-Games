# Kid-Games

A bunch of simple, AI generated games made for kids. Every game runs in a web browser on a computer, tablet or phone, in either orientation, with nothing to install.

Open [`index.html`](index.html) for a page that lists every game, or open a game's own `index.html` directly.

## Games

| Game | For | What it is |
| --- | --- | --- |
| [Truck Match](games/truck-match/) | Toddlers, about 2 to 4 | Flip cards to find pairs of trucks, diggers and other vehicles. Music, spoken names, vibration, a sticker book and a Dad Lock. |
| [Dino-Match](games/dino-match/) | Toddlers, about 2 to 4 | Tap the dinosaur that matches the picture as the herd wanders the meadow. Collections and a Dad Lock. |
| [Ladybug Maze](games/bug-maze/) | Toddlers, about 2 to 4 | Guide the ladybug out of the maze and collect stars. Collections and a Dad Lock. |
| [Little Pond](games/little-pond/) | Toddlers, about 2 to 4 | Catch the colored fish the octopus asks for. Jellyfish, Octo-Stars, a collection book and a Dad Lock. |

## How the repo is laid out

```
Kid-Games/
├── index.html            Launcher page that links to every game
├── games/                One folder per game
│   ├── truck-match/
│   │   ├── README.md     What the game is, how to play, grown-up notes
│   │   ├── index.html    The game itself
│   │   └── thumb.jpg     Picture shown on the launcher page (960 × 540)
│   ├── dino-match/       Also has css/, js/, assets/, art/ and tools/
│   ├── bug-maze/         Also has css/ and js/
│   └── little-pond/
├── CLAUDE.md             Notes for Claude when working in this repo
└── README.md             This file
```

Every game folder starts with its own `README.md`, which GitHub shows when you open the folder. Each game lives in its own folder under `games/` and doesn't depend on any other game, so one can be changed, copied or removed without touching the rest.

## Playing

- **Easiest:** double-click a game's `index.html`, or `index.html` at the top for the launcher.
- **From a local web server** (closer to how it runs online):

  ```bash
  python3 -m http.server 8000
  ```

  Then open <http://localhost:8000>.
- **Online:** turn on GitHub Pages for this repo (Settings → Pages → deploy from the `main` branch, root folder) and the launcher becomes the home page.

## Adding a game

1. Make a folder `games/<game-name>/`, using lowercase words joined by hyphens (for example `games/dino-match/`).
2. Put the game's start page at `games/<game-name>/index.html`. Keep its files inside that folder and use relative paths.
3. Add a `thumb.jpg` (960 × 540) and a short `README.md` (copy [Truck Match's](games/truck-match/README.md) headings).
4. Add the game to the `GAMES` list near the bottom of the top-level [`index.html`](index.html), and to the table above.
5. Give saved data (`localStorage`) keys a prefix unique to the game, such as `tm-` for Truck Match, so games don't overwrite each other's saves.
