# Stock Watch Faces

The stock firmware 2806 has three built-in faces, picked on the watch. The phone can't switch them: `[18, n]` is ignored, see [[BLE Protocol]]. The face index is byte `0x50` of the settings block at RAM `0x80b0c0`.

Decoded from the code on 2026-12-16. Every asset decoded cleanly, which confirms the formats.

**Render them:** `python tools/stock_faces.py` (Pillow) draws all three from the stock image with random values; `--seed` repeats a render.

**Face 1 lives on in [[RetroWatch Firmware]]**: `firmware/faces/make_digital.py` rebuilds it from these same graphics as a RetroWatch face file, with its colour set from the app. (The user calls it "face 2", counting from 1.)

| Index | Routine | Look |
|---|---|---|
| 0 | `0x85c8` | blue/orange tech frame, colour digits |
| 1 | `0x8884` | cyan 1-bit digits on black, boxed weather panel |
| 2 | `0x8310` | red/orange/blue circuit frame, colour digits |

Each routine takes `(colon_on, full_redraw)`. A full redraw fills the screen black, then draws the frame and the static parts. Ticks only redraw the time.

## Graphics formats
- **Colour (RGB332):** one byte per pixel, rows top to bottom, drawn by `0x6944(x, y, w, h, [sp]=address)`. `0x115e4` sends each byte as RGB565 `RRR11 GGG111 BB111`, and byte 0 is black.
- **1-bit:** 8 rows per byte, bit = row & 7, byte = (row >> 3) × w + column. Drawn by `0x687c(x, y, w, h, [sp]=address, [sp+4]=RGB888 colour)` on black. Face 1's font lives in the code area at `0x19b20`; its colour is `0x00FFF7`.
- **Fills:** `0x62e8(x, y, w, h, [sp]=RGB888)`.

## What each face shows (screen 160×80)
**Faces 0 and 2** share one layout:
- time HH:MM: 20×28 digits at `0x3E080` (560 bytes each) at x 20/40/68/88, y 20; colon 8×28 `0x3F660` at x 60;
- date MM/DD: 8×13 font (`0x69a8`, digits at `0x411F8`, 104 bytes each) at (20, 54);
- Bluetooth glyph `0x417A8` at (60, 54) when connected (`0x14ca4() == 8`);
- temperature right-aligned to x 106, y 54;
- battery 16×10 at (110, 22): `0x3DD60` + level × 160, five levels of 20 %;
- weather icon 38×30 at (112, 30): `0x3F740` + icon × 1140; icon 5 is at `0x1A140` in the code area.

Frames:
- face 0: `0x65E81` top 160×21, `0x66BA1` bottom 160×14, `0x65C0B` left 14×45, `0x659EF` right 12×45;
- face 2: `0x3CC80` top 120×18, `0x3D4F0` bottom 120×18, `0x3C000` left 20×80, `0x3C640` right 20×80.

**Face 1** (cyan 1-bit glyphs; font base B = `0x19B20`):
- date MM.DD at (10, 6), 8×12 digits B+`0x52C`;
- steps, five digits with leading zeros, capped at 99999, at (10, 22);
- time 20×30 (B+480, 80 bytes each) at x 14/34/65/86, y 42; colon 11×30;
- seconds 14×22 (B+60, 42 bytes each) at (114, 50);
- weather panel: box at x 68–157, y 5–33; colour icon 20×20 `0x6508F` + icon × 400 at (71, 7); temperature from (94, 13); Bluetooth at (130, 13); battery 12×8 at (140, 15).

## Where the values come from
| Value | RAM |
|---|---|
| clock | `0x80b3e8`: +6 seconds counter (u32); month +16, day +17, hour +19, minute +20, seconds +21 |
| steps | `0x80b388` +6, u32 (the step screen with the shoe icon reads the same) |
| battery % | `0x80a9c8` |
| temperature | `0x80b4f0` +1, sign and magnitude; unit flag at settings +`0x54`. Shown as `-`, up to two digits, `°C`/`°F`; `--C` with no weather |
| weather icon | `0x80b2d8`, mapped from the phone's code by the jump table at `0x19640` |

## Weather icons
| Phone code | Icon slot |
|---|---|
| 1 sunny | 0 sun |
| 12 fog | 1 cloud and wind |
| 3–6 rain, storm | 2 |
| 7–9 snow, sleet | 3 |
| 2 overcast | 4 cloud |
| 0, 10, 11 and anything else | 5 partly cloudy |

⚠️ **Vendor bug:** in the colour icon set (faces 0 and 2), slot 2 is drawn as snowflakes and slot 3 as raindrops. So on those faces rain shows as snow and snow as rain. Face 1's icon set has rain in slot 2, so it's right. Not yet seen on the watch.
