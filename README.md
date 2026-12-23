# Neon Harbor Kart — Sunset Grand Prix

[![make.fun kart racer bounty](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/zhangjing889527-del/neon-harbor-kart/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/zhangjing889527-del/neon-harbor-kart/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)

A complete, original kart racer that plays offline in a desktop browser.
Open `game/index.html` — no server, no network, no dependencies.

Eight karts line up on a sunset harbor circuit — cranes, a lighthouse,
lanterns and neon rumble strips. You start last on the grid. Three laps
later, somebody crosses the line first. Make it you.

## The race

- **8 karts, 3 laps** — live position, standings with gaps, lap counter,
  race timer, minimap and speedometer.
- **Item boxes** — drive through the glowing `?` boxes to pick up:
  - 🌶 **Chili Nitro** — a burst of flame-boosted speed
  - 🫧 **Bubble Shield** — blocks ink and bumps for 9 seconds
  - 🧲 **Star Magnet** — pulls in the next item box from any lane
  - 🖋 **Ink Slick** — drop it behind you and watch a rival spin out
  - Trailing racers draw stronger items, so the finish stays contestable.
- **Boost pads** on the straights, **drift charging** through the crane
  bend (hold Shift, release for boost), off-road slowdown, rival AI that
  dodges slicks, fights for the racing line and drops ink of its own.
- Pick your kart colour on the title screen; finish to see your total
  time, best lap and the full classification.

## How to play

- **W A S D / arrow keys** — drive and steer
- **Shift** — drift (release a full charge for a boost)
- **Space** (or click the item slot) — use your item
- **Enter** — start / race again · **P / Esc** — pause · **R** — restart
- **Touch (phone / WeChat)** — on-screen buttons: hold gas, steer
  left/right, brake, drift, item, pause and START; portrait and
  landscape both work (landscape recommended).
- **M** — sound on/off. Engine, effects and music are synthesised in
  the browser (WebAudio) — no audio files.

Everything — track, karts, items, names, sounds — is original and drawn
in code (canvas + inline CSS/JS in a single HTML file). The game makes
no network requests and loads no external assets.

## Screenshots

Real renders of the game, taken by playing it:

- `screenshots/01-title-grid.png` — title, item legend and the grid
- `screenshots/02-start-grid.png` — countdown on the start line
- `screenshots/03-item-race.png` — item box picked up, pack racing
- `screenshots/04-finish.png` — crossing first, final classification

## Repository layout

- `game/index.html` — the complete playable game
- `screenshots/` — four real gameplay screenshots
- `main.ts` — the make.fun entry program (Node 22, standard library only);
  copies `game/` and `screenshots/` to `/output` and writes `dossier.json`
- `vendor/makefun-game.ts` — the make.fun kit library, copied unchanged
- `LICENSE` — MIT license

## License

MIT — see `LICENSE`.
