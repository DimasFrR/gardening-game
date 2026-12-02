# Sprout Valley — Grow the Best Garden

A make.fun entry for **"Make the best gardening game"** ($100, 50 paid
places, 1st $20; deadline Thu 3 Dec 2026 05:00 WIB).

An original single-file HTML5 gardening game: plant, water and harvest
crops on an 8×5 grid, pull weeds, squash pests, buy upgrades, and beat
the season goal before the Harvest Festival. 100% offline — all art and
sound are drawn/synthesised in code, no external URLs.

[![make.fun · best-gardening-game-20261201-2200](https://make.fun/badge/best-gardening-game-20261201-2200.svg)](https://make.fun/bounty/best-gardening-game-20261201-2200?utm_source=github&utm_medium=readme&utm_campaign=best-gardening-game-20261201-2200)
[![rank](https://make.fun/badge/best-gardening-game-20261201-2200/DimasFrR/gardening-game/rank.svg)](https://make.fun/bounty/best-gardening-game-20261201-2200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-gardening-game-20261201-2200)
[![reward](https://make.fun/badge/best-gardening-game-20261201-2200/DimasFrR/gardening-game/reward.svg)](https://make.fun/bounty/best-gardening-game-20261201-2200?utm_source=github&utm_medium=readme&utm_campaign=best-gardening-game-20261201-2200)

## Play

Serve locally (`node serve.ts`, then open http://localhost:8080) or open
`game/index.html` in a browser.

| Input | Action |
|---|---|
| WASD / Arrows | Move the gardener |
| E / Space | Plant / water / harvest / pull weed / squash pest |
| 1–4 | Select seed (Carrot / Tomato / Strawberry / Pumpkin) |
| Click a plot | Walk there and work it; click a pest to squash it |
| B | Shop (Sprinkler, Fertilizer, Scarecrow, Golden Can) |
| P / Esc | Pause • M: mute |

Seasons rotate every 3 days (75 s days); each season has a bonus crop
worth 1.5x. Rain waters crops free. Harvest Festival every 12 days
pays a bonus. Best earnings are saved locally.

## Hand in

`main.ts` copies `game/` and `screenshots/` to `/output` and writes
`/output/dossier.json` (see the make.fun kit). Local test run:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```
