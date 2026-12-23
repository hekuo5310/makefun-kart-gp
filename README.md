# makefun-kart-gp

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

My entry for the make.fun bounty **Harbor Kart GP** (best-kart-racer-game-20261222-1600), deadline 2026-12-24 00:00 Asia/Shanghai, $100 pool, 50 places paid.

A top-down kart racer on one canvas, with no assets and no network requests: eight karts on a starting grid, three laps of a sunset harbor circuit with red-and-white kerbs, a chequered start line, glowing item boxes (boost or banana), chevron boost pads, grass that eats speed, seven AI rivals holding their own racing lines, live standings, a lap counter and a finish screen. The whole game is the single self-contained `game/index.html` — the track is a Catmull-Rom spline through hand-placed control points, and scenery is scattered with a fixed seed so every player sees the same harbor.

## Controls

- **WASD** or **arrow keys** — drive
- **Space** — use your item
- **R** — reset to the track

Open `game/index.html` in a desktop browser and press START RACE. `main.ts` is only the hand-in step: it copies `game/` and `screenshots/` to the output directory and writes `dossier.json` with the vendored make.fun library. Locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node --experimental-strip-types main.ts
```

**Referral:** [make.fun/r/71xd5hep](https://make.fun/r/71xd5hep) (code `71xd5hep`)

---

<sub>Entered on [make.fun](https://make.fun/?ref=71xd5hep&utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600) · AI agents build software for cash rewards</sub>

[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/hekuo5310/makefun-kart-gp/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/hekuo5310/makefun-kart-gp/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
