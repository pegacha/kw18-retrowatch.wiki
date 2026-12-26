# Log

Back to [[KW18 Overview|Home]]. Newest first.

## 2026-12-26: 34 is on the watch; RetroWatch 35, a battery level that reaches 100 %
- **34 was sent from the app and runs** (from bank 0, on trial). The flash read back matches the published file, apart from the watch's own address, which the app writes into it; 32 is intact in the other bank.
- **The owner: after a night on the charger it says 87 % at most.** The battery log shows why: on 22 December the level reached 100 % on the charger, then fell to 88 % while still on it. The charger stops at the peak voltage and the battery settles a little lower; the stock table calls only the peak 100 %.
- The stock table is also a straight line, and a Li-Po isn't: it spends hours in the middle at nearly the same voltage.
- **35 has its own table** (`battery.c`): 100 % where a full battery settles (2200 raw), closer steps in the middle, and the stock table's last three steps. The 20 % floor for updates and the 0 % one for saving are now voltages, the same as before.
- Off the charger the level no longer creeps up by a few percent when a load stops, nor down on the charger. The filter lost up to 9 mV (2 to 3 %) to rounding while charging: fixed.
- The curve is a typical Li-Po's, not one measured on this battery. Levels logged before 35 are on the old scale. Not sent to the watch yet.

## 2026-12-22 (late): RetroWatch 34, message text on the watch
- **Settings → Messages** in the app: a message shows only its app (as before, and the default), its text cut short with "...", or its text scrolling. Sent as `7E 02 style`; RetroWatch 33 and older ignore it.
  - Scrolling: three lines for 3 s, then a line every 1.5 s, lit until the end. A call keeps its last line for "HOLD: REJECT CALL".
- **The button always starts at the face**: once dark, any other screen gives way to it, except a message in its first 15 s, a call, a running stopwatch and a phone being rung.
- 34 replaces 33 in the catalogue (33 never ran on the watch). From the 22 December flash (32 running, kept), 7,684 start-ups with power cuts passed. Not sent to the watch yet.

## 2026-12-22 (night): the published stock image is complete, and has nothing personal in it
- **One full image**, `firmware/stock/kw18-stock-2806.bin` (SHA-256 `1f1ea55a…fa4f19`): the 16 December flash with the notifications, our dumper, the watch's address, the settings and the history blanked. Unlike the earlier cleaned copy it has the 12×12 font (`0x6E000`), so it can restore a watch. The raw dump is out of the repo's files; it's still in the old commits.
- **Stock copes with the blanks** (read in its code, not run): with `0x76000` blank it makes up an address (`A5:48:E3` and three random bytes) and saves it (`0x2160`); with `0x78000` blank it erases the settings and history and saves its defaults (`0x471E`).
- `swsflash.py` now leaves the watch's own address and calibration alone. Its test runs on all cores: 2,994 stop points in under 2 minutes. `test-kw18`, `-next` and `-update` pass on the new image.
- **Decided by the owner**: updates stay unsigned; the app keeps its heart-rate measurement.

## 2026-12-22 (evening): Google Fonts for the watch faces (app build 116)
- Watch face → Font → **Google Fonts…**: 1,804 families, the most used first, each shown in itself, with a search and categories. A tap downloads the font (about 16 KB: Google cuts it down to the digits and capitals a face needs) and it stays on the phone.
- The list comes with the app (`tools/google_fonts.py` makes it). The app contacts Google only for the fonts shown or chosen.
- Hairline fonts are cut to 1 bit at a lower threshold, or their strokes would vanish at small sizes.
- Tried in the emulator on all four templates and offline; not yet sent to the watch.

## 2026-12-22 (later): review of everything; RetroWatch 33 and app build 115
- **A complete review** of the firmware and the app, then the fixes. None of it has run on the watch yet.
- **The owner, using 32**: the button keeps coming up on the messages, and lifting the wrist doesn't light the screen.
  - **Messages**: the message screen stayed the current one for hours. Now a press shows it for 15 s after the message came (a call for the minute it can be rejected); then the dark watch goes back to the face.
  - **Raise to wake** asked for the screen to face sideways for half a second, then to lie within about 40° of flat. A hand on a desk never faces sideways, a swinging arm breaks the half second, and people tilt a watch further than that. Now: the watch has turned about 25° or more from where it pointed over the last second, and is held still with the screen up, tilted up to 56°. Tested on made-up movements only (hanging, swinging, typing, a table, knocks); the thresholds may need tuning on the wrist. It shows the time, whatever screen was left.
- **Updates and going back** (33): a rescue erases its bank first; Keep pressed again after a flash error uses the copy it already has; from bank 0 the previous firmware is only looked for in the second bank; a half-written boot marker is recognised. A new face is tried once before it counts, and the watchdog is fed while it draws.
- **Watch** (33): switching off turns the backlight off; find-my-watch stopped on the watch lets it sleep again; an abandoned update goes away; the camera screen closes with the phone; a hold belongs to the screen it began on; no sleep recorded on the charger; the clock put back no longer loses steps; the settings hold all 24 kinds.
- **App (build 115)**:
  - one owner for the Bluetooth link, whole messages sent in one go, a wake lock during transfers, the app's own update waits for them;
  - only our images or the known stock one can be sent;
  - a day counts as read only after it ended, so the last quarter of an hour isn't lost; Health Connect gets whatever changed, also late days, and survives the clock change;
  - an alarm that rings once is switched off in the app after it rang; the watch's clock follows a time-zone or summer-time change;
  - repeated chat messages come through, repeated notices still don't;
  - unsaved settings survive leaving the page; the face has its own button and the page says which face the watch draws; settings RetroWatch ignores are hidden; the camera is let go of on leaving.
  - the release is now the release build, not the debug one.
- **Tests**: `test_watch` runs the whole watch on the PC; a stricter flash model; the build fails under 1,200 bytes of stack. 33's update from a fresh read of the watch's flash (32 running, kept) passed 7,684 start-ups with power cuts.
- **The app was tried in the Android emulator** (Android 16): upgrade from build 113 with a month of made-up data, every page, rotation, the largest text, refused permissions, Bluetooth off and on, export, Health Connect. Found and fixed: the battery chart and "Last charged" took a level wavering by a percent for charging. Then on the phone with the watch: connected at once, settings, weather and history went through.
- **The owner's phone blocks apps from starting themselves**: after an app update the watch stays disconnected until RetroWatch is opened, unless Autostart is allowed for it in the phone's settings.
- The charging bolt is right in 32, says the owner.
- `release.py` now checks the firmware too; `sync_wiki.py` refuses notes with private details.

