# Stock Firmware

Back to [[KW18 Overview|Home]]

What the KW18's own firmware (version 2806, `firmware/stock/kw18-stock-2806.bin`) does, and how, from its disassembly. The pins and chips are in [[Hardware]], the watch faces in [[Stock Watch Faces]], the commands as the vendor app sends them in [[BLE Protocol]].

How sure each part is:
- **read**: followed in the code;
- **seen**: also checked on the watch;
- **likely**: the best reading, not yet checked.

## How it's organised (read)
- **Main loop**, `0x3830`, one pass:
  - the software timers (`0x1A38`);
  - Bluetooth (`0x14DF8`);
  - the inputs (`0x555C`): button, touch key, charger;
  - the stopwatch and sport counters (centiseconds, at `0x80B4D4` and `0x80B530`);
  - `0xC450`;
  - the UI state machine (`0x21DC`);
  - the sleep decision (`0x1F10`, see [[Hardware]]).
- **One-second tick**, `0xBE94`:
  - advances the clock (`0x80B3E8`);
  - counts the timers down;
  - once a minute runs the timed checks: raise-to-wake window, sedentary reminder, measurement durations, the live-readings reply.
- **Screens:**
  - `0x6CE4(screen, mode)` asks for a screen;
  - `0x9470(screen)` draws it (a 46-way switch, table at `0x19588`);
  - `0x80B2DC` holds the display state: byte 0 is 1 waking, 2 on, 3 going off; byte 2 the screen; byte 3 the screen for timers.
  - Screen 46 means "off": nothing is drawn.
  - While screen 1, 31, 42, 44 or 45 is up, `0x6CE4` won't replace it.
- **Inputs to screens:** the input code sets event bits in `0x80B4D0` (bytes 0 and 1). `0x21DC` reads them once a pass, picks the next screen, and clears them. Per-screen input handling is in `0xA51C`: two tables at `0x19674` and `0x19728`, most likely press and long press.
- **Flags:** bits in `0x80B4F4`–`0x80B4FB` switch features on (raise to wake, DND, 12-hour time, sedentary, step push, "busy" for sleep).
- **Settings** live in RAM at `0x80B0C0`, with the same layout as flash `0x78000`. Dirty bits in `0x80B050` ask for a save.

## Bluetooth (read)
The attribute table's flash copy starts at `0x18BCC` (SDK `attribute_t`, 24 bytes each).

| Service | What |
|---|---|
| `1800` GAP | name `2A00` (29 bytes, from settings), appearance `2A01`, connection parameters `2A04` |
| `1801` GATT | service changed `2A05` |
| `180A` Device information | PnP ID `2A50` only |
| **`1812` HID** | protocol mode, boot keyboard in/out, 3 reports, report map, HID information, control point. The report map (`0x18B70`, 25 bytes) is one **Consumer Control** report (ID 2, one 16-bit usage, 1–`0x28C`): the watch can send media keys to the phone. That is the usual route for a camera shutter (volume up) and music keys |
| `180F` Battery | level `2A19` with notifications |
| **`56FF`** vendor | `33F4` notify (replies), `33F3` write (commands; callback `0xE130`) |
| Telink OTA | `00010203-0405-0607-0809-0A0B0C0D2B12`, write callback `0x17145`, read `0x1742D` |

## Commands the firmware handles (read)
The dispatcher `0xE130` takes packets of more than 3 bytes and copies up to 40 bytes to `0x80B500`. It handles opcodes up to `38` through a jump table at `0x1AFB8`; any other opcode is ignored.

