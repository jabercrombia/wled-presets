# WLED Light Config — Christmas

WLED presets for holiday lighting: Christmas, plus a New Year's Eve playlist.

There are five files. Each one is a complete preset backup, so upload **one** of them. In every file, **preset 1 is the playlist**.

- **`christmas.json`**: the original static presets and playlist.
- **`christmas-animation.json`**: the same static presets plus extra color schemes and animated effects, in a shuffled playlist.
- **`christmas-sections.json`**: Christmas color themes with a solid color per section (roofline, pillar, garage, floods), plus a playlist.
- **`christmas-ultimate.json`**: the `christmas.json` presets plus icy twinkle and C9 fairy, in one shuffled playlist.
- **`new-years-eve.json`**: gold, white and midnight-blue presets for New Year's Eve, in a shuffled playlist.

## `christmas.json`

| ID | Name               | Description                                  |
|----|--------------------|----------------------------------------------|
| 1  | Christmas Playlist | Cycles 4 → 3 → 5 → 2, 10 min each, loops forever |
| 2  | red/green          | Solid Pattern, alternating red and green     |
| 3  | red/white          | Solid Pattern, alternating red and white     |
| 4  | christmas          | Steady multicolor (Colorful effect, no motion) |
| 5  | gold/green         | Solid Pattern, alternating gold and green    |

## `christmas-animation.json`

| ID | Name                  | Type     | Description                                                  |
|----|-----------------------|----------|--------------------------------------------------------------|
| 1  | christmas + animation | Playlist | Shuffles presets 2–11; static 10 min, animated 2 min       |
| 2  | red/green             | Static   | Solid Pattern, alternating red and green                     |
| 3  | red/white             | Static   | Solid Pattern, alternating red and white                     |
| 4  | christmas             | Static   | Steady multicolor (Colorful effect, no motion)               |
| 5  | warm white            | Static   | Solid warm white, like old incandescent bulbs                |
| 6  | candy cane            | Animated | Running red and white stripes                                |
| 7  | icy twinkle           | Animated | Twinklefox in white, pale blue and silver-blue               |
| 8  | C9 fairy              | Animated | Fairy effect with the C9 bulb palette                        |
| 9  | gold/green            | Static   | Solid Pattern, alternating gold and green                    |
| 10 | christmas glitter     | Animated | Glitter over the C9 palette                                  |
| 11 | candle windows        | Animated | Candle Multi in warm amber tones                             |

The animated presets are set to run slowly and gently so they aren't distracting to neighbors. Speed (`sx`) and intensity (`ix`) range from 0 to 255; raise them to make an effect faster or busier.

Effect and palette IDs can differ between WLED versions. If a preset looks wrong, open it in the web UI and check that the effect name matches the table above.

## `christmas-sections.json`

Each theme gives every section a solid color.

| ID | Name                        | Roofline   | Pillar     | Garage     | Floods          |
|----|-----------------------------|------------|------------|------------|-----------------|
| 1  | christmas sections playlist | Cycles 2–6 in order, 10 min each, loops forever | | | |
| 2  | red/green                   | Red        | Green      | Red        | Green           |
| 3  | red/white                   | Red        | Soft white | White      | Red             |
| 4  | multicolor                  | Red        | Green      | Blue       | Gold            |
| 5  | green/gold                  | Green      | Gold       | Green      | Gold            |
| 6  | blue/white                  | Blue       | Soft white | White      | Blue            |

The pillar and floods are at the end of the roofline wire, so they get softened white or no white at all, to avoid voltage drop.

## `christmas-ultimate.json`

| ID | Name               | Type     | From                       |
|----|--------------------|----------|----------------------------|
| 1  | ultimate christmas | Playlist | Shuffles presets 2–7; static 10 min, animated 2 min |
| 2  | red/green          | Static   | `christmas.json`           |
| 3  | red/white          | Static   | `christmas.json`           |
| 4  | christmas          | Static   | `christmas.json`           |
| 5  | gold/green         | Static   | `christmas.json`           |
| 6  | icy twinkle        | Animated | `christmas-animation.json` |
| 7  | C9 fairy           | Animated | `christmas-animation.json` |

## `new-years-eve.json`

| ID | Name                   | Type     | Notes                                                |
|----|------------------------|----------|------------------------------------------------------|
| 1  | new years eve playlist | Playlist | Shuffles presets 2–6; static 10 min, animated 2 min |
| 2  | gold/white             | Static   | Gold and white, softened white on the pillar         |
| 3  | midnight blue          | Static   | Blue and white, softened white on the pillar         |
| 4  | icy twinkle            | Animated | Twinklefox in white, pale blue and silver-blue       |
| 5  | gold twinkle           | Animated | Twinklefox in gold, white and champagne              |
| 6  | midnight fairy         | Animated | Fairy effect in gold, white and blue                 |

## Playlist timing

Playlist durations (`dur`) and transitions are in tenths of a second: `6000` = 10 min, `1200` = 2 min, `7` = 0.7 s.

## Segments

All files use the same segment layout.

| Segment | Lights                  | LEDs                              | Grouping / Spacing |
|---------|-------------------------|-----------------------------------|------------
| 0       | Roofline, 200 bullets   | 0–200                             | group 3, space 2   |
| 2       | Pillar, 40 C9s          | 200–240                           | group 1, space 0   |
| 3       | Two floods (flower bed) | 240–242                           | steady color only  |
| 1       | Garage, 60 C9s          | set on the controller (250–310)   | group 1, space 0   |

The floods are at the far end of the roofline wire. Full white makes them look red because of voltage drop, so every preset gives them a steady, non-white color. Flood colors with green or blue in them (gold, green, blue) are dimmed to 50%, because at full brightness they also turn red.

## Usage

1. Open the WLED web UI.
2. Go to **Config → Security & Updates → Backup & Restore**.
3. Under **Restore presets**, upload one of the four files. Restoring replaces all presets on the controller.
4. Select **preset 1** to start the playlist.
5. One-time setup: in **Config → LED Preferences**, set **Apply preset at boot** to **1**. After that, whichever file is loaded starts its playlist whenever the controller turns on.
