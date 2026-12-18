# Screenshots — capture guide

The game ships with staged screenshot states so captures show the real
systems (vision cones, hiding, cameras, pebbles, alarm, portal) instead of
an empty first frame. Each is a genuine rendered frame of `game/index.html`.

## How to capture (desktop Chrome)

1. Open `game/index.html?shot=1` (then `?shot=2`, `?shot=3`, `?shot=4`).
2. Size the window so the canvas fills it (logical size 1200×720).
3. Capture the canvas area and save as PNG, long edge ≤ 1280, ≤ 256 KiB
   each (1200×720 PNGs of this palette compress well under that).

Headless equivalent:

```sh
for i in 1 2 3 4; do
  google-chrome --headless --no-sandbox --hide-scrollbars \
    --window-size=1200,720 --virtual-time-budget=2500 \
    --screenshot=screenshots/shot$i.png \
    "file://$PWD/game/index.html?shot=$i"
done
```

## What each shot shows

| File | State | Systems on display |
|---|---|---|
| `shot1.png` | Title over Level 1, guards patrolling behind | Title, level select, lantern vision cones, stargrass, shard, portal |
| `shot2.png` | Level 1, sneaking in stargrass, guard suspicious | "hidden" state, detection ring + `?`, cone clipped by walls, pebble aim line |
| `shot3.png` | Level 2, pebble mid-flight | Sweeping camera cone, pebble arc + landing ripple, moonshadow tiles |
| `shot4.png` | Level 4 Treasury, alarm chase, portal open | Red chase cone + `!`, noise ring, 5 guards, all shards collected, open moon portal |

> Note: PNGs were not generated in the build sandbox (its bundled Chromium
> refuses to start without a WebGL domain policy). Capture them with the
> commands above in any desktop Chrome before submitting; the staged
> `?shot=` states make this a one-minute job.
