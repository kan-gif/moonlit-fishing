# 秋月夜 · Moonlit Fishing

[![make.fun · best-fishing-game-20261213-1200](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/kan-gif/moonlit-fishing/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/kan-gif/moonlit-fishing/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

A 90-second moonlit fishing game: cast from a wooden dock under an autumn moon,
watch the bobber, and reel in at the exact moment a fish bites. Every catch is
counted in the on-screen log, and the day ends with a settlement panel showing
what the whole catch was worth in coins.

Built as an entry for the make.fun "Make the best fishing game" bounty.
Original idea, art (drawn in code on a canvas), names and sounds (generated
with Web Audio) — no external assets and no network requests.

## How to play

1. **Hold** the button, the mouse, a touch, or the **Space** key to charge
   your cast. The power meter sweeps back and forth.
2. **Release** in the golden zone (62–84%) for the best cast and better
   rare-fish odds. The line flies out and the bobber lands on the water.
3. **Watch the bobber.** When it dips and the "!" appears, click / tap /
   press Space immediately to reel in. Reacting in under 420 ms earns a
   1.5x bonus; consecutive catches build a combo.
4. Fish are added to the **今日渔获日志 (today's catch log)** with their coin
   value, and the HUD tracks score, time left, catch count, combo and total
   coins. When the 90 seconds run out, the settlement panel lists every
   species caught and the day's total worth.

Species range from the common 小鲫鱼 (small crucian carp) through 金鲤鱼
(golden carp), 月光鳗 (moonlight eel) and 红枫锦鲤 (red-maple koi) to the
legendary 秋月龙鱼 (Autumn Moon dragon fish) — plus the occasional old boot.

## Controls

- Mouse / touch: hold and release the on-screen button; click to reel in.
- Keyboard: hold and release **Space** to cast; press Space to reel in.

## Run locally

No dependencies and no build step. The game is a single static file:

```bash
node serve.ts          # then open http://localhost:8080
```

or serve `game/` with any static HTTP server, or open `game/index.html`
directly in a desktop browser. It plays fully offline.

## Repository layout

- `game/index.html` — the complete game (canvas rendering, inline CSS/JS).
- `main.ts` — Node 22 entry point that copies `game/` and `screenshots/` to
  the output directory and writes `dossier.json` (set `MAKEFUN_OUTPUT_DIR`
  outside the grader).
- `vendor/makefun-game.ts` — the make.fun kit library, copied unchanged.
- `screenshots/` — real renders of the game (start, cast, catch, settlement).
- `shots.json` — the screenshot poses used to take them (`?shot=...`).
- `serve.ts` — a tiny static server for local play-testing.

## License

MIT — see [LICENSE](LICENSE). SPDX-License-Identifier: MIT
