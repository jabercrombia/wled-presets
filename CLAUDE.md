# WLED Light Config

WLED preset backups for Christmas lights. There is no code; the repo is JSON preset files plus `README.md`.

## Files

- `christmas.json`: static presets plus the "Christmas Playlist".
- `christmas-animation.json`: the same static presets plus animated ones, with the shuffled "christmas + animation" playlist.
- `christmas-sections.json`: solid-color Christmas themes, one color per section (roofline, pillar, garage, floods), in presets 2–6, plus the "christmas sections playlist" (1) that cycles them. Full white only goes on the garage. The pillar gets softened white (`255,220,180`) and the floods none.
- `christmas-ultimate.json`: the four `christmas.json` presets (2–5) plus icy twinkle (6) and C9 fairy (7) from `christmas-animation.json`, with the shuffled "ultimate christmas" playlist as preset 1. When a preset changes in another file, update its copy here too.
- `new-years-eve.json`: gold, white and midnight-blue presets (2–6) plus the shuffled "new years eve playlist" (1). Static presets 2–3, animated 4–6 (Twinklefox and Fairy, only IDs verified on 0.14.0). Presets 4 and 5 share the icy twinkle look with the other files, so update them together.
- Each file is a complete WLED preset backup. Restoring one replaces every preset on the controller, so each file must be self-contained: any preset a playlist uses must be in the same file.
- In every file, preset 1 is the playlist, and the controller's boot preset is 1, so uploading a file starts its playlist on boot. Keep the playlist at ID 1 when adding presets.
- When a static preset shared by `christmas.json` and `christmas-animation.json` changes, update it in both.

## Hardware

Read from the controller (WLED 0.14.0) on 2026-12-03. Its address is in `CLAUDE.local.md`, which is not committed.

| Output | GPIO | Pixels | Runs |
|--------|------|--------|------|
| 1 | 16 | 0–249 (250 configured, 242 wired) | 200 bullets on the roofline → 40 C9s on the pillar → 2 floods in the flower bed |
| 2 | 3 | 250–309 (60) | 60 C9s around the garage |

| Segment | Pixels | What it lights | Range in presets |
|---------|--------|----------------|------------------|
| 0 | 0–199 (200) | Roofline, bullet pixels | `start` 0, `stop` 200, grouping 3, spacing 2 |
| 2 | 200–239 (40) | Pillar C9s | `start` 200, `stop` 240 |
| 3 | 240–241 (2) | The two floods (confirmed by test) | `start` 240, `stop` 242; steady color, never full white |
| 1 | 250–309 on the controller | Around the garage, 60 C9s | No `start`/`stop`; WLED uses the range saved on the controller |

- **Voltage drop:** the floods sit at the far end of output 1. Full white there shows as red because the voltage sags; dim white looks white. Gold also showed as red at full brightness, because the green part cuts out first. So preset flood colors are steady, never white, and any flood color with green or blue in it is dimmed to 50%, so its brightest channel is 128. Pure red floods stay at full brightness. The proper fix is power injection: a separate fused 12 V feed from the supply to the end of the pillar or the floods. Pixels 242–249 on output 1 are configured but have no lights.
- Pixel counts were confirmed on 2026-12-03 by lighting test colors and checking them outside. The controller's JSON API is reachable from the user's terminal, but it was sometimes unreachable from Claude's shell, so give the user `curl` commands to run when that happens.
- C9s: two strings of Wally's Lights **12 V WS2811 C9 Pixabulb, 50 per string, 6" spacing**, IP68, 25.2 W (2.1 A) per string, so about 0.5 W per bulb. 60 are on the garage (segment 1) and 40 on the pillar (segment 2).
- Roofline (segment 0) pixels: Wally's Lights **Pro 12 V WS2811 xConnect resistor bullet pixels**, about 0.25 W (0.022 A) each, 4" spacing, IP68. With grouping 3 and spacing 2, the 200 pixels form 40 groups.
- Controller: **QuinLED Dig-Quad**, an ESP32 board running WLED with 4 LED outputs, each with its own fuse. Those per-output fuses are what protect the LED wiring from the 600 W supply, so check that each one is sized for the wire it feeds. Each output is its own LED range under Config → LED Preferences. Only outputs 1 and 2 are in use.
- Flood lights: two **10 W RGB 12 V WS2811 floods**, 1 node (pixel) each, 0.9 A at full white, IP66, 120° beam. Wiring: red +, blue −, yellow data. Each flood shows one color at a time, so only steady colors or slow fades make sense on them.
- Power supply: Mean Well **LRS-600-12** (12 V, 50 A, 600 W; plan for at most 480 W continuous). The worst-case load is about 120 W: 200 bullets × 0.25 W = 50 W, plus 100 C9s × 0.5 W = 50 W, plus 2 floods × 10 W = 20 W. The supply has far more capacity than needed. 50 A can melt LED wiring before the supply's protection trips, so every output must be fused (the Dig-Quad has a fuse on each output). The supply is not weatherproof and must be kept in an enclosure outdoors.
- The "christmas" preset uses the Colorful effect (`fx` 34) with speed 0, so it stays still, and intensity 128. Intensity between 80 and 160 with palette 0 gives the standard red, gold, green and blue; outside that range it switches to pastels or the palette. Don't set colors one by one with the `i` array: on 0.14.0 those colors are lost at boot (the segments go black, as seen on 2026-12-07), because WLED doesn't keep them after it redraws.
- Pixel effects (twinkle, glitter, running stripes) work on all the bullets and C9s. Segment 3 (floods) always gets a steady color with `fx` 0.

## WLED conventions

- Playlist `dur` and `transition` are in tenths of a second: `6000` = 10 min, `1200` = 2 min, `7` = 0.7 s.
- Static presets play for 10 min in playlists, animated ones for 2 min.
- Playlist `r: 1` shuffles, and `repeat: 0` loops forever, so `end` is never reached.
- WLED stops a playlist (`"pl":-1`) as soon as anything else changes the lights. The controller is also controlled by Home Assistant. On 2026-12-04, an HA automation that applied preset 2 stopped the playlist right away, and the user disabled it. If a playlist stops, check HA automations and scenes first. Any automation should select preset 1 (the playlist) or only turn the light on.
- `sx` (speed) and `ix` (intensity) range from 0 to 255. Keep animations slow and calm so they don't bother the neighbors: speed about 30–50, intensity 100 or less.
- Effect (`fx`) and palette (`pal`) IDs differ between WLED versions. All IDs used were checked against the controller's 0.14.0 list (`/json/eff`, `/json/pal`): 0 Solid, 15 Running, 34 Colorful, 49 Fairy, 80 Twinklefox, 83 Solid Pattern, 87 Glitter, 102 Candle Multi; palettes 3 Colors 1&2, 5 Colors Only, 48 C9. Check them again after a WLED upgrade.
- The controller's JSON API (`/json/state`, `/json/cfg`, `/json/eff` at the address in `CLAUDE.local.md`) can be read to check the layout. Ask before writing to it, because that changes the live lights.

## Workflow

- Edit the JSON with a short Python script (`json.load` / `json.dump(indent=2)`), not by hand, and make sure every preset file still parses afterwards.
- Keep `README.md`'s preset tables in sync with the JSON.
