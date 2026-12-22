# Roadmap

Back to [[KW18 Overview|Home]]

## Phase 1: understand the stock watch ✅
- [x] Identify the chip (Telink TLSR8232, read off the chip) → [[Hardware]]
- [x] Decompile the vendor app, map the protocol → [[BLE Protocol]]
- [x] PC test tool; protocol checked on the real watch
- [x] Open the watch, read the chip, find the test pads (2026-12-14; SWS never answered)
- [x] **Back up the flash** through the BLE [[Dumper Firmware]] (2026-12-16), then back to stock
- [x] Disassemble the stock firmware: display, inputs, charger, accelerometer, motor, battery, watch faces → [[Hardware]], [[Stock Watch Faces]]
- [ ] Identify the I²C chip at `0x38` (heart rate?) and the pins PB3, PB4, PB5, PC1

## Phase 2: custom firmware → [[RetroWatch Firmware]]
- [x] Built on Telink's 8232 BLE SDK, keeping Telink OTA, with its own trial / keep / go-back and update path
- [x] Keeps the stock protocol where sensible, so the app works with either firmware
- [x] Version 11: the stock face 2 with a colour from the app, steps, battery, weather, vibration
- [x] First run on the watch
- [x] Face upload on the watch (RetroWatch 31: format version 2, two flash slots)
- [x] Face templates in the app (build 108)
- [ ] Google Fonts picker for the faces (next build)
- [ ] Turn-by-turn arrows from Google Maps
- [ ] A face designer
- [x] Heart rate, alarms, settings, history (29, 30)

## Phase 3: Android app → [[Android App]]
- [x] Kotlin + Jetpack Compose; full support for the stock firmware
- [x] Firmware screen: sends RetroWatch, the dumper or the stock firmware, downloaded from the repo
- [x] Firmware switch: RetroWatch-only features (keep, go back, its updates, the face colour) show only while it runs
- Gadgetbridge is a reference, and a possible place to upstream support later.