| Op | What the code does |
|---|---|
| `01` time | checks the sum (an error bit in the reply otherwise). At a new day it resets the daily counters and moves the day slot. Stores the time, then sends the data-days reply |
| `02` profile | height (≥ 60) and weight (≥ 20) to settings `+0x51/+0x52`, unit `+0x53`, temperature unit `+0x54`, step goal (bytes 13–15, big-endian) to `0x80B388+2` |
| `03` activity | sends today's totals (`0xDB80`) and turns on the push of new totals |
| `04` find watch | `[04, on]`: shows screen 32 and vibrates (seen) |
| `07` camera | `[07, 1]` opens the camera screen (35); `[07, 0]` closes it |
| `08` sedentary | on/off, days, start and end time, to `0x80B388+0x39..0x3D` |
| `0A` | stores a 32-bit value at `0x80B688`. Not in the vendor app's list; meaning open |
| `0B` battery | sends `0B percent charging` (`0xDD98`) |
| `0C` device info | `0xDFEC` |
| `0D` alarm | 5 slots of 6 bytes at `0x80B400`: slot, type, hour, minute, days mask |
| `0E` | `[0E, 1]` restart, `[0E, 2]` clear all data (`0x4DB4` → `0x42F8`, which erases `0x1D000` and `0x7E000`) |
| `0F` data days | sends the bit mask of days with history |
| `12` notification | reassembled from several packets into up to 147 bytes; a cut message ends with "…". Stored in flash (see below) |
| `15` 12/24 h | `1` = 12-hour (flag `0x80B4F9` bit 6) |
| `17` sport history | sends the sport records, if any |
| `1A` language | 0–28 to settings `+0x55`, then saved and redrawn |
| `1B` raise to wake | on/off (`0x80B4F4` bit 3), start and end time to `0x80B388+0x3E..0x41` |
| `1D` weather | `[1D, 0, 1, icon, temperature]` to `0x80B4F0` |
| `21` do not disturb | hours ≤ 23 and minutes ≤ 59 checked; on/off (`0x80B4F5` bit 5), window to `0x80B388+0x35..0x38` |
| `22` auto sync | turns the push of new totals on or off (as `03`) |
| `24` day history | day 0–6; finds that day's slot and sends its 15-minute records |
| `2A` screen-on time | `[2A, 1, seconds 1–30]` to settings `+0x4F`; `[2A, 0]` asks |
| `2C` device name | `[2C, 1D, 1, name…]` up to 13 bytes to settings `+0x32`; it renames the watch and updates its advertising. `[2C]` asks |
| `36` motion state | `0xE0B4` |
| `38` live readings | `[38, on, seconds]`: sets the measuring flag (`0x80B130` byte 0 bit 7) with that duration. Every pass of the tick it sends `38 01 seconds HR systolic diastolic SpO₂` (`0xE070`); `[38, 0]` stops |

**Ignored** by the dispatcher (the jump table sends them to the exit), even where the vendor app sends them:
- `05` disconnect alert, `06`, `09` sleep window, `10`, `11`, `13`;
- `14` measure now, which matches what was seen;
- `16`, `18` face switch, `19` auto measure, `1C` alarm label, `1E`, `1F`, `20`, `23`;
- `25` custom face;
- `26`–`29` water, SOS, period, `2B`, `2D`–`35`, `37`.

⚠️ **Open:** [[BLE Protocol]] records two observations from the watch:
- `19` with interval 1 made the watch start measuring;
- `38` only reports and doesn't start a reading.

The code says the opposite on both: `19` is never handled, and `38` sets the measuring flag. A likely explanation is that a reading takes about 80 s to settle, so the first `38` replies carry old values. To check on the watch with `38` alone.

## Screens (read; icons rendered from the flash)
Mock-ups drawn from each case's own draw calls. The labels are pictures in English, or in Spanish when the language is 2; other languages get the English ones.

