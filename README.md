# Aurora Curling

[![make.fun bounty](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/7jfct2h686-ops/aurora-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/7jfct2h686-ops/aurora-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)

Entered in the [make.fun best curling game bounty](https://make.fun/bounty/best-curling-game-20261228-2125).

A complete, original curling game that plays offline in a desktop browser
from static files. No network requests, no download, no login, no payment.

![Screenshot](screenshots/shot-1.jpg)

## Play
Open `game/index.html` in Chrome. You (red) vs Aurora AI (gold):
4 ends, 4 stones each per end, alternating throws, hammer to the loser of the last end.

- **Aim & throw:** drag on the ice (distance = power), release to throw.
  Or move the mouse to aim and hold/release SPACE.
- **Curl:** Q = curl left, W = straight, E = curl right (or the buttons).
- **Sweep:** hold mouse / SPACE / the Sweep button while your stone slides —
  it travels farther, curls less, and leaves a melting brush trail.
- **Rules:** stones stopping short of the hog line are removed; closest stone to the
  button scores one point for every stone beating the opponent's best.
- The AI draws to the house and attempts takeouts when you sit shot stone.

## Files
- `game/index.html` — the whole game (single file, canvas + WebAudio, no assets)
- `main.ts` — Node 22 entry builder; copies `game/` and `screenshots/` to
  `/output` (or `$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` via
  `buildDossier` from `vendor/makefun-game.ts`
- `vendor/makefun-game.ts` — copied unchanged from the official make.fun kit
- `screenshots/shot-1..4.jpg` — real renders of the game
- `LICENSE` — MIT

## Local check
```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```
