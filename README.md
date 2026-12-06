# WICK — Keeper of the Last Light

[![make.fun · best-point-and-click-game-20261206-2000](https://make.fun/badge/best-point-and-click-game-20261206-2000.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000)
[![make.fun rank](https://make.fun/badge/best-point-and-click-game-20261206-2000/PandiChang/wick-keeper-of-the-last-light/rank.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000)
[![make.fun reward](https://make.fun/badge/best-point-and-click-game-20261206-2000/PandiChang/wick-keeper-of-the-last-light/reward.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000)

Entry for the make.fun bounty **"Make the best point and click game"**
([best-point-and-click-game-20261206-2000 on make.fun](https://make.fun/bounty/best-point-and-click-game-20261206-2000)).

WICK is a complete, original point-and-click adventure in a single static file: a brass lighthouse keeper relights the great lamp — or rings the fog bell — to save the mail ship Meridian from the reef. No build step, no server, no network requests — open it and play.

## The story

Ten o'clock on the worst night of the year. The great lamp of Gloam Bay has
gone out, the fog is thick enough to lean on, and the mail ship *Meridian* is
steering straight for the teeth of the reef — because the light she steers by
is yours.

You are **Wick**: three feet of brass, one candle of a brain, and the only
keeper on duty. Explore the lighthouse, outwit a cat, take advice from a gull
captain, and get the light turning again — or find another way to be loud.

A full run takes about five minutes. The puzzles are fair: everything you
need is visible somewhere, the gull will more or less tell you the recipe if
you keep bothering him, and using the wrong thing in the wrong place costs
you a joke, never the item — there are no dead ends.

## How to play

- **Play it:** open `game/index.html` in a desktop browser (Chrome works
  best). Everything runs from the file itself, offline.
- **Look at things:** click a hotspot.
- **Use things:** click an item in your pockets, then click a thing in the
  world. Click the item again to examine it. `Esc` puts it back.
- **Keyboard:** `Tab` moves between hotspots, `Enter` uses one, `H` toggles
  hotspot labels.
- There are **two endings**. The lamp is the obvious one. The shore bell is
  the other.

## What's inside

- 4 hand-drawn SVG scenes: the Lamp Room, the Keeper's Quarters, the
  Storeroom, and the Shore
- 6 inventory items and a chained puzzle line (a fish, a cat, a key, a
  drawer, and everything a lamp needs), plus a fully independent second
  solution
- Two voiced companions: Captain Biscuit (gull, retired) and Marmalade
  (cat, unbothered)
- Generated WebAudio sound — clicks, bells, a purring cat, and a low storm
  wind under everything, all synthesised in code; no audio files
- A walking, direction-flipping brass keeper with a flickering candle

## Why it's built this way

One file, because a lighthouse game should work the way a lighthouse does:
on its own, in the dark, with nothing coming in from outside. SVG for the
art because the scenes double as the game's map — every hotspot sits exactly
on the thing it names, and the source stays readable enough to audit. The
state machine is deliberately small and every wrong move has a written
answer, which is how the game avoids the classic point-and-click sin of the
one pixel you didn't click and the one combination the author forgot.

## Tech

- `game/index.html` — the whole game: HTML, CSS, JavaScript and SVG art in
  one file (~64 KB), zero dependencies, zero network requests
- `main.ts` — the make.fun launcher entry (Node 22), per the bounty kit
- `vendor/makefun-game.ts` — copied unchanged from the bounty kit
- `screenshots/` — real renders of the game, taken from its own code
- Play-tested end-to-end with a scripted browser playthrough covering both
  endings and the wrong-order failure branches

## Run it

```sh
open game/index.html
```

Or serve it locally and open http://localhost:8080 — the game runs from its
own files, offline, in a desktop browser.

## License

MIT — see `LICENSE`.