| # | Screen | Shown by |
|---|---|---|
| 1 | **HELLO** (65×17 at 47, 31) | power on (`0x5E00`) |
| 2 | the watch face (one of three, settings `+0x50`) | the default; the input machine; start-up |
| 3 | steps (shoe icon, number, "steps") | menu |
| 4, 5 | distance (pin), calories (flame) | menu |
| 6 | sleep (moon) | menu |
| 7 | messages (speech bubbles) | menu |
| 8 | heart rate (heart) | menu |
| 9 | Sport (runner) | menu |
| 10 | stopwatch | menu, the sport/stopwatch code |
| 11 | More | menu |
| 12–14 | a submenu with orange icons: info, QR code, find phone | More |
| 15, 16 | Power off, Restart | More |
| 19–21, 28–30 | the stopwatch and sport pages (drawn by `0x8FE8`, `0x90AC`, `0x9178`) | inside Sport and the stopwatch |
| 22, 23 | message list and message text (font below) | messages, a new notification |
| 26, 27 | heart-rate measuring | the HR screen, `38` |
| 31 | find phone (phone icon) | the find-phone item |
| 32 | find watch (watch icon) | `04` |
| 33 | charging (green lightning) | the charger |
| 34 | alarm: the time beside an alarm-clock icon | the alarm check (`0xC694`) |
| 35, 36 | camera, shutter | `07`; a press while the camera is open |
| 37 | step goal reached (medal) | the step counter (`0xB190`) |
| 38 | low battery (red lightning) | the battery code (`0x3CB4`) |
| 39 | sedentary reminder (person sitting) | the tick (`0xBE94`) |
| 40 | a text page (`0x80B540`) | likely the info page |
| 41 | QR code (the vendor app's download link) | QR code item |
| 42 | firmware update (up arrow) | the OTA start |
| 44 | off (dark) | power off, flat battery |
| 45 | **BYE** (37×17 at 61, 31) | power off, flat battery (`0x3CB4`) |
| 46 | screen off | the screen-on time running out, `07 0` |

Numbers 0, 17, 18, 24, 25 and 43 draw nothing.

## Features (read unless marked)
- **Steps, distance, calories.**
  - The accelerometer FIFO is read on a timer; steps are added by `0xB190`.
  - Distance comes from a cadence table (`0x1AF54`, `0x1AF60`, `0x1AF74`) and the height. Calories come from the distance and the weight.
  - Today's totals are at `0x80B388` (+6 steps, +22 distance, +26 calories).
  - Reaching the goal shows screen 37 (how often isn't traced).
- **History.** Every 15 minutes a 20-byte record goes to the activity log:
  - `24`, the time, the steps, two more counters;
  - 15 two-bit sleep and motion states.
  - Five day slots in the settings point into the log; `24` sends a day's records.
- **Sleep.** `0x47BC` reads the log's two-bit states (deep, light, awake) back from flash and adds up the minutes for the sleep screen and the `03` totals. `09` (sleep window) is ignored, so the hours it counts are fixed in the firmware (*likely*; not traced).
- **Heart rate, blood pressure, SpO₂.**
  - One optical sensor at I²C `0x38` ([[Hardware]]), driven by `0xD5B4` while the measuring flag is set.
  - The library at `0x17E18`–`0x18044` turns the samples into all three values.
  - The values are at `0x80B130`: +2 HR, +4 systolic, +6 diastolic, +8 SpO₂.
  - Started from the heart-rate screen or by `38`. No periodic measurement was found.
- **Alarms.** Five, checked by `0xC694`, which reads them at `0x80B400`. A match shows screen 34 (vibrating too, *likely*).
- **Sedentary reminder.** Checked in the tick: inside its window and on its days, and only with the screen off, it shows screen 39 (the inactivity rule and the vibration are *likely*, not traced).
- **Do not disturb.** A window during which notifications don't vibrate or light the screen (*likely*: the window and flag are read, the gating code isn't traced).
- **Raise to wake.**
  - The accelerometer's movement interrupt goes to INT1, on PC1, which wakes the chip ([[Hardware]]).
  - It's only armed inside the window set by `1B`.
- **Notifications.**
  - Reassembled from `12`, shown on screens 22/23, and saved in flash at `0x1D000`–`0x1EFFF`.
  - The slots are 256 bytes, 15 per sector: app type, time, length, UTF-8 text.
  - Text is drawn with a **12×12 Unicode font** (`0x6520`; 18 bytes a glyph, from `0x6E000` to about `0x740CE`: the bases in its code, `0x6DDC0`, `0x6C980`, `0x62AE0`…, only point lower for code points it never draws). It covers:
    - Latin, Latin-1 and Latin Extended (U+0020–024F);
    - Greek and Cyrillic (U+0370–052F), Thai (U+0E00–0E7E), Vietnamese (U+1E80–1EFF);
    - general and CJK punctuation, and full-width forms.
  - Everything else gets one fallback glyph, so there are no Chinese, Korean or Arabic characters.
- **Weather.** The last `1D` is kept until replaced: an icon and the temperature, shown on the faces.
- **Find phone.** The menu item shows screen 31 and sends `06 01 01` to the phone, `06 01 00` to stop (codes from [[BLE Protocol]]).
- **Camera.**
  - `07 1` opens screen 35; a press takes a photo: screen 36, `06 02` to the app.
  - With the HID service it could also send a volume key (*likely*: the HID report path isn't traced).
- **Stopwatch and sport.**
  - Centisecond counters in the main loop.
  - Sport records are sent with `17` (the KW18 answers `97`, none, until one is recorded).
- **Power off and restart.** In the More menu: BYE, then deep sleep with PB3 and PB5 low; or a restart.
- **Battery.** Read by `0x3CB4` (ADC on PB1, also PB4); charging (33), low (38) and flat (45, then off) screens; `0B` pushed on change.

## Flash layout (read)
| Range | What |
|---|---|
| `0x00000`–`0x1BFFF` | the firmware (bank 0); code, then tables and small pictures from about `0x18000` |
| `0x1C000`–`0x1CFFF` | zeros (erased by `0x1FB0` with the ends of both banks: part of the update logic, *likely*) |
| `0x1D000`–`0x1EFFF` | notifications, 256-byte slots |
| `0x1F000`–`0x1FFFF` | empty |
| `0x20000`–`0x3BFFF` | the second bank (update target) |
| `0x3C000`–`0x67FFF` | graphics: faces, icons, labels, pictures (RGB332 and 1-bit) |
| `0x68000`–`0x6DFFF` | zeros, referred to by nothing in the code (checked 2026-12-20) |
| `0x6E000`–`0x740CE` | the 12×12 Unicode font |
| `0x74000` | SDK pairing storage (disabled) |
| `0x76000` | the MAC address. Blank: stock makes one up (`A5:48:E3` and three random bytes) and saves it (`0x2160`) |
| `0x77000` | SDK: crystal calibration (empty on this watch) |
| `0x78000` | settings, below. First byte above 5 (blank): stock erases settings and history and saves its defaults (`0x471E`) |
| `0x79000`–`0x7BFFF` | activity log, 20-byte records, 2 KB pages: `(slot + 0xF2) << 11` for slots 0–5, and `0x7B800` by itself (corrected 2026-12-20; the dump only had data to `0x7AFFF`) |
| `0x7D000`–`0x7FFFF` | used by `0x054C`, `0x2CFC` and `0x42F8`; empty in the dump |

### Settings, `0x78000` (and RAM `0x80B0C0`)
| Offset | What |
|---|---|
| `+00` | the current day slot |
| `+01`… | 5 day slots, 8 bytes each: day-start time (u32), position in the log |
| `+32` | device name, 13 bytes (`KW18`) |
| `+4F` | screen-on time, seconds |
| `+50` | watch face, 0–2 |
| `+51`, `+52` | height (cm), weight (kg) |
| `+53`, `+54` | distance unit, temperature unit |
| `+55` | language |
| `+56` | open |

## Not yet traced
- The full menu order and which input moves where (`0x21DC`, `0xA51C`).
- `0A`, `36` and settings `+56`.
- How DND and the HID reports are used.
- What `0x7D000`–`0x7FFFF` hold.
- The `19`/`38` question above.
