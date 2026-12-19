# Kid-Games

Browser games for young kids. No build step, no package manager.

- Each game is self-contained in `games/<game-name>/` with `index.html`, `thumb.jpg` (960 × 540) and `README.md`. Don't make one game load files from another game's folder.
- When adding or renaming a game, update the `GAMES` list in the top-level `index.html` and the games table in `README.md`.
- Prefix each game's `localStorage` keys with something unique to it (`tm-save`, `dino-match:save`, `lp-save` so far).
- Games must work by opening `index.html` directly (file://) and on GitHub Pages: relative paths only, no `fetch()` of local files.
- Targets: phones and tablets in both orientations, plus desktop; touch, mouse and keyboard; 44 px or larger tap targets; respect `prefers-reduced-motion`.
- Truck Match is also published as a Claude artifact. When its `index.html` changes, republish the artifact too so the two stay the same.
