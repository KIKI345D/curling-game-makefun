# 冰壶对决 Curling Clash

A complete, original curling game that plays offline in a desktop browser.
Single static file, no network requests, no libraries.

## Play

Open `game/index.html` in a desktop browser (or serve the folder:
`node serve.ts`, then http://localhost:8080).

- You are red, the AI is yellow. 3 ends, 4 stones each per end.
- Mouse aims, hold to charge power, release to throw.
- Q / E choose curl direction; the stone bends toward its spin as it slows.
- Hold Space (or the sweep button) while your stone slides to sweep:
  it travels farther and curls less, leaving a visible brush trail.
- Closest stone to the centre scores; count every stone closer than the
  opponent's best. The scoring team throws first next end (hammer passes).
- Take-outs, draws and guards are all live tactics: equal-mass elastic
  collisions, hog line, tee line, back line and house rings drawn to scale.

## Layout

- `game/index.html` — the whole game (canvas, physics, AI, sound).
- `screenshots/` — 3 screenshots (aim/power, sweeping trail, house scoring).
- `main.ts` — make.fun entrypoint: copies `game/` + `screenshots/` to the
  output dir and writes `dossier.json` via `vendor/makefun-game.ts`.
- `vendor/makefun-game.ts` — make.fun kit library, copied unchanged.
- `BUILD_LOG.md` — how the game was built and calibrated.
