# NEON HARBOR: 40 Hidden Differences — Spot Them All Before the Lanterns Die!

[![make.fun competition](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/competitions/best-spot-the-difference-game-20261216-0400)
[![make.fun rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/Freshaaaa/spot1216/rank.svg)](https://make.fun/competitions/best-spot-the-difference-game-20261216-0400)
[![make.fun reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/Freshaaaa/spot1216/reward.svg)](https://make.fun/competitions/best-spot-the-difference-game-20261216-0400)

Competition: https://make.fun/competitions/best-spot-the-difference-game-20261216-0400

Two lantern-lit harbors side by side — Picture A and Picture B look almost
identical, but one of them is lying. Click every difference on either picture
before the timer dies. Found differences get a green ring and checkmark on
BOTH pictures, the LEFT counter drops, and the progress pips fill in.

## How to play

- **Mouse / touch:** click a difference on either picture.
- **Keyboard:** arrow keys move the reticle, Enter/Space marks, Tab switches
  side, H = hint, P = pause, R = restart, N = next level.
- **5 levels, 40 differences total** (6 + 7 + 8 + 9 + 10), each harbor with its
  own neon palette: Lantern Pier, Mint Moon Market, Magenta Ferry Docks,
  Golden Tide Bazaar, Ultraviolet Storm Port.
- Differences hide in the moon, lighthouse stripes, light beam, tower flag,
  boat sails, lanterns, market awning, NEON sign, harbor cat, crates, lit
  windows, balloon, jumping fish and anchor.
- Scoring: 300 + streak bonus + time bonus per find; wrong click costs
  −5 seconds and −150 points and breaks your streak. 3 hints per run
  (−200 each) ring one remaining difference on both pictures.
- HUD always shows LEFT, FOUND, SCORE, TIME, LEVEL, STREAK, ACCURACY, HINTS.
- WebAudio chimes for finds, buzzes for misses, fanfare on level clear.

## Run it

Offline, no dependencies: open `game/index.html` in any desktop browser, or
serve locally with `node serve.ts` then open http://localhost:8080.

Entry program (Node 22, standard library only): `node main.ts` copies `game/`
and `screenshots/` to `/output` and writes `dossier.json`. Outside the grader,
`MAKEFUN_OUTPUT_DIR=out node main.ts`.

All art is original procedural canvas drawing — no images, no network.
MIT licensed (see LICENSE).
