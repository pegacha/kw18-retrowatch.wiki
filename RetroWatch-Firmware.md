# RetroWatch firmware

Back to [[KW18 Overview|Home]] · Code: `firmware/retrowatch/` (README there has the details) · Shares `firmware/common/` with the [[Dumper Firmware]]

Our own firmware for the KW18. It keeps the stock command protocol, so the [[Android App]] works with it as with the stock firmware.

**Status (2026-12-17): version 11 built; `make check`, the power-cut tests, the face test and the step-counter test pass. Never run on the watch.** Image: 75,204 bytes packed. In the repo's `firmware/images/` (not pushed yet), where the app downloads it from. The user sends it.

## What it does (version 11)
- **The watch face**: the stock face 2 (the cyan one, see [[Stock Watch Faces]]), rebuilt as a face file in our own format, with every element live: time with a blinking colon, seconds, date, today's steps, weather icon and temperature (°C or °F, as the app is set), Bluetooth, battery level. **The cyan is set from the app** (opcode `70`, [[BLE Protocol]]).
- Notifications as pages, with a buzz (six for a call). "Find my watch" shows a screen and buzzes until any input.
- Steps: its own step counter on the accelerometer's samples, from midnight (needs the clock set). Battery percent from our own table from 35: 100 % is where a full battery settles ([[Hardware]]). Both in RAM only, like the weather and the face colour.
- The info screen (button twice): battery % and mV, steps and the sensor's state, uptime.
- Display, clock, button, touch key, charger input, as in version 10.
- Pins and chips used: [[Hardware]].