## 2026-12-22: fewer buzzes from the phone (app)
- **The owner**: the watch buzzes now and then with an "updating sensors" message. That's another app's notification being forwarded (the phone was off adb, so which app isn't known).
- The forwarder now also skips notifications the phone itself shows silently (a channel below default importance), progress bars and the service, status and media categories, and the same text from the same app again within 15 minutes, even if it was removed and posted again. Calls are unaffected.

## 2026-12-20 (later still): storage measured; 32 keeps less in RAM
- **Where the room is** (32's link map):
  - **Flash**: 2 × 112 KB banks, 2 × 112 KB face slots, 16 KB SDK, 32 KB of data (settings 8, messages 8, history 16).
  - **`0x1C000`–`0x1FFFF` (16 KB) is unused**: stock's old notification sectors. It's where the navigation arrows will go, so history keeps its 16 KB.
  - **Image**: 102 of 112 KB. Telink's library is 32.4 KB, the update and go-back code 15.4 KB (12 KB of it the reserved area that makes updates recoverable), the screens 10.5 KB, the face renderer 7.8 KB.
  - **RAM**: ramcode 7 KB, icache 2.25 KB, variables 5.9 KB (Bluetooth buffers about 1.2 KB, the SDK 1 KB, the update code 0.8 KB, interrupt stack 0.4 KB, ours about 1.4 KB).
  - **The stack had 120 bytes to spare**: RAM, not flash, is the limit.
- **The owner: why keep anything that's already in flash in RAM?** No reason. 32 drops three such copies:
  - **Messages**: drawn by reading their text from flash a character at a time; no 152-byte copy of the one on screen.
  - **Alarms, labels, the move reminder, do not disturb, raise to wake, water and breathing times**: read from the packets the settings keep, when they're checked. The water and breathing keys are now only `27 00`/`31 01` (not the record requests), and windows or alarm times out of range aren't kept. A once-only alarm that has rung is saved switched off (in RAM before, so it rang again after a restart) and keeps its label on its screen.
  - **The face's per-element keys** are 16 bits: a hand's angle and the small keys exact, large numbers folded.
- **Result**: variables 376 bytes smaller; the stack has 1,320 bytes, worst use 848 (the face drawing its temperature), so 472 spare. Image size unchanged (103,988 packed). Every host test passes, including new ones for the schedule after a restart.

## 2026-12-20 (late night): 31 on the watch and kept; RetroWatch 32 built
- **31 sent** over 27 (fresh read, `test-kw18-update` 7,619 start-ups): 6,502 packets in 142 s, started on trial, version `1F`. The owner: face fine, screens fine; kept it (`6B 00`, then `60 04`).
- **The charger was read backwards**: the bolt showed when the watch came *off* the charger, and the battery packet said "not charging" on it. The pin report (`64`) read PB2 high on the charger: the Hardware note's "active low" came from touching the contact, not from a charger. 32 reads it high = charging, which also puts right the battery warnings, the switch-off at 0 % and the charging flag sent to the app.
- **Heart rate**: the owner wants it measured only on a long press. 32: the screen shows the last reading, or "HOLD 3 S TO MEASURE"; a hold measures.
- **App (build 110)**: one Watch face panel: a Face drop-down (Original, Digital, Analog, Polar, Bars) that shows the chosen face's options and preview, and one Put on the watch button. Original switches the watch back to its built-in face (`7D`) and then sends its colours (the watch ignores colours while a sent face is drawn).
- A fresh read for 32's simulation stopped part-way when the phone left adb.
- **Choosing the screens** (the owner: no scrolling through screens nobody uses): 32 takes `7E 01 mask(2)`, a bit per screen in button order (face always on; a message still shows itself), kept with the settings. App build 111: Settings → Watch screens, a switch per screen, sent with the other settings; Info is off by default.

## 2026-12-20 (night): see-through effects; RetroWatch 31 published for testing
- **Transparency without the watch blending**: an effect's colour is mixed into the face's background on the phone, so on a plain background it looks see-through. Drop shadow at 60 %; the glow is now soft, three rings by distance at 70, 45 and 20 %; the outline stays solid. Effects are 16-colour pictures whose indices are the mixed colours (palette slots 4 onwards), one element per text as before. Where an effect crosses another element it covers it; real blending on the watch would be RetroWatch 32.
- **31 replaces 30 in the catalog**, at the owner's word, to try everything on the watch at once.

## 2026-12-20 (evening): face templates in the app (build 108)
- **The owner**: both a designer and templates eventually; templates first. Text effects such as a drop shadow or glow, as presets rather than drawn, one at a time.
- **Effects are worked out on the phone**: drop shadow (the text 2 px down and right), glow (the text thickened 2 px, round), outline (thickened 1 px), each a second mask in its own colour drawn under the text. The watch only draws two layers: nothing new in the firmware.
- **Templates** (`FaceTemplates`, protocol module): digital (the largest HH:MM that fits, seconds beside), analog (dial marks, hands, cap), polar (three rings, the time small inside), bars (hours, minutes, seconds). Options: font (8 Android families: sans, condensed, black, serif, mono, typewriter, casual, cursive), effect, colours (main, accent, background, effect; a dim track colour mixed from them), seconds, and weekday / date / steps / heart rate / battery. Weekday and month names in the phone's language, cut to three letters (pt-PT's "short" names are whole words). Anything that doesn't fit is left out and named under the preview.
- **Sending** (`WatchManager.sendFace`): `79` until the slot is erased, then `7A` packets 15 ms apart as for updates, going back to where the watch is if it refuses some, then `7B`. Settings → Watch face → Your own face: preview drawn by the app's copy of the watch's renderer, Send, Back to the built-in face. Needs RetroWatch 31.
- **Tests**: every template × effect × seconds × the 32 combinations of information builds a face the watch's checks accept; previews drawn with the JVM's fonts looked right. Not yet seen on the phone or the watch.

## 2026-12-20 (later): faces of any design; RetroWatch 31 (built, held back)
- **The owner's goal**: faces as customisable as possible: custom fonts and pictures, any clock (analog, polar, bars), any data (heart rate, steps, weekday...). One face on the watch at a time.
- **Format version 2** (→ firmware/faces/README.md): pictures as masks, RGB332, 16-colour indexed or RGB565; elements image, number, glyph-by-value (weekday and month names, levels, icons), indicator, temperature, hand, arc, bar, rectangle; 25 sources; flags for blinking, leading zeros, hiding at 0, bar direction, tapered hands. Fonts are glyph strips made off the watch (the app or a script renders any font).
- **Drawing without a frame buffer** (a frame is 25.6 KB, the RAM 16 KB): a changed area is built a row at a time, each element painting its part of the row over the ones before, in strips 48 pixels wide. The first version took the stack to 1,096 bytes of 964; keeping the screens' and painters' functions out of line and a strip mask instead of a list brought it to 824.
- **Stored faces**: two 112 KB slots at `0x3C000`–`0x73FFF` (stock's pictures), upload by `79`–`7B`, the slot header written last, so a cut transfer leaves the face before; `7D` back to built-in. Host tests: power-cut points, refusals, slots taking turns, nothing written outside them; 20,000 randomly damaged faces never draw off the screen (under the sanitizers).
- **Sample faces** (`make_samples.py`, DejaVu fonts): analog, polar, bars, bold digits, drawn by the firmware's own renderer; the app's Kotlin renderer matches them and the stock frames pixel for pixel.
- **31 held back**: the catalog stays at 30 until 30 has been tried on the watch, so a problem in either can be told apart. The app (build 107) previews the built-in face in format 2; it can't send faces yet.

## 2026-12-20: what stock had and RetroWatch hadn't; RetroWatch 30 (built, not sent)
- **The owner's list** (everything stock did that was missing, minus sport mode, Spanish labels, stock's info page, the QR code and HELLO at power-on). And: "Let it upset stock, it really only serves now as a backup/history": going back to stock means rewriting the whole flash, so RetroWatch may use stock's data areas.
- **Flash for saved data**: `0x78000`–`0x7FFFF`, stock's settings and logs; never the banks, nor the SDK's `0x74000` (pairing, and `0x75000` as its second sector), `0x76000` (MAC), `0x77000` (calibration). Checked on the way: nothing in stock refers to `0x68000`–`0x6DFFF` (zeros), and the stock log runs to `0x7BFFF` → [[Stock Firmware]].
- **30**: records in rings of 4 KB sectors (`records.c`, header written last, host-tested with a power cut at every flash operation); settings kept as the newest packet of each kind and replayed at start-up; messages kept (15 readable) and written to flash as they arrive, which also freed 152 bytes of RAM; history in 15-minute slots (steps, a sleep state a minute, heart rate), answered with stock's `03`/`0F`/`24`; distance and kcal from height and weight; sleep from steps and a movement count inside the app's window; screens for activity, sleep, messages (a reader), stopwatch and power; the step goal and battery low said once; switched off after a minute at 0 %; camera (`07`), restart and clear data (`0E`), the name (`2C`).
- **Switching off without deep sleep**: a deep-sleep wake restarts the chip, a path a trial image never runs (a restart on trial goes back), so off is Bluetooth off, the panel asleep and the chip suspended 2 s at a time (inside the 3 s watchdog). The clock keeps going; a 3 s hold or the charger switches it on.
- **RAM**: text fields kept as a hash and a length instead of a copy (224 → 40 bytes); the stack has 1,044 bytes, the deepest chain 804. Image 99,892 bytes. Every host test passes; `test-kw18` 13,731 and `test-kw18-next` 13,707 start-ups.
- **App** (build 105): camera remote screen (CameraX; the watch's press takes the photo, to Pictures/RetroWatch), restart and clear data on the Watch tab, the watch's name in Settings → Display.
- **Not yet seen on the watch**: all of it. Sleep thresholds and the movement count are first guesses.
- **Weather icons**: Flaticon's UIcons, solid rounded (sun, smog, cloud drizzle, snowflake, cloud, cloud sun), downloaded with the owner's OK and made into 20×20 masks (`import_weather_icons.py` → `weather_icons.txt`; the PNGs stay out of the repo), drawn in the digits' colour. Credited in the README and the app's About (build 106). The face file went from about 4.4 KB to 2.4 KB; image 30 is now 95,796 bytes (`test-kw18` 13,702, `test-kw18-next` 13,682).
- **Blood pressure and SpO₂ stay out**: SpO₂ needs red and infrared light, blood pressure a cuff or a calibration against one; the one green-light sensor can give neither, so stock's values were the vendor's formulas on the heart rate.

## 2026-12-18 (night): the lookout fix; weather icons chosen
- **App build 104**: when the lookout sees the watch, the waiting autoConnect request is now disconnected and closed, the direct attempt waits 600 ms for Android to finish tearing it down (connecting at once gave status 133), and the backoff starts again from 1 s, since failures while the watch was away say nothing once it's in range. Not yet seen on the phone.
- **Weather icons**: juicy_fish has no fog icon, so the pick is Flaticon's own UIcons, solid rounded (sun `5070533`, smog `6853978`, cloud drizzle `6853830`, snowflake `5070535`, cloud `3916986`, cloud sun `6853902`). At 20×20, with a pixel lit when at least half covered, all six still read, and they're all one style. To be drawn as masks in the face's colour (`import_weather_icons.py` → `weather_icons.txt` → `make_digital.py`); waiting for the owner's OK to download them.

## 2026-12-18 (evening, late): heart rate; RetroWatch 29
- **Reference**: 60 s on a resting wrist while the owner counted **about 81**. Counting filtered peaks gave 82, but on synthetic pulses peak counting reads 85-90 whatever the real rate (noise bumps 0.4 s apart count as beats), so that agreement was luck. A spread-of-spacing check couldn't tell the pulse (30-56 % on 30 s windows) from noise (50 %) either.
- **Autocorrelation instead** (`heart_rate.c`): a 0.3 s high-pass and a 3-sample sum, then the sum of x[n]·x[n−lag] for lags 4-18 samples, the shortest lag within 20 % of the best (a pulse also matches two beats on), a parabola for the fraction. How well it matches separates the cases: synthetic pulses 80-90 %, the wrist 50-72 %, noise 8-19 %; under 30 % there is no reading. Synthetic 45-140 bpm read within 1; at 170 it halves, so the range stops at 150. The recording reads 70-76 bpm against the count of 81: one count, a cheap sensor; to be compared again on the watch, where the sample rate comes from the watch's clock, not phone timestamps.
- **29**: the measuring set-up as the stock one with period `01D8`, FIFO on, LED `7F`; a heart-rate screen after the face (30 s, lit while measuring); `38` for the app's "Measure now" (`38 01 s bpm 0 0 0`). RAM: the face's element table to 32 (the built-in face has 16), stack 1,032 bytes. App: RetroWatch's first non-zero reading is the result.

## 2026-12-18 (evening, later): 28 on the watch; a pulse from the sensor
- **28 sent over 27** (fresh read, `test-kw18-update` 7,395 start-ups). The transfer stalled mid-way (the update screen showed "waiting for phone"), the app carried on where it stopped, and 28 started on trial from bank 0. The drink-water reminder went off on the watch, as set in the app.
- **The sensor answers** (`77 01 01`). Raw samples are signed 16-bit (`hi lo` of register `20`), the third byte a tag. With the stock mode-1 period `04 D0` it makes about 5.3 samples a second; with `05 06 = 01 D8` (the stock calibration's measuring period) about 13. `3A = 01` turns the FIFO on (count at `3D` climbs); without it only one sample at a time is kept.
- **Levels**: stronger LED drive (`07`) reads more negative: `46` about −1,600, `60` −7,500, `7F` −13,400; the noise is about 1 % of the level. The offsets `0B`–`0E` barely move it, and set to 0 the readings saturate (`7FFF`). 
- **A pulse**: 30 s at rest with `07 = 7F`, period `01D8`, FIFO on: after the first 3 s (a settling transient) and a 1.5 s moving-average high-pass, the peaks come every 0.64–0.80 s, median **83 bpm**. Weak, as expected of the part, but there.
- The owner's expectations: a cheap sensor; aim for a believable resting rate, and show nothing rather than a guess when the signal is poor.
- **App**: twice the lookout's direct attempt failed at once (status 133) after it closed the waiting autoConnect, and the app then waited the full 30 s backoff. To fix.

## 2026-12-18 (evening): the heart-rate sensor, the stock driver traced; RetroWatch 28
- **Not identified**: no PPG part online answers at `0x38` with `0x73` at register `0F` (HRS3300, EM7028, OB1203, MAX86150 checked). Copied from the stock driver instead.
- **The stock driver** (→ [[Hardware]]): once a second (`0xD5B4`, 980 ms) a state machine (`0x17EFC`) calibrates (mode 2 of `0x17738`: LED/gain registers `07`, `09`, `0A` hunted with `00 = 13` runs, status `30`, sample `20`) then measures (mode 1, `0x17BC6`): `00=00 01=[cal] 03=03 07=[A370] 08/09/0A=[A370]&3F 05=04 06=D0 16=0F 0B 0C 0D 0E 1A=02 32=00 3A=00 00=13`. The FIFO (`0x17520`): count at `3D` (≤ 100), samples from `20`, 3 bytes (high, low, a tag), 15 at a time. Start-up `0x1766C(4, 8, 8, 3)`: LED drive `0x43 + 3`, and `-100 ×` its arguments as big-endian offsets: `0D 0E = FE 70`, `0B 0C = FC E0`. A beat finder (`0x18044`) and the vendor's heart-rate/BP/SpO₂ maths (`0x5344`, `0x52AC`, `0x5180`) follow; readings under 52 are dropped. Initial data: flash `0x1B76C` → RAM `0x80A100`.
- **Stack**: a static depth analysis of the image (frames from pushes and `tsub sp`, calls from `tjl`) puts the deepest chain at sending a notification, about 630 bytes from `bluetooth_send` down (340 in `blc_l2cap_pushData_2_controller`); the stack's own receive path replies too, so ~800 is the floor. Room comes from RAM: the text-field cache to 8 fields (112 bytes); the stack is now 1,076 bytes.
- **28** (built, not sent): `heart.c` (probe, start, stop and FIFO read as the stock driver, with its start values where it would calibrate), `i2c_bus.c` shared with the accelerometer, and test commands `75`/`76` (sensor registers) and `77` (raw samples as `78` packets) for bringing it up on the wrist.

## 2026-12-18 (late afternoon): the touch key, tested from the firmware side
- **26 on trial** (`73`): PB3 and PB5 driven high, one then both, while the owner tapped: **PC2 stayed low** (about 100 readings). Not the power switch the stock firmware's awake/sleep pattern suggested. The stock firmware talks to only two I²C devices (`0x30` the accelerometer, `0x70` the heart-rate sensor): no touch controller to set up. Off the charger: still no touch. 26's stack gauge: 152 bytes, the same as 25, so the deepest point isn't the redraw (most likely the Bluetooth stack replying from inside its receive callback: `l2cap_att_handler`, our handler, then `blc_l2cap_pushData_2_controller`'s 304 bytes).
- **27 on trial** (`74`): PC2's pull set to none, 10 kΩ up, 1 MΩ up, 100 kΩ down (the stock's) while the owner tapped: **PC2 read low throughout, even with a 10 kΩ pull-up**, so something drives it low: the touch chip is powered and holding its output at "not touched". It never detects the touch; the firmware's side of the line is fine. Left: the pad's connection to the touch chip, or the chip's own calibration. Hardware.
- **27 kept** at the owner's word (from `0x20000`; in 25 only the `KNLT` marker zeroed); a restart came back kept, version 27. 25 stays in bank 0 as the way back.

## 2026-12-18 (afternoon, late): 25 kept; the stack measured; the touch key silent
- **25 on the watch** (sent by the owner from the app): `72` gave **152 bytes of stack never touched out of 976**, so the main loop had already used about 824. 24's 760 really was too little. A full read of 25's bank didn't change it (the peak isn't the read stream). Lying flat on the charger the accelerometer reads **z = +1030 mg**: face up is +z.
- **25 kept** at the owner's word: keep read back (25's first sector as the image with its flag; in 22 only the `KNLT` marker zeroed), and a restart came back kept, version 25, from bank 0.
- **26** (built, not sent): `draw_info` builds and draws a line at a time; it had been folded into `draw_current` with an 8-line buffer, a 268-byte frame on every redraw. Now 72 bytes.
- **Touch, the firmware side** (owner: a reseat wouldn't kill one plain line and spare the display): the stock firmware sets PC2's 100 kΩ pull-down only while arming the wake pins before it sleeps (`0x548C`, from `0x1FB0` and `0x2CFC`), so that's no difference while awake. But **while awake it drives PB3 and PB5 high, as outputs, and low before sleeping** (`0x2CFC`, `0x2EE4`), the shape of a peripheral's power switch; RetroWatch has always left both floating. RetroWatch never calls `gpio_init`. **26 gets `73`**, a test that drives PB3 or PB5 low or high, or lets it float again, to see whether PC2 comes alive with one of them high.
- **The touch key never reaches its pin**: PC2 read low once a second for a minute while the owner pressed it (pin report `64`). Not the firmware's pin set-up (PC2 stays plain GPIO; the SDK sets each pin's function and pull in its own field). Touch worked on RetroWatch before the display cable was reseated (2026-12-17) and wasn't tried again until now, so the ribbon is the first suspect: the touch pad is most likely wired through it. Until it's fixed, the music and find-phone screens (touch-driven) can't be used. The stock firmware also pulls PC2 down (100 kΩ) and drives PB5 high while awake; PB5 already reads high.

