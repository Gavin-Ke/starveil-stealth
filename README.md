[![make.fun · best-stealth-game-20261216-1200](https://make.fun/badge/best-stealth-game-20261216-1200.svg)](https://make.fun/bounty/best-stealth-game-20261216-1200?utm_source=github&utm_medium=readme&utm_campaign=best-stealth-game-20261216-1200)
[![rank](https://make.fun/badge/best-stealth-game-20261216-1200/Gavin-Ke/starveil-stealth/rank.svg)](https://make.fun/bounty/best-stealth-game-20261216-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-stealth-game-20261216-1200)
[![reward](https://make.fun/badge/best-stealth-game-20261216-1200/Gavin-Ke/starveil-stealth/reward.svg)](https://make.fun/bounty/best-stealth-game-20261216-1200?utm_source=github&utm_medium=readme&utm_campaign=best-stealth-game-20261216-1200)

# ✦ Starveil

An original star-magic stealth game in **one static HTML file** — no build
step, no network, no external assets. Open `game/index.html` in a desktop
browser and play.

You are a small star-witch slipping through moonlit vaults. Steal every
**star shard**, learn the lantern patrols, and vanish through the **moon
portal** before a guard lays a hand on you.

## How to play

| Input | Action |
|---|---|
| WASD / Arrow keys | Move |
| Shift (hold) | Sneak — slow, silent, harder to see |
| Space | Dash — fast and loud, brief cooldown |
| Mouse click | Throw a pebble toward the cursor (guards investigate the sound) |
| P / Esc | Pause |
| R | Restart level |
| M | Mute |

## Stealth systems

- **Vision cones** — guards and (from level 2) sweeping cameras project
  lantern cones clipped by walls. A detection ring fills above whoever is
  noticing you; the HUD eye shows your worst exposure. Close movement at
  the edge of a cone still registers through **peripheral vision**.
- **Suspicion → investigation → chase** — partial detection or a noise
  sends a guard to look (with a wide search sweep on arrival); full
  detection raises an **alarm**, starts a chase, and the chasing guard
  **shouts nearby patrols over** to your last-seen spot. Break line of
  sight and hide to let it cool down.
- **Readable patrols** — dotted lantern routes show each patrol loop, and
  a small guide arrow points to the nearest shard, then the portal.
- **Footstep noise** — walking shows a dashed noise ring; guards hear
  inside it (walls muffle). Sneaking is silent, dashing is loud.
- **Stargrass** (green) hides you: shorter sight range, slower detection,
  muffled steps. **Moonshadow** (blue) dims you.
- **Pebbles** — limited per level; the landing ripple pulls nearby guards
  away from their patrols.
- **Objectives** — collect all shards to unlock the portal, then reach it.
  Finish a level with zero alarms for the **Ghost bonus**. Progress and
  best campaign score are kept in `localStorage`.

## Levels

1. **The Observatory Garden** — 2 guards, 2 shards. Learn the lanterns.
2. **The Clockwork Cloister** — 3 guards, 2 sweeping cameras, 2 shards.
3. **The Starvault** — 4 guards, 3 cameras, 3 shards. No mistakes worth making.
4. **The Moonlit Treasury** — 5 faster guards, 4 cameras, 3 shards, 6 pebbles.
   Every lantern knows your name.

Guard patrols are fixed, learnable loops with pauses to look around;
guards pathfind (BFS) when investigating, chasing, or returning to patrol.

## Tech notes

- Single file: `game/index.html` (inline CSS/JS, canvas rendering,
  synthesised WebAudio sound effects plus a soft ambient moonlit pad,
  per-level colour themes, swaying stargrass, deterministic starfield).
- Logical resolution 1200×720, scales to the window; keyboard + mouse.
- Screenshot staging for captures: append `?shot=1` … `?shot=4`
  (see `screenshots/README.md`).

## License

MIT — see `LICENSE`. All art, names, levels and code are original.
