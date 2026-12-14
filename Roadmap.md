# Roadmap

Back to [[KW18 Overview|Home]]

## Phase 1: understand the stock watch ✅ mostly
- [x] Identify the chip (Telink TLSR8232, read off the chip) → [[Hardware]]
- [x] Decompile the vendor app, map the protocol → [[BLE Protocol]]
- [x] PC test tool
- [ ] Verify the protocol on the real watch with kw18tool
- [ ] Open the watch, photograph the PCB, find the SWS pads (opened 2026-12-14: chip read, board marked KW28)
- [ ] **Back up the flash** → [[Firmware Backup]]
- [ ] Load the dump in Ghidra (TC32 isn't supported out of the box: look for a Ghidra TC32 processor module). Find the display driver, buttons, sensors

## Phase 2: custom firmware
- Build on Telink's 8232 BLE SDK, keeping Telink OTA so updates go over BLE.
- Start minimal: clock + BLE + OTA. Then add features one at a time.
- Keep the stock-compatible protocol where it's sensible, so the PC tool keeps working.
- Fallback: binary-patch the stock image.

## Phase 3: Android app (started early, against the stock firmware) → [[Android App]]
- Kotlin + Jetpack Compose + Nordic Android-BLE-Library.
- Port `protocol.py` first. Features: time sync → notifications → steps → OTA updater.
- Gadgetbridge is a reference, and a possible place to upstream support later.
