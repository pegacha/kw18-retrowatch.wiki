# Roadmap

Back to [[KW18 Overview|Home]]

## Phase 1: understand the stock watch ✅ mostly
- [x] Identify the chip (Telink TLSR8232, read off the chip) → [[Hardware]]
- [x] Decompile the vendor app, map the protocol → [[BLE Protocol]]
- [x] PC test tool
- [ ] Verify the protocol on the real watch with kw18tool
- [ ] Open the watch, photograph the PCB, find the SWS pads (opened 2026-12-14: chip read, board marked KW28)
- [ ] **Back up the flash** → [[Firmware Backup]] (first SWS try on 2026-12-14: the line is held low and the chip doesn't answer; paused)
  - [x] BLE dumper firmware built and tested off the watch (2026-12-14)
  - [x] RetroWatch: send the dumper, receive and verify the dump, probe screen (built 2026-12-14, not used on a watch)
  - [ ] Rehearse on a spare TLSR8232 device
- [ ] Load the dump in Ghidra (Ghidra 12 has a `Telink_TC32` processor module; load at base 0x0, as the FitPro LT715 project does). Find the display driver, buttons, sensors

## Phase 2: custom firmware
- Build on Telink's 8232 BLE SDK, keeping Telink OTA so updates go over BLE.
- Start minimal: clock + BLE + OTA. Then add features one at a time.
- Keep the stock-compatible protocol where it's sensible, so the PC tool keeps working.
- Fallback: binary-patch the stock image.

## Phase 3: Android app (started early, against the stock firmware) → [[Android App]]
- Kotlin + Jetpack Compose + Nordic Android-BLE-Library.
- Port `protocol.py` first. Features: time sync → notifications → steps → OTA updater.
- Gadgetbridge is a reference, and a possible place to upstream support later.
