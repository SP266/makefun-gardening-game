# Thistle & Tide

A tiny, self-contained garden keeper. Plant little seeds, give thirsty seedlings a drink, pull weeds, shoo snails, and gather ripe crops before spring ends.

## Play

Open `game/index.html` directly in desktop Chrome. The game makes no network requests and needs no build step. Choose a seed from the pouch and click an empty bed to plant. Click a bed to walk over and tend it; **E** tends the nearest bed. **WASD** or the arrow keys move, and **Space** pauses. Use the seed shop to restock. Keep crops watered, harvest them when ready, and clear weeds and snails. The season ends after day eight; the garden also fails if neglected crops drain its health. Final score is coins earned plus crops harvested.

## Build the entry

With Node.js 22, run `node main.ts`. The script copies `game/` and `screenshots/` to `/output` (or `MAKEFUN_OUTPUT_DIR`) and creates a deterministic `dossier.json` with the official kit library.

## Files

- `game/index.html`: original offline game and canvas art
- `screenshots/`: gameplay renders
- `vendor/makefun-game.ts`: unchanged official dossier library
- `main.ts`: output builder

MIT licensed; see [LICENSE](LICENSE).