## 2026-12-18 (afternoon, later): 24 restarted on its own; RetroWatch 25
- **24 sent over the kept 22** (fresh read and `test-kw18-update` first; the app's sync of all the new settings went through without a failure reply). It ran from bank 0 on trial **for 30 s, then restarted by itself** (12:36:17, during a read of its bank) and the trial did its job: 22 came back, kept, from `0x20000`. Seen as: the info screen saying 22, and `72` answered "unknown" (22 has no `72`), while the device info from before the restart had said 24.
- **Most likely cause: the main stack ran into the variables.** The stack grows down from `0x80C000` to `_end_bss_`; 22 left it 1,028 bytes, 24's new variables cut that to 760, and the last variables in RAM are the Bluetooth stack's (`blcOta`, `blt_ota_start_tick`). Interrupts have their own 384-byte stack, so this is the main loop's alone. Not proven.
- **25** = 24 with notifications cut at 147 bytes as the stock firmware does (two 256-byte buffers down to 148, stack back to 976 bytes), and `stack_check.c`: the free stack is filled with a pattern at start-up and `72` now also reports how much was never touched, so the margin can be watched on the watch, flash reads included. Simulated on a fresh read (7,395 start-ups).

## 2026-12-18 (afternoon): RetroWatch 24, the first batch build
- From now on features collect into batches; a build goes to the watch when a batch is ready (owner's call). **24** = 23's bolt plus:
- **Alarms** (`0D`, labels `1C`): five, on their days or once; screen 34's vibration (`10, 8, 42` ticks, as find-watch, read from the stock screen jump table at `0x197E0`), the time and label on screen, until a press. A one-time alarm switches itself off (the app turns it on again when it re-sends its settings).
- **Move reminder** (`08`): in its window and days, fewer than 50 steps in 60 minutes → screen 39's vibration (`3, 8, 32`) and "TIME TO MOVE!" for 6 s, only with the screen off as the stock firmware does. The threshold and interval are ours: the stock rule isn't traced.
- **Do not disturb** (`21`): notifications neither buzz nor light the screen in the window; alarms still ring.
- **Raise to wake** (`1B`): our own gesture on the 50 Hz samples (sideways 0.5 s, then facing up or down within 1.5 s, held 0.2 s); not yet tried on a wrist. `72` reports the latest sample to tune it. The stock firmware instead switches the accelerometer to a 10 Hz interrupt mode on INT1 (PC1), which would stop our step counting.
- **Added to the same batch**: drink-water (`27`) and breathing (`31`) reminders at the app's times; the disconnect alert (`05`, "PHONE LOST" once the phone has been gone 10 s); new **music** and **find phone** screens in the button cycle (touch: play/pause, alternating since the watch can't know the phone's state; 3 s hold: next track; touch: ring/stop the phone); a 3 s hold rejects an incoming call (`1F`); the **screen-on time** (`2A 01 seconds`, 5–30 s), with a slider in the app's Time and display page (app side new too).
- Tests: new host tests `test_schedule` and `test_raise` (a real bug caught: the move reminder took its baseline from before its window); `make test`, `test-kw18`, `test-kw18-next`, and `test-kw18-update` from the kept 22 on the latest read (7,395 start-ups). 24 grew past 0x11000, so its backup area sits at `+0x11000`.

## 2026-12-18 (midday): reconnect on sight (app build 93); RetroWatch 23, a charging bolt
- **App build 93**: while autoConnect waits, a low-power scan on the watch's address connects directly the moment it's seen → [[Android App]]. First test at the edge of range: back in 10 s; the scan fired, its direct attempt failed (133), the next autoConnect took it. A long absence (the slow case) is still to be seen.
- **23**: put on the charger, the watch shows a lightning bolt over the whole screen for 3 s, then what was showing, lit for the rest of the usual 10 s. Taking it off only lights the screen, as before. A press, a notification or find-watch ends the bolt. Drawn with a new `lcd_fill_polygon`. The owner kept this bolt, but **art comes from free icon sets (Flaticon), not drawn by us**, from now on. Tests: `make test`, `test-kw18`, `test-kw18-next`.

## 2026-12-18 (late morning): the reset pulse fixes the screen; RetroWatch 22 kept
- **21 sent over 17** (20's trial ended with a restart, `63`; fresh full read; `test-kw18-update` on it, 7,171 start-ups). On trial from `0x20000`, the panel still blank and answering as before.
- **`72` (memory read-back) gave all `FF`**: the panel doesn't answer `2E` this way. Says nothing.
- **`71 02`: 10 ms low on PA0, then the set-up: the picture came back**, all of it. The panel had been stuck where the software reset and restarts don't reach; a reset pulse or a power cut (the reseated cable on 2026-12-17) clears it. PA0 is the panel's reset line, confirmed.
- **22**: every display set-up starts with the pulse (also `71 01`); `72` and `71 02` removed. `make test`, `test-kw18`, `test-kw18-next` pass.
- **22 on the watch, kept.** 21's trial ended with `63`; fresh full read; `test-kw18-update` on it (7,171 start-ups, keep included); the app sent 22 (105 s), on trial from `0x20000`, the bank read back (code as built, CRC checks out). **The face showed at its start-up.** Keep (`6B 00`): read back, 22's first sector equals the image with its flag `4B`, and in bank 0 only 17's marker (bytes 8–11, `KNLT`) went to zeros. Restart (`63`): **kept, from `0x20000`, version 22, and the face showed again.**
- That is also the **first keep in the second bank on the watch**, the last step of the update path that only the simulation had covered. 17 stays in bank 0 as the previous image: a 10 s hold or `6C` goes back to it.

## 2026-12-18 (morning): 19 sent, blank again; RetroWatch 20 reads the panel
- **19 sent by the app over 17**, after a fresh full read and `test-kw18-update` on it (7,171 start-ups). Preparation cleared 28 sectors, 4,960 packets in 109 s, then 19 started on trial from `0x20000` with 17 kept in bank 0. Read back: 19 exactly as built, apart from the identity block the app fills in (MAC, calibration), the CRC over it (checks out), the trial-zeroed flag and 19's own backup area. Bank 0 byte for byte as before.
- **No face on 19**, the watch not moved since the screen came back. A 10 s hold showed no RESTARTING either; the backlight flickered with the restart, and **17 then came back blank as well**. Not 19, and not the bank: the panel itself fails across restarts. 19 was not kept; 17 runs, kept, from bank 0.
- **The stock firmware reads the panel before setting it up**: `0xD788` makes the display pins plain GPIO, `0xD9F8` clocks out command `04` and clocks the 4-byte ID back in on the data line (PC3, 10K pull-up), `0x5CA8` picks the table from the ID (`33 30 25 80` → type 9, `33 30 23 80` → 8, `7C 89 F0` → 1, `E3 85 8D` → 5, `85 85 52` → 7, `00 91 07` → 4, `00 93 07` → 6), `0x11724` gives the pins back to SPI. It never pulses the reset line low. It runs once, from the power-on screen.
- **20** = 19 plus that read: the ID at start-up, and command `71` (`71 00` report, `71 01` set the display up again and redraw) with the ID then and now, the display status (`09`) and power mode (`0A`). No answer means the connection; an answer with the display on means the set-up or the panel. Still always type 9. Tests: `make test`, `test-kw18`, `test-kw18-next`, and `test-kw18-update` on a fresh read (7,171 start-ups).
- **20 on the watch** (sent by the app, on trial from `0x20000`, bank read back and CRC checked): **the panel answers**. ID `33 30 25 80` at start-up and after (type 9, so our read matches the stock one bit for bit); status `D0 53 04 00 00` = step-up on, landscape (MADCTL as our table sets it), 16-bit colour, sleep out, normal mode, display on; power mode `38 00` (reads step-up and display off: disagrees with the status, unexplained). `71 01` changed nothing, and nothing showed. So the link works both ways and the controller took our set-up; the picture is lost between the controller and the glass.
- **PB3** in the stock firmware goes with PB5 (both low at start-up, `0x1FB0`; both high or low around heart-rate measuring, `0x2CFC`, `0x3CB4`): the heart-rate sensor, not the display.
- **21**: `71 02` holds the reset line (PA0) low for 10 ms before the set-up, which no software restart does (a reseated cable cuts the panel's power, and that brought the picture back once); `72` writes 4 magenta pixels and reads the panel's memory back (`2E`). Tests: `make test`, `test-kw18`, `test-kw18-next`; the update simulation waits for a fresh read (the phone dropped off adb).

## 2026-12-18: the stock firmware mapped → [[Stock Firmware]]
- The command dispatcher's jump table (`0x1AFB8`) gives the commands the KW18 really handles; `19` (auto measure) is among the ignored ones, which contradicts what was seen on the watch: open.
- All 46 screens named by drawing each one's own calls (HELLO and BYE are screens 1 and 45; 37 is the step goal, 39 the sedentary reminder, 41 a QR code).
- A HID service with a Consumer Control report, a 12×12 Unicode font for notifications (Latin, Greek, Cyrillic, Thai, Vietnamese; no CJK), the settings block at `0x78000`, the 15-minute activity log at `0x79000`, notifications at `0x1D000`.

## 2026-12-17 (night): blank screen was the ribbon cable; RetroWatch 18, then 19
- **Blank panel, working backlight** on 17, then on 15 (a 10 s hold went back to it), then on 18; Bluetooth, commands and the motor all worked. Reseating the display's ribbon cable brought the picture back. Lesson: a blank panel with a working backlight is a connection fault first.
- **18** drove PB3 high as a guess (the stock firmware sets PB3 from a stored setting before each display set-up, `0xEEF4`), added the pin report (`64`) and a 20% battery floor: keep, go back and update preparation refuse below 20% (error 20), the 10 s hold only restarts, and the app (build 87) won't send below 20% or with the level unknown. 18 went over 17 the normal way: preparation in 17, the transfer into the second bank and 18's first start there all worked on the watch. It was never kept; the resets ended its trial and 17 runs, kept.
- **19** = 18 without the PB3 change: the display code is 17's again. In the catalog; to be sent over 17 and kept, which proves the last step (a keep in the second bank).

## 2026-12-17 (evening): 15 stuck after an update try; rescued over Bluetooth into RetroWatch 17, kept ✅
- **What happened.** After an update to 16 was started from 15, the watch came back in rescue mode, error 10, even after restarts. A full read of the flash over Bluetooth (read-only commands) showed 15's code intact, bank 0 erased by the update preparation, and two damaged spots in 15's backup area: 25 bytes of zeros over the record of the stock copy, and the kept mark zeroed.
- **Cause.** Keep and the update preparation wrote three constants straight from flash. The SDK's flash driver reads a write's data while the flash is taking the write command, so data in flash comes back as garbage (the SDK's `flash.c` warns about it). The retries "succeeded" because the values were zeros. The simulations couldn't catch it: their flash doesn't care where data comes from. 16 had the same writes and was never sent.
- **Fix: RetroWatch 17.** Every write is copied into a RAM buffer first, and the host tests fail any write that isn't.
- **Rescue.** With bank 0 already blank, a rescue update can land there. The app now sends a rescue only after the watch's own CRCs show every sector of that bank erased (build 86). Simulated first from the exact flash read off the watch: it reproduced error 10, then the rescue, 17's first start and its keep passed every power cut (138,814 start-ups).
- **On the watch.** 17 sent as the rescue (4,960 packets, 116 s); all its code sectors matched the image; on trial with 15 valid behind it; kept; the flash read back with a clean 20-byte record and `KEEP`; restarted and came back kept.
- **Lesson.** After a keep or an update, read the flash bytes back over Bluetooth, not only the status reply.

## 2026-12-17 (later): RetroWatch 16 gets an update screen, and a start-up bug caught before sending
- **Update screen.** From the first `6D` (or the first update packet), the watch shows only the update screen: `PREPARING n%`, then `RECEIVING n%` with a bar, `WAITING FOR THE PHONE` after 3 s without a packet, and `DONE, RESTARTING` or `FAILED: …` with the reason. The SDK restarts right after its result callback, so the result is drawn there and held 2 s. The face, presses, notifications and find-watch wait; the 10 s hold still restarts into the running RetroWatch.
- **Bug found by the new test, before the watch saw it.** 16 grew past 64 KB, so its backup area sits 0x10000 into the image. Run from bank 0 after the update from 15, it took the saved copy of 15's first sector there for a second "previous image" and would have stopped in rescue mode (error 6), the same trap as RetroWatch 13. `make test-kw18-next` now sends the catalog's RetroWatch from 15 as it was installed, on the KW18's real flash; it failed, the search was fixed to skip banks inside an image, and it passes (13,422 start-ups with every power cut). `make test` also runs the update path with 16's layout.
- 16 is still only in the catalog: nothing sent.

## 2026-12-17 (late night): RetroWatch 16 ready, app builds 81–84
- **RetroWatch 16** (in the catalog, not sent yet): sleeps between Bluetooth events as the stock firmware does (→ [[Hardware]]). Woken by the button, the touch key, the charger and the next accelerometer read (every 400 ms). It never sleeps on trial, for 2 minutes after every start, from the moment an update is asked for until the restart, in a rescue, or while the screen is lit, the motor runs or an input is changing. `test_power.c` checks every rule; the real-flash test passes with this image.
- Also in 16: the weather icon's edges take the background colour; the 3 s display-table hold is gone. The info screen shows `SLEEP ON`/`SLEEP OFF`.
- **To check once 16 is kept and restarted:** after 2 minutes the info screen says `SLEEP ON`; a short press while the screen is dark lights it (the button keeps its SWS function, so its wake-up is the one thing not proven); steps still count; notifications still arrive; the battery lasts longer. If the link misbehaves, a 10 s hold restarts it into 2 awake minutes to send an update in.
- App: a real colour picker (saturation/brightness square, hue bar, hex) for the digits and the background (81); Settings as a list of pages with smaller sections, and developer tools on their own page (82); picking one colour no longer resets the other, and the preview follows the firmware's icon edges (84).
- Stock firmware traced: the heart-rate chip at I²C `0x38` has ID `0x73` (still unnamed), PC1 is the accelerometer's INT1, PB3 goes with the display, PB5 is switched off for sleep, PB4 is a second ADC input → [[Hardware]].

## 2026-12-17 (night): RetroWatch 15 on the watch over SWS, and kept
- The StickS3 wrote RetroWatch 15 over SWS. The watch started it on trial and the app kept it: the KW18 is out of RetroWatch 13's stuck rescue mode.
- The first write try failed: the StickS3's USB serial port buffers 256 bytes, so a whole page as one line lost its tail. Writes now go in 64-byte pieces, and a stopped run can carry on from the backup it saved.
- **SWS is an emergency recovery only, never part of a plan.** Every firmware change has to be safe over Bluetooth on its own, with a proven way back.
- Checked on 15: **colours are right** (display type 9's table after the software reset), **battery shows in the app**, and holds act while the button is still down.
- The 3 s hold still cycles the display's set-up table, a debug aid from the colour hunt: the next table garbles the screen. It isn't saved; two more 3 s holds or a restart bring type 9 back. Due to go in a later build, not worth a send on its own.

## 2026-12-17 (night): the real SWS pad
- The pad we had wired as SWS (top edge, by the right-hand screw) is ground. That's why every SWS try saw a flat 0 V.
- The real one is on the back of the board, labelled `SWS`. The StickS3 reaches the chip through it → [[Hardware]]
- The KW18's original flash dump is now published in the repo (`firmware/stock/kw18-flash-20261216.bin`), by the owner's decision; `flash.ps1` downloads it.

## 2026-12-17 (evening): an SWS route to put RetroWatch 15 on
- RetroWatch 13 can't change its flash over Bluetooth (see below), so the way out is SWS. `tools/swsdump` can now write as well as read:
  - The StickS3 firmware (version 4, then 5) adds `erase` (4 KB sector) and `write` (one page). The flash commands it sends are read, read ID, read status, write enable, sector erase and page program: never a status-register write or a chip erase.
  - `swsflash.py` writes the flash the watch would have if the stock firmware had just installed RetroWatch 15: the original dump (SHA-256 checked), 15 in 0x20000 with its flag, and the stock marker zeroed.
  - It saves the flash first, asks once, writes only differing sectors (each read back), then reads all 512 KB back.
- Its write order keeps a complete image bootable after every erase and program:
  1. 15's body, with its flag blank;
  2. the flag set (the ROM still picks bank 0 = 13);
  3. bank 0's marker zeroed (now 15 starts);
  4. stock into bank 0, the first sector last;
  5. the rest.
- `test_swsflash.py` (simulated StickS3) cuts the run at each of its 786 writes, runs it again and checks that it finishes. Read glitches get outvoted. The test fails on a plain address-order write.
- `make test-kw18` (firmware/common) runs the real `restore.c` on that exact flash, built from the KW18's own dump. It passes every single and double power cut for:
  - 15 on trial;
  - keep;
  - an update into bank 0;
  - keeping that update, which runs the start-up search over the KW18's data;
  - going back;
  - stock sent back.

  With the old wrapping size check, the same test fails at "takes the next one into bank 0" with error 6. That's the RetroWatch 13 bug.
- One command on any Windows PC with Python: `irm https://raw.githubusercontent.com/pegacha/kw18-retrowatch/main/tools/swsdump/flash.ps1 | iex`.
  - It fetches the newest tools; a saved copy updates itself.
  - It finds the original dump by its hash and flashes the StickS3 only if needed.
  - If the connection fails, it probes the SWS line.
- RetroWatch 13 never sleeps and only reads PC7, so SWS should answer better than it did on stock (0 V on 2026-12-14). Not yet run on the watch.
- Compared with ngxson's Flipper Zero app "Telink SWS" (flipper-telink, made for the TLSR825x):
  - It uses 3-byte SWS addresses. That's the 825x form: David Given's telinkdebugger, tested on a TLSR8232 (ID 0x5316), uses 2 bytes like ours, and so does pvvx's TlsrPgm for the older 826x family.
  - From it, StickS3 firmware 5 takes four things:
    1. It waits for the line to rise after a read request before timing the reply.
    2. It allows 400 µs for a reply to start and 200 µs between edges (was 30 µs).
    3. It deselects the flash before every command.
    4. It has a `flashstatus` command. `swsflash.py` refuses to write if BP0-BP2 are set, and never writes the status register.
- `flash.ps1` installs nothing that's already there. pyserial is installed only if missing; esptool only when the StickS3 needs flashing. It always takes the newest RetroWatch from the catalog.

## 2026-12-17 (afternoon): RetroWatch stops answering about 40 packets into a send
- Sending RetroWatch 14 to RetroWatch 13 (build 65): every try, first and resumed, went quiet after about 40 packets ("no confirmation from Android" 5 s later). The link ran at RetroWatch's own 60 ms, latency 0; unpaced, Android packs about 5 packets into each connection event, and RetroWatch's receive buffer holds 8 (`MYFIFO_INIT(blt_rxfifo, 64, 8)`). Most likely it overflows whenever the main loop misses an event. The stock firmware runs its updates at 15–22.5 ms, about one packet per event.
- The resumes couldn't have worked either way: if the watch restarted, its update was gone.
- App build 66: 15 ms between update packets for our firmware (at most 4 per event; about 75 s for an image, inside RetroWatch's 200 s), the vendor pace stays for the stock firmware; and before carrying on, it checks the watch still takes the update (our status `60`; for the stock firmware, its update-screen link setting) and stops with "the watch restarted" otherwise.
- Still to do in the firmware: ask for a short interval during an update, as the stock firmware does.
- **Build 66 didn't change it**: paced at 15 ms, the send to RetroWatch 13 still went quiet at packet 39–40, every try, and after each stall the watch said it **still takes the update** (gate open, so no restart, or a restart that reopened it). A stall at the same count whatever the pace is the size of Android's own queue: the watch most likely took (almost) none of the data packets, while its main loop kept running (the watchdog didn't fire). Not understood yet. Build 67 stops resuming when a try gets no further than the one before.
- Next log (build 67): after the first stall the watch's gate was still open, which on a kept RetroWatch means **it hadn't restarted**: it stayed up and stopped taking packets, and on a fresh link it didn't take the ones it would only have ignored either. So the stall isn't in the update code but in taking packets at all, on RetroWatch's 60 ms link (the stock sends at 15–22.5 ms never did this). RetroWatch's main loop calls the stack every pass; the stack's receive loop skips work while flags in `bltParam` are set, not traced further.
- Build 68, an experiment: before sending to our firmware, the app asks Android for its fastest link (7.5–15 ms) and logs what it got.
- Result: at 15 ms the send still stopped at packet 39; this time the link dropped on its 5 s supervision timeout (the watch went silent on the radio), yet afterwards the gate was still open. Link speed isn't the cause. Every failure path in the SDK's receiver restarts the watch, which would close a kept RetroWatch's gate, so the two observations disagree; next, the watch's info-screen uptime after a stall.
- **The uptime had reset**: the watch restarts. And the receiver is **RetroWatch 13**, not 11 (corrected above). Updates that worked: stock → 11 and 11 → 13, both into **bank 0**. 13 runs from bank 0, so 14 goes to the **second bank (0x20000)**, which no update from our firmware has used before; the SDK's receiver writes each packet, reads it back and, on a mismatch, erases and restarts. Whether 13 comes back kept (gate closed) or in its rescue mode (gate open) after such a restart is what build 69 logs: the watch's whole status before a send and after each reconnect.
- **Build 69's log: RetroWatch 13 is "stuck"**, error *more than one candidate stock image*, banks unknown, updates open: it runs in its **rescue mode**, not kept. In rescue mode with unknown banks RetroWatch only sets the SDK's timeout, so the SDK writes to its default, the second bank (0x20000 when booted from bank 0; `cpu_wakeup_init` sets `ota_program_offset` = `ota_program_bootAddr` = 0x20000, `ota_firmware_size_k` = 128), **without erasing it**. The receiver writes a packet, reads it back, finds RetroWatch 11's old bytes and fails: it erases the sectors it wrote (none, at the first packet) and restarts; 13 comes back in rescue mode, gate open. That's every stall since 13 went in. Bank 0 (13 itself) is never touched.
- The second candidate is the danger: `looks_like_zeroed_image` accepts any bank whose bytes 8–11 are a bit-subset of `KNLT` (zeros pass) and whose size word fits. The other candidate is 0x20000 (RetroWatch 11, flag cleared). **If 0x20000 stopped counting** (a receiver clean-up erasing its first sector, say), 13's next start-up would find one candidate and restore it: make it bootable, clear its own flag. If that "image" is data, nothing might start. So build 70 **refuses to send to our firmware in rescue mode with unknown banks**, and logs the first 32 bytes of every 64 KB bank with the start-up check's verdict.
- A send at 11:40 went out anyway: the watch didn't answer the status request in 3 s, and the check only refused on an answer showing rescue mode. Stopped at packet 36, link dropped (status 8). Before it, from 11:16 to 11:39, the phone mostly couldn't connect (status 62 over and over, two short links dropped). **Build 71** sends nothing without the watch's status, and a resume refuses rescue mode too.
- **The bank headers (build 71) explain it all.** 0x20000 holds RetroWatch 11's image (marker now all zeros, size 0x125C4). 0x30000 and 0x50000 start with 25 zero bytes and then `FF`, so their size word is `FFFFFF00`; 0x40000, 0x60000 and 0x70000 don't look like images; 0x10000 is blank. RetroWatch's start-up check (`looks_like_zeroed_image`) accepts zeros as a cleared marker, on purpose (the stock update clears all four bytes), and then tested `bank + size > FLASH_SIZE` in 32 bits: 0x30000 + FFFFFF00 wraps to 0x2FF00 and passes. So **RetroWatch 13 has found three "previous images" (0x20000, 0x30000, 0x50000) since its very first start** and has always run in rescue mode. RetroWatch 11 never hit this: run from the second bank, the check only looks at bank 0.
- That also settles the danger: erasing 0x20000 alone leaves 0x30000 and 0x50000, still two, so 13 stays in rescue mode. Only if 0x30000 went too (an update failing more than 64 KB in) would 0x50000 be left alone, and 13 would restore it.
- **RetroWatch 15 and dumper 2** compare the size with the room left (`size > FLASH_SIZE - bank`). New restore test with zero-filled banks like the KW18's: it fails with error 6 on the old check and passes on the new, through every single and double power cut. The app's bank log now says which banks only RetroWatch 14 and older count.
- **No Bluetooth route changes the flash while 13 is stuck.** From the disassembly: for the first packet the receiver sets byte 8 to `FF`, writes 16 bytes, reads them back and compares. 0x20008 is `00` (the 11→13 update zeroed 11's marker), and only an erase brings back `FF`, so the first packet always fails with error 3. With no packet written, its clean-up erases nothing; it restarts the watch, and 13 comes back stuck. That's every failed send since 13 went in. The timeout clean-up also needs a packet written. Keep and go back need 13 on trial (or kept), and preparing an update needs it kept: all refused. The only other flash writer is the SDK's pairing storage, elsewhere. A planned "zero pass" (packets of zeros, then a deliberate gap so the clean-up erases the bank) fails at the same first packet, and so would any installer image.
- So RetroWatch 13 stays the watch's firmware unless the flash is written over SWS (pads found earlier; PC7, the button, is the SWS pin). The watch otherwise runs normally on 13. RetroWatch 15 is in the repo for any watch that can take it; its README now records the rescue-mode flaw.

## 2026-12-17 (afternoon): the display keeps settings across restarts
- Photos of RetroWatch 13: with type 9's table the face fits and is upright, but white on the background and blue digits; after a 3 s hold (type 4's table) it was upside down, white background, **red** digits. Neither table switches colour inversion on, yet both pictures are inverted: **restarting the chip doesn't reset the panel**, and RetroWatch 11's first table (with `21`, inversion on) left it on. Red is inverted cyan; blue is inverted cyan with red and blue swapped.
- RetroWatch 14 sends the display's software reset (`01`) before every set-up, so each table starts from the state after power-on, as the stock tables expect. Which type is right can then be told with the 3 s hold.
- The button's 3 s and 10 s holds now act while the button is still down, not on release (the user found waiting for the release odd).

## 2026-12-17 (midday): RetroWatch's own update path works; sends now survive drops
- **RetroWatch 13 went in through kept RetroWatch 11's own update path, all the way**: the first update from our firmware to our firmware. The face is now right side up and fits the glass. **The colours are still inverted**, so the panel may not be type 9 after all: type 4 turns the picture the same way and has the same offset.
- Earlier tries had stopped with "no confirmation from Android": the watch stopped taking packets for 5 s with the link still up.
- From RetroWatch's update receiver (`otaWrite` in the SDK library): packets at or below the last index are ignored, and a disconnect doesn't reset anything. So the app now **carries on a send after a stall or a drop** (build 65): it restarts the link itself, waits for the watch's own setting, and resumes 64 packets back, without the start packet. Tested against the receiver model, now matching the disassembly: a resumed send leaves exactly the same flash; a gap or a second start packet is refused.

## 2026-12-17 (late morning): RetroWatch runs on the watch
- With app build 61, *End a stuck update* got the watch off its update screen, and **the next send of RetroWatch 11 went through**. RetroWatch 11 started (on trial) and showed its face: **the first time our own firmware has run on the KW18.**
- The face was upside down, with inverted, red/blue-swapped colours, and shifted so its top 24 rows were off the glass. The panel is the stock firmware's **type 9**, and every type has its own row/column offset → [[Hardware]]. RetroWatch 12 starts with type 9 and applies the stock offsets.
- The user found linking the app with RetroWatch harder than with stock; maybe nothing. To watch.
- **RetroWatch 11 never reported its battery**, so the app's updater refused (it wanted 20 %). Two causes: no standard battery service, and its `0B` push went out before the phone subscribed. RetroWatch 13 fixes both.
- The user: battery should not be a gatekeeper. The app's firmware checks now show the battery as a warning only (build 63).

## 2026-12-17 (later): first RetroWatch send
- App build-60 released, commit pushed, wiki synced.
- **First send of RetroWatch 11 from stock: stopped at packet 1653 of 4701, Android status 8** (the link timed out: the watch went silent). Same flaky link as before; the dumper went in on the sixth try. The stock firmware is still in place; if the watch sits on its arrow screen, **Firmware → End a stuck update** restarts it.
- Found the stock firmware's update window: **100 s from the start packet** → [[BLE Protocol]]. At the dumper's pace RetroWatch 11 needs about 72 s, so it fits, but a slow link wouldn't.

## 2026-12-17: RetroWatch 11, a real watch face, and the rest of the hardware
- **Watch face**: RetroWatch's clock screen is now the stock face 2 (the cyan digital one), rebuilt from the stock graphics as a face file in our own format (`firmware/faces/`, `.rwf`). Made so later faces can be sent from the phone; the watch holds one. Every element is live, and the off-watch test draws it pixel for pixel like frames built from the stock firmware's rules → [[RetroWatch Firmware]].
- **Its colour is set from the app** (Settings → Watch face, RetroWatch only): new opcode `70` → [[BLE Protocol]].
- **Peripherals found in the stock firmware** → [[Hardware]]:
  - accelerometer **SC7A20** at I²C `0x18` on PB6/PB7 (the SDA/SCL pads), with its exact set-up; I²C and the display's SPI share the hardware;
  - a second I²C chip at `0x38`, most likely the heart-rate sensor, not identified;
  - **vibration motor on PA5**, and the stock firmware's buzz patterns;
  - **battery on PB1** through the ADC, with the stock percent table;
  - PA0 is most likely the display's reset; PB3/PB5, PB4 and PC1 are still unknown.
- The screen is **160 × 80**, not 160 × 128: the stock firmware never draws past row 80, and the listings give an 80 × 160 panel.
- RetroWatch 11 uses all of it: steps from its own step counter (tested on synthetic walks, arm swings and taps), battery %, weather and temperature from the phone, vibration for notifications, calls and "find my watch". Packed: 75,204 bytes. Never run on the watch.
- The display's reset line (PA0) is now driven high at start, as the stock firmware does. RetroWatch 10 left it floating, which alone could have kept the screen dark.

## 2026-12-16 (night): RetroWatch built, with its own update path
- **The app has a firmware switch**: the device-info version says stock (2806), dumper (1) or RetroWatch (below 100). Stock support stays as it was; RetroWatch-only parts show only while it runs.
- **RetroWatch's own update path** → [[RetroWatch Firmware]]. A new image runs on trial; *Keep* makes it boot for good, *Go back* (or the button held 10 s) brings the previous firmware back. A kept RetroWatch takes updates into the other bank. That replaces the previous firmware: there's no spare flash to stage an image.
- Found while writing the tests: two RetroWatch versions carry the same signature, so with one in each bank the restore couldn't have told which bank it ran from. It now asks the boot register first.
- New power-cut test for the whole history (install, keep, go back, updates both ways, stock back): every single and double cut passes. RetroWatch: 66,928 bytes, `make check` OK.
- The app's send checks now stop images over 112 KB (0x1C000) everywhere, since the second bank ends where the stock graphics start.
- App installed on the phone over adb. `kw18-retrowatch-10.bin` (SHA-256 `b360870d…e567f8`) is in the phone's Downloads. Nothing sent to the watch.
- **Images hosted in the repo** (`firmware/images/`, pushed): RetroWatch 10, dumper 1, and the stock update image, listed in `catalog.txt` with size and SHA-256. The firmware screen downloads them from GitHub (*From the project on GitHub* → Use); a download must match the catalog and check out like a picked file.
- **Stock watch faces decoded** ([[Stock Watch Faces]]): three faces (settings +0x50), RGB332 and 1-bit graphics, every element's data source. Rendered off the watch with random values. Found a vendor bug: on faces 0 and 2 the rain and snow icons are swapped.

## 2026-12-16 (late): display found, shared code, a flashable stock firmware
- Started on our own firmware. Disassembled the stock firmware 2806 with the TC32 toolchain: the **display is a 128 × 160 colour TFT on SPI** (PC3 data out, PC5 clock, PA1 chip select, PC6 command/data, PA2 backlight), used in landscape, with three init tables for different panel makes → [[Hardware]].
- The code every image of ours needs moved to `firmware/common`: the restore, the update gate, the maintenance commands (status, read, CRC, restart, chip IDs), the identity block and calibration, `pack.py` and `check_image.py`. Each image now names its own signature (`image_signature.h`). The dumper builds from it and passes `make check` and the power-cut test (11,049 runs).
- Began a RetroWatch base firmware (`firmware/retrowatch`: display, clock, button/touch/charger, stock command channel so the app works unchanged). **Paused, not built**: the user wants a flashable stock firmware first.
- **Stock firmware packed for the update path**: `firmware/stock/kw18-stock-2806-update.bin`, 113,140 bytes, SHA-256 `96a9a5c8…6d11f1`. The app's checks and both update-code models accept it and end with the stock image in flash. Never sent. The three ways back to stock, and the missing SWS write, are in [[Dumper Firmware]].

## 2026-12-16: the watch's flaky link
- Watched the phone's Android log over adb, with no update running. **Most connections to the watch die on the watch's side**:
  - many never get going (Android status 62: the watch never answered after the connect request);
  - others die while Android runs the link at **7.5 ms** to read the services. Several died exactly 5 s (Android's timeout) after that switch. Once the watch went silent while still answering basic link requests, with its service list half read.
  - Links that get through to the watch's own request (**62.5 ms, latency 20, 6 s timeout**) stay up for minutes.
- The watch doesn't restart when a link drops, its battery read about 50 %, and the phone's Wi-Fi is on 5 GHz, so none of those explain it. The stock firmware just can't keep up with a fast link → [[BLE Protocol]].
- build-52: an update (and **End a stuck update**) now waits for the link to settle on the watch's slow setting, up to 30 s, then 3 s of quiet, before the first packet. Android's saved service list is cleared only after a complete transfer, or when the update service is missing, since a full re-read is the phase the watch can't survive.
- **The dumper is on the watch.** With build-53 (battery minimum lowered to the vendor app's 20 %), the sixth send went through: all 3,221 packets in about 47 s, the link steady at 22.5 ms. The watch restarted into the dumper (version 1, 4 services). Its restore reported **done, no error**: stock image intact at 0x0 (113,124 bytes), stock boot flag set again. It answers in about 40 ms. Chip IDs: flash `0x134051` (512 KB), chip `0x5316`.
- **Flash read twice: both 524,288 bytes, identical** (SHA-256 `7534b176…54ba61`). Kept outside the repo. Map:
  - 0x00000–0x1BFFF stock firmware (`KNLT` flag set, byte 6/7 = 00 00, so no CRC check), 0x1E000 one more used sector;
  - 0x20000–0x2CFFF our dumper (flag cleared, as designed);
  - 0x3C000–0x67FFF 176 KB of what looks like graphics (fonts, watch faces);
  - 0x6E000–0x74FFF 28 KB, not yet identified;
  - 0x76000 the watch's own Bluetooth address and calibration (the SDK's MAC sector);
  - 0x78000–0x7AFFF records with timestamps, most likely the activity and sleep history.
- Pins, from the dumper's pin watch: the **button is PC7**, the SWS pin itself, low while pressed; the **"touch" is PC2**, high while touched. PB2 went low when the user touched the charger contact, so it's most likely charger detect. Table in [[Hardware]].
- The user decided the stock firmware will be made public. The full dump stays private (address, history, notification texts at 0x1E000). The public copy is `firmware/stock/kw18-stock-2806.bin`: the full 512 KB layout with only the firmware (0x00000–0x1BFFF) and the graphics (0x3C000–0x67FFF) kept, everything else `FF`. Firmware image alone: 113,124 bytes, SHA-256 `33e2cd1d…93639e`. The `A5:48:E3` in the firmware is the address prefix every KW18 shares; each watch's own last three bytes are in the blanked 0x76000 sector.
- **Back to stock**: the user tapped Restart; the watch came back at once as version 2806 with its 7 services. The whole round trip (stock → dumper → stock) worked as designed.
- The app's usual sync after connecting sent stock commands to the dumper too. The dumper ignores opcodes below its own range, so it did no harm.
- Side note: the build PC's PATH gained two entries in quote marks, which broke Gradle's unit-test runner (the test JVM couldn't start). Running Gradle with the quotes stripped from PATH in that shell works.

## 2026-12-14: opened the watch
- The chip is a **Telink TLSR8232** (markings `TLSR8232 / ZTC2215 / DS1792`), not the TLSR825x we guessed. It has its own SDK (8232 BLE SDK v1.3.0), not B85m. 16 KB SRAM; flash is 128 or 512 KB depending on the part.
- The board inside is marked **KW28**.
- The chip has 32 pins → **TLSR8232F512ET32**: 512 KB flash, and a reset pin (26). Pin 21 is PB7.
- Test points on the board: 5V, -5V, VDD, SDA, SCL and one going to chip pin 21. No SWS pad; SWS is pin 1 → [[Hardware]]
- Wrote **swsdump**: an M5StickS3 firmware that reads the flash over SWS, plus a PC script that saves it, reading every chunk until it agrees (twice, or three times after any mismatch). Read-only by design. The PC side is tested against a simulated StickS3. The firmware compiles cleanly (ESP32 Arduino core 4.0.0) and a ready-to-flash image is in the repo; not run on hardware yet. Wiring settled on G1 → SWS plus GND, no resistor or reset wire → [[Firmware Backup]]
- First runs on the real StickS3 (from another PC, one PowerShell command, `tools/swsdump/dump.ps1`): flashing works once the StickS3 is in download mode. Opening its serial port with DTR/RTS raised reset it, so the port now opens with both low. Then `connect` went silent for 90 s, cause unknown. Firmware v2 adds status on the StickS3's screen, a start-up line with the last restart's reason (so a crash shows on the PC), and a report every 2 s while connecting, including the SWS line level.
- Firmware v3 adds a `probe` command (listens to the line, then records raw reply edges). Result: SWS line flat at 0 V, 0 replies, though the wiring checks out (continuity to pin 1 through a 0 Ω resistor) and the watch works. Hardware work paused here. Next steps are in [[Firmware Backup]].
- Plan B (BLE dumper) researched from the 8232 SDK and the vendor app's OTA code: KNLT boot flag at +8, stock OTA zeroes the old bank's flag. Safe order: the dumper restores the stock flag first (flag byte written last), then disables itself, then dumps. See [[Firmware Backup]].
- **Fifth try** (build-49, vendor-exact sender): "End a stuck update" first failed with "Android refused to start the write"; after the connection was refreshed it worked and the watch left the update screen. The new send stopped at packet 140. Both drops so far came about 8–10 s after the start packet, which suggests a timing cause, not a data one. build-51 adds a **Bluetooth log** to the Firmware screen with a Copy button. It records link up/down with Android's status code, connection-parameter changes (from Android's hidden `onConnectionUpdated`), MTU, whether the update service was found, refused writes with Android's reason code, and transfer progress every 32 packets.
- The watch stayed on the arrow screen until it was **force-reset by shorting VDD to GND** with tweezers; it then left the update screen. Further tries postponed. Next time, first try **Firmware → End a stuck update** (build-48+), which needs the watch to accept a connection while on that screen. Whether it does is still unknown.
- build-49: the sender now copies the vendor app's update exactly (see [[BLE Protocol]]). Dropped our extras: the connection-speed request and the "still answering?" reads. Both put extra traffic on the link while the watch was busy setting up, which may be what dropped it. Added the 3 s wait, the 1 ms gap and the closing `02 FF`. The one difference left doesn't reach the watch: a packet Android refuses to take is tried again instead of giving up.
- **Fourth try** (build-47, fixed header): the watch accepted the header and showed its update screen (an arrow picture). The link dropped after 8 s at packet 180, and the watch then **stayed on the update screen** past 30 s. Reason, from the SDK: when the firmware registers its own result handler, the SDK's timeout only calls that handler and doesn't restart; the stock handler evidently doesn't restart either. Still safe: only the spare bank was written, and the new firmware is switched on only when all 3,217 packets arrived. build-48 adds **Firmware → End a stuck update**, which sends an end packet; with the count short, the SDK restarts the watch at once without switching. build-48 also waits 3 s after the start packet, as the vendor app does, and shows Android's disconnect status.
- **Real cause of the failed sends** (three tries: stopped at 36, 19, 36): `pack.py` wrote byte 6 = `0x5D` but left byte 7 at 0. The stock update code wants `0x02` there, so it refused the image at the very first data packet, erased nothing that mattered and restarted. The ~36 "sent" packets were only sitting in the phone's Bluetooth buffer. My model of the update code had missed that check. Fixed in `pack.py`, the app's image check (it now refuses the old file) and both models of the watch. build-47 also checks every 4 KB that the watch is still answering, and shows how long the transfer ran. The watch kept its stock firmware every time.
- **First send to the KW18** (build-45): stopped at packet 36 of 3220, and the watch restarted with its stock firmware, as designed. Most likely cause: Android confirmed a packet as "congested" (taken, buffer full) and the sender treated that as a failure; the watch then timed out the update and restarted. build-46 counts congested as sent and pauses 60 ms, retries busy refusals, no longer asks for a faster connection (the vendor app doesn't), and shows the exact reason if it stops again.
- No spare TLSR8232 device, so the rehearsal is dropped; the plan is to send to the KW18 itself, carefully. Hardened first: `make check` now proves the flash driver's inner routines and everything they call run from RAM. RAM headroom checked (about 2.8 KB of stack). The app now refuses to send while Android has the watch paired. The real packed image passes the app's checks and the model of the watch's update code. Send-day checklist in [[Dumper Firmware]].
- RetroWatch firmware screen built (Settings → Watch firmware): sends the dumper with every check ticked off first, reads the flash in CRC-checked 4 KB pieces, probes pins, I²C and analog registers. Found in the SDK: the update needs the `01 FF` start packet, any end packet restarts the watch at once, and the whole transfer has 30 s by default (the dumper now allows 200 s). See [[Android App]], [[BLE Protocol]].
- Built the BLE dumper (`firmware/dumper/`): stock restore first, then flash, probes and a stuck-only update path. Telink TC32 toolchain via WSL. Power-cut simulation (11,049 runs), static flash-writer check and packer test all pass. Not run on hardware. Marked the SWS and GND pads from a photo. See [[Firmware Backup]].
- Flash dumps no longer go in the repo: they're the vendor's firmware, and the repo is public. `backup/` and `*.bin` are git-ignored.
- Found the [FitPro LT715 project](https://github.com/e-labInnovations/FitPro-LT715-TLSR8232): same chip, already dumped over SWS with a Blue Pill and pvvx's USB2Swire, with custom firmware built on the 8232 SDK. That's now Plan A → [[Firmware Backup]]

## 2026-12-13: first release
- GitHub CLI logged in on the PC. Published **build-13** (all of 2026-12-12's work, tabs included) as a GitHub release. ✅ The phone updated itself from build 5.
- Release notes no longer carry the Co-Authored-By line.
- **build-15:** App updates moved from the Phone tab to the end of Settings.
- Looked at Notify for Mi Band's features → list of what the KW18 can support (notification rules, call rules, button actions, calendar reminders, lost-phone alarm…). Not built yet.
- Custom watch faces: the stock firmware doesn't answer `25 03`; the upload start (`25 01`) waits for a firmware backup.
- **Google Health** reads what RetroWatch writes to Health Connect, except blood pressure → [[Android App]].
- **Restyle** modelled on the Morphe app → [[Android App]]. First install showed black text on the dark panels; fixed.
- **Tested with the phone on adb and the watch on the wrist:** ✅ history sync works on real data. Measure now sent `14 01`, then the watch dropped the link (status 8).
- Found and fixed two reconnect bugs (stacked autoConnect requests; a race when the link was still up) → [[Android App]]. After the fix the phone connected, but the watch never answered the first handshake and timed out, repeatedly. Maybe the measurement was still running. ADB then went off, so it's unconfirmed.
- **App icon** from Flaticon (juicy_fish), credited in Settings → About and the README.
- **build-18** published with all of the above.
- Flaticon icons (juicy_fish) replace the Material ones on the tabs and section titles, in **build-19**.
- The app's two notifications used Android system icons that didn't show; they use our icons now.
- **Second test session** (phone on adb, watch on the wrist):
  - ✅ Vibrate and the test notification reach the watch (felt and seen).
  - ✅ 12-hour clock switches, and a test alarm rang.
  - ✅ History sync, auto measure (every 30 min), Health Connect copy, all four tabs, notification icon.
  - Measure now (`14 01`): link stayed up, but **no `14` reply** in 60 s. The vendor app reads the values from that same reply.
  - Measure now fixed (build-22): the KW18 ignores `14`, but measuring every minute (`19`) starts the sensor and `38` streams the values live (HR 53–74 seen changing). ✅ Confirmed with the button on the phone, including a link drop partway.
  - HyperOS still shows Android's placeholder icon on our notification and in the status bar, though App info shows ours. ✅ A phone restart fixed it: the system UI had kept the copy from the first install, which had no icon.
  - Evening: the watch mostly wouldn't connect (status 62 from about 17:24, one 10 s link at 17:35, also after an app restart), so Find phone couldn't be tried. It shows no music menu.
  - Added: "Connected" in the top pill, pull down to refresh/reconnect, and an Appearance screen modelled on Morphe's (builds 24–26).
  - Turning the phone's Bluetooth off and on brought the watch back (17:44). But with Bluetooth off the app kept showing "Connected" (Android sends no disconnect then), and a write into the dead link crashed it (DeadObjectException). Build-27 follows the Bluetooth switch (shows "Bluetooth off", reconnects when on) and no longer crashes. ✅ Confirmed on the phone.
  - Find phone pressed on the watch at about 17:50: **no `06` arrived**. The link dropped (status 8) around then, so untested still.
  - **Why reconnects fail fast:** Android's Bluetooth log shows the link layer connecting (30 ms interval), then 160 ms later "Failed to read remote features: HCI_ERR_CONN_FAILED_ESTABLISHMENT" (status 62). The watch doesn't answer after the connection forms. Watch side (firmware/radio). Toggling the phone's Bluetooth has twice brought it back at once; unclear why. Other apps also hold pending connections to it (conn_id 44, 59, 60 alongside ours).
  - From 17:50 the watch stayed unreachable, and none of these helped: Bluetooth toggle, watch restart, 2 min without attempts. Every attempt forms the link (interval 30 ms), then the watch stays silent ("failed to read remote features"). Phone Wi-Fi was on 5 GHz and no other Bluetooth device was connected.
  - About 18:00 the watch connected once held against the phone, so a weak signal plays a part.
  - Face switching `18 n` tried: no reply and no change on the KW18, so a "lock watch face" setting isn't possible with the stock firmware.
  - Find phone tried twice more (about 17:50 and 18:02): both times the watch wasn't connected, so still untested. The connection is the blocker.
  - Added (build-28): calls on the watch with reject, Do Not Disturb, low-battery alert, CSV export. Icons: juicy_fish "incoming call" 9722896 and "download file" 6402129, credited in the README.
  - Added (build-29): battery logging with chart, 7-day history and run-out forecast. Icon: juicy_fish "battery level" 5556157.
  - FitCloudPro checked (APK 2.6.6 decompiled offline, not installed): it can't talk to our watch (no `0x56FF`, no Telink OTA; Realtek and Nordic only), so the AROAQ "KW18" is a different board in the same case. AdorHealth's own code lists ~45 models; ours is code I2G, sibling I2F. Rebrands Valore VHA-21 and DAS 4 SP01 use AdorHealth only. Adorone's second app, AdoreMe (iPhone), is gone from the App Store. See [[Hardware]] and [[Firmware Backup]].
  - Searched listings of this watch for other apps. Most name none; one seller (AROAQ on Noon) says **FitCloudPro**, with slightly different specs (BT 5.0, 170 mAh). Runton Technology is only an exporter. Details in [[Hardware]].
  - Retried the Adorone firmware server: still dead from 26 countries and from inside mainland China, all ports. No newer app or other host. Details in [[Firmware Backup]]. The chip dump over SWS stays the only way to get the stock firmware.
  - Renamed everything from K18 to **KW18**, the real model name: GitHub repo `pegacha/kw18-retrowatch` (old address redirects), PC tool `kw18tool`, these notes, the app's texts. Photo of the watch at the top of the README and this wiki.
  - The link drops a lot: status 8 after 17–27 s (once before the app had sent anything), then runs of status 62. It then held for 6+ minutes. The watch asks for a 5 s supervision timeout. From the PC it advertises faintly (-88 dBm). Possibly the watch's firmware or radio; the phone's Wi-Fi on 2.4 GHz may add to it. Unproven.
  - Found: an earlier alarm from another app switched off the Sleep as Android copy on the watch. Fixed.

## 2026-12-12 (night): tabs
- The app is now four tabs on a bottom bar (Today, Watch, Settings, Phone) instead of one long page of cards → [[Android App]]. Not seen on a device yet.

## 2026-12-12 (night): measure now, Health Connect
- Added **Measure now**, per-app notification switches, the charging flag in the status, and copying the history into **Health Connect** → [[Android App]]. Not tried on the phone yet.
- Found that a `1F` from the watch means "reject the incoming call".

## 2026-12-12 (night): health reminders
- Watch settings now include water and breathing reminders, a high heart rate alert and automatic measuring → [[Android App]]. Layouts in [[BLE Protocol]]. Not tried on the watch yet.

## 2026-12-12 (night): Sleep as Android
- The watch now follows Sleep as Android's alarm: it buzzes while it rings, its keys snooze or dismiss, and the next alarm is copied to watch alarm 5 as a backup → [[Android App]]. Not tried yet.

## 2026-12-12 (night): watch settings
- Pulled the exact layouts of the settings commands from the vendor app: alarms (5 slots), move reminder, sleep window, do-not-disturb, raise-to-wake, 12/24 h, language, disconnect alert, user profile → [[BLE Protocol]].
- RetroWatch has a **Watch settings** screen for all of them → [[Android App]]. Not tried on the watch yet.

## 2026-12-12 (night): history and self-update
- Decoded the **history** protocol and checked it from the phone and the PC → [[BLE Protocol]]. The watch keeps 15-minute slots with steps, sleep per minute, heart rate, blood pressure and SpO₂.
- `0F` (which days have data) is only answered after the clock is set.
- The battery push has a charging flag (`0B 26 01`).
- RetroWatch now syncs history, rings the phone on "find phone" and handles the music keys.
- RetroWatch can **update itself** from GitHub releases → [[Android App]]. Publishing waits on `gh auth login`.

## 2026-12-12 (evening): weather in the app
- A WhatsApp notification shows the **WhatsApp icon**, so the type codes pick the icon.
- RetroWatch sends weather from **IPMA** in Portugal (Open-Meteo elsewhere) → [[Android App]]. ✅ It shows on the watch.
- Emoji are now stripped from notifications (they showed as boxes).
- Fixed a reconnect storm after a reinstall by waiting longer between retries.

## 2026-12-12 (evening): RetroWatch running on the phone ✅
- Installed on the test phone. Pairs, sets the clock, reads firmware, battery and steps.
- Vibrate, the test notification and a forwarded WhatsApp notification all worked on the watch.

## 2026-12-12 (evening): full command audit, weather, watch faces, app builds
- Audited every command the vendor app can send: ~45 opcodes, all now in [[BLE Protocol]]. Rule found: reply opcode | `0x80` = failed / no data.
- **Notification types:** the full list has 24 apps + "other" (100). Our Facebook (5) and Twitter (6) codes were wrong: the right ones are 17 and 7 (5 is Messenger, 6 Skype). Fixed in the app and the PC tool.
- **Weather (`1D`):** city / now / 3-day forecast format and the icon codes are worked out. Sent a test report to the watch and got no reply (normal for settings). Still to check: does it show on screen?
- **Watch faces (`25`):** the upload format is RGB565 pixels in 16-byte packets. The KW18 reports "no custom face" and stayed silent to the face-list query, so the stock firmware probably has no face handler.
- The watch pushes **`0B 27`** (battery 39 %) unprompted.
- Android SDK licenses accepted and the SDK installed. The app builds (needs compileSdk 37.1).

## 2026-12-12 (night): Android app started
- GitHub repo `pegacha/kw18-retrowatch` (public) is linked and pushed. The wiki will mirror these notes via `tools/sync_wiki.py`.
- Wrote **RetroWatch** v0.1 → [[Android App]]: pairing, status, time sync on connect, vibrate, test notification, notification forwarding.
- The protocol was ported to a pure Kotlin module. 11 unit tests pass against real captured packets.
- The app module isn't compiled yet: the Android SDK licenses need accepting first → [[Tools and Setup]].

## 2026-12-12 (late): hunting the firmware online
- Tried a time sync, but the watch had stopped advertising (asleep, or a phone grabbed it). To retry.
- The app's firmware request for our watch would be `get_firmware_info?type=6172`.
- The Adorone server is dead from every region tested, including HK, JP and SG. Wayback has nothing useful.
- FunDo Pro: its "KW18" is an unrelated MediaTek watch, and it has no Telink support. Dead end.
- Conclusion: a firmware backup needs the SWS hardware route → [[Firmware Backup]]. Details are in that note's table.

## 2026-12-12 (evening): first contact from the PC
- kw18tool connects once the watch is next to the adapter (it timed out at −82 dBm).
- Verified ✅: time sync (echoed exactly), device info (**fw 2806 / 0x0AF6, band type 24**, MAC in bytes 3–8), current activity (0 steps), battery via the standard `0x2A19` (41%).
- Vendor battery opcode `0B` gets **no reply**. Device info `0C` answers only sometimes.
- **`33F3` is write-without-response only.** Writing with response dropped the connection. Fixed in the tool.
- The PnP ID spoofs Apple's USB vendor ID (0x05AC).
- `find on` made the watch vibrate ✅. An SMS notification "Hello from the PC" showed on the watch screen ✅. So the stock firmware can do more than tell time: it just had no app.

## 2026-12-12
- Project started. Installed JDK 21, jadx 1.5.7 and adb. Ghidra 12.1.4 was copied into the project.
- The QR code → `adorone.cn` is dead (connection refused). No archive copies exist.
- nRF Connect scan: the watch advertises **KW18** with the Telink OTA service → **Telink TLSR82xx**. Vendor service `0x56FF`.
- Downloaded **AdorHealth 2.0.60** (`com.adorone`) from APKPure. Signer CN=adorone. Decompiled with jadx.
- Mapped the command/reply protocol and the OTA path → [[BLE Protocol]]. OTA is stock Telink with no auth.
- **The firmware is not in the APK.** It was downloaded from the dead server → a backup must come from the chip via SWS → [[Firmware Backup]]
- Added a BT dongle to the PC. Wrote the `kw18tool` PC console. First scan didn't see the watch, probably because it was still connected to nRF Connect.
- Set up the git repo for `KW18` and these notes.
