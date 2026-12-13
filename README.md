# Ember Tide — a dawn fishing game

[![make.fun](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/lisaibo666/ember-tide-fishing/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/lisaibo666/ember-tide-fishing/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)

Competition: [Make the best fishing game on make.fun](https://make.fun/bounty/best-fishing-game-20261213-1200)

An original, complete fishing game that plays offline in a desktop browser
from its own static files. Built for the make.fun fishing-game bounty:
https://make.fun/bounty/best-fishing-game-20261213-1200

## Play

Open `game/index.html` in desktop Chrome (or serve `game/` with any static
server). No network requests, no build step, no assets — all art is drawn on
canvas and all sound is synthesised with WebAudio.

- **Hold mouse / Space** to charge a cast, release to throw. Further water is
  deeper water: rarer fish.
- Watch the bobber and the shadow circling it. When it bites, **click** fast
  to set the hook.
- **Hold to reel, release when the fish surges** — keep the line tension in
  the green or it snaps; let it go slack and the fish shakes free.
- Every catch is counted in the **catch log** (11 species, Common to
  Legendary), priced by weight, and added to the day's earnings.
- Spend earnings in the **tackle shop**: Willow Rod, Honey Bait, Brass Reel
  and Tide Charm upgrades change how far you cast, what bites, how the fight
  feels and what the day is worth.
- Morning quests pay bonuses. Keys: `L` log, `B` shop, `M` sound, `R` new day.

## Layout

- `game/index.html` — the whole game (markup, styles, canvas art, logic).
- `screenshots/` — real renders of the game in a browser.
- `main.ts` — Node 22 hand-in program: copies `game/` and `screenshots/` to
  `/output` (or `$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` with
  `buildDossier` from `vendor/makefun-game.ts` (kit copy, unchanged).
- `LICENSE` — MIT.

## Local check

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```