## From version 30 (built 2026-12-20, not yet on the watch)
- **Saved data** in flash at `0x78000`–`0x7FFFF` (stock's settings and logs; stock is a backup only now): settings (`0x78000`, 2 sectors), messages (`0x7A000`, 2), history (`0x7C000`, 4). Each is a ring of records whose header is written last. Settings are the newest packet of each kind, replayed through the command handler at start-up; an unchanged packet writes nothing.
- **History** as stock keeps it: 15-minute slots of steps, a sleep state a minute and the heart rate; stock's `03`, `0F` and `24` answered, so the app's sync, sleep summary and Health Connect export work. Distance and kcal from height and weight (stride 0.415 × height; 0.75 kcal/kg/km).
- **Screens**, a press steps through them: face, activity, sleep, heart rate, messages, music, find phone, stopwatch, power, info. A 3 s hold is the screen's action (read the messages, play/pause, ring, start/stop/reset, the power menu, measure again).
- **Switching off** keeps the chip running (no deep sleep: its wake path restarts the chip, which a trial image never exercises): Bluetooth off, panel asleep, suspended 2 s at a time. A 3 s hold or the charger switches it on. Battery low is said at 10 %; a minute at 0 % switches it off.
- Camera remote (`07`, `06 02`, `06 03`), restart and clear data (`0E`), the advertised name (`2C`; the GATT name stays KW18).

## From version 31 (built 2026-12-20, held back until 30 is tried)
- **Faces of any design**, format version 2 (firmware/faces/README.md): masks, RGB332, 16-colour and full-colour pictures; numbers, glyphs picked by a value, indicators, the temperature, analog hands, arcs, bars, rectangles; 25 sources.
- Drawn a row at a time in 48-pixel strips, each element over the ones before; only changed areas.
- The app sends a face (`79`–`7B`) into the spare one of two 112 KB slots at `0x3C000`; it takes over once whole and checked; `7D` goes back to the built-in face.

## Version 33 (built 2026-12-22, not yet on the watch)
- Messages come up on the button for 15 s after they arrive, then the watch goes back to the face.
- From 34, the app chooses what a message shows: its app, its text cut short, or its text scrolling. Once dark, any screen not in use goes back to the face.
- Raise to wake rewritten: a turn of about 25° or more, held still with the screen up. See the [[Log]].
- The fixes from the complete review: safer rescue, keep and face transfers, and the screens' smaller faults.

## Watch faces
- One face at a time. The format (`.rwf`, `firmware/faces/README.md`) is a small file: a palette, pictures (1-bit masks drawn in a palette colour, or RGB332), and a list of elements, each tied to a value (hour, minute, second, month, day, steps, battery, Bluetooth, charging, weather, temperature). It's made to be sent from the phone later; version 11 has only the built-in face.
- `firmware/faces/make_digital.py` builds the built-in face from the stock firmware's own graphics and checks it against frames drawn by the stock firmware's rules. The app shows the same file as its preview, drawn by the same rules (`FaceFile` in the protocol module).
- Up to 8 colours; the app sets the main one (slot 1).

## The app's firmware switch
- The device-info reply's version says what runs: **2806 = stock**, 1 = dumper, anything else below 100 = RetroWatch (`WatchFirmware` in the protocol module).
- The app keeps full stock support. RetroWatch-only features are offered only while RetroWatch runs. The Watch tab's firmware row shows e.g. "RetroWatch 10" or "stock firmware 2806".

## Trial, keep, go back
- Installed from stock through the stock update, it starts **on trial**: like the dumper, it first makes the previous firmware bootable again, so any restart goes back.
- **Keep** (app, opcode `6B`): it becomes the firmware that starts. The previous one stays in its bank, with its first sector saved.
- **Go back** (app `6C`, or the button held 10 s): the previous firmware is put back and the watch restarts into it.

## Its own update path
- No spare flash for staging (two banks of up to 0x1C000 bytes; the rest is stock data and graphics), so an update goes into **the other bank and replaces the previous firmware**.
- Only a kept RetroWatch takes updates. The app sends `6D`: RetroWatch forgets the saved copy, zeroes the other bank's flag, erases it one sector every 150 ms (Bluetooth stays up; about 5 s), then opens the Telink update. The image itself goes over exactly as for the stock firmware.
- The new image starts on trial; a restart goes back to the RetroWatch that sent it.
- **Writes from RAM only (17):** every flash write is copied into a RAM buffer first. Writing constants straight from flash zeroed 15's kept mark and backup record on the KW18 (→ [[Log]], 2026-12-17 evening).
- **Rescue into a blank bank:** a stuck RetroWatch with unknown banks takes an update into the other bank with no erase; the app sends one only when the watch's CRCs show that bank erased.
- **Update screen (17; built as 16, never sent):** from the first `6D` or update packet the watch shows only `UPDATING` with `PREPARING n%` / `RECEIVING n%` and a bar, `WAITING FOR THE PHONE` after 3 s without packets, then `DONE, RESTARTING` or `FAILED: <reason>`, held 2 s in the SDK's result callback before its restart. Everything else waits; the 10 s hold still restarts.
- Stock comes back by sending `kw18-stock-2806-update.bin` the same way.

## Safety
- One rule for every step: before a write that could leave an image half-finished, another complete image is what the ROM would start.
- Keep rewrites its own first sector. That's safe because the CPU runs that range from RAM (register 0x60C, the RAM code covers 0x1C00 bytes); `check_image.py` checks it.
- Two RetroWatch versions share a signature, so the restore asks the boot register first.
- `test_update_path.c`: install → keep → go back → update into bank 0 → keep → go back → update into bank B → keep → stock back. Power cut at every flash operation, plus every operation of the next start-up, in each phase. All pass; a deliberately wrong keep order fails. Also run with 16's layout (backup area 0x10000 into the image).
- On the KW18's real flash: `make test-kw18` (the SWS install, then a next version) and `make test-kw18-next` (15 as installed sending the catalog's RetroWatch). The second caught 16 mistaking its own saved copy for a second previous image; the search now skips banks inside an image.
- Remaining risks: never run on hardware (the sensors, the motor and the display offset are untested too); a half-finished erase reading back as `0x4B`; a kept image whose start-up code or Bluetooth and button all break (no SWS route).
