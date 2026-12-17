# Dumper firmware

Back to [[KW18 Overview|Home]] · Part of [[Firmware Backup]] (Plan B) · Code: `firmware/dumper/` · Commands: [[BLE Protocol]]

A small firmware for the KW18's TLSR8232, sent through the watch's **own stock update path** (Telink OTA, no authentication). It backs up the stock firmware over Bluetooth, because the SWS pin can't be used ([[Firmware Backup]] (Plan A)).

**Status: built and tested on the PC only (2026-12-14). Never run on hardware, nothing sent to the watch.**

## What it does
1. **Puts the stock firmware back in charge of booting**, before the radio or any pin is touched.
2. Offers the **whole 512 KB flash** over the watch's own command channel (`0x56FF`).
3. Offers **probes** for mapping the board: pins, buttons, I²C devices, chip and flash IDs.
4. If step 1 can't finish, it **stays reachable and accepts a new image**, so there's always a way out.

The display stays dark while it runs: it doesn't know the display pins yet, and it won't drive unknown pins. The display comes back as soon as the watch reboots into the stock firmware.

## How the chip boots
From the 8232 SDK (`liblt_5316.a`, disassembled 2026-12-14):
- Every image has `KNLT` at offset 8. The `K` (`0x4B`) is the **boot flag**.
- The boot ROM starts **bank 0** if its flag is `0x4B`, otherwise the **second bank** (`0x20000` by default).
- Register `0x63E` reads 0 when the ROM started bank 0. The SDK's `cpu_wakeup_init()` uses this to pick where updates go.
- An update (`otaWrite`) writes to the bank that isn't running:
  - It keeps the new flag byte blank (`0xFF`) and reads every 16-byte packet back after writing it.
  - It checks the size: the last packet index must equal the size field (`+0x18`) divided by 16.
  - If byte 6 is `0x5D` and byte 7 is `0x02`, it also checks a CRC-32 over the image. `0x5D` with any other byte 7 makes it refuse the image at the first packet.
- Only then does `ota_set_flag()` write `0x4B` to the new image and **zero all four `KNLT` bytes of the old one**.
- Any failed check reboots with the flags untouched, so the old firmware stays.

So once the dumper is installed, the stock image doesn't boot any more, and marking the dumper bad on its own would leave nothing bootable. The dumper has to make the stock image valid again first.

## The restore, step by step
| Step | What | If the power fails here |
|---|---|---|
| 1 | Find its own bank two ways (its signature read over SPI, and register `0x63E`); they must agree | Nothing written yet |
| 2 | Find the stock image: the bank with zeroed `KNLT` and a sane size | Nothing written yet |
| 3 | Copy the stock first 4 KB sector into blank space inside its own image, read it back, then save a header with the CRC | The dumper boots again and starts the copy over |
| 4 | Erase the stock sector, write the copy back **with the flag byte blank**, read all 4 KB back | The dumper boots again, finds the saved copy, carries on |
| 5 | Write the flag byte: the one write that makes the stock image bootable | Either it stuck (stock boots, complete) or not (the dumper boots and redoes it) |
| 6 | Zero its own flag | Stock boots either way, because the ROM checks bank 0 first |

After that, every reboot starts the stock firmware: a crash, a watchdog reset, a flat battery, or 10 minutes with nobody connected.

Every write is read back and retried up to three times. Only three sectors can ever be erased: the two backup sectors and the stock first sector. The flash isn't touched at all if its write-protect bits are set.

If a check fails, the dumper stops before any write it can't undo, keeps running, and reports why over Bluetooth (status command `60`).

## When it's stuck
The Telink update service only takes data when the restore failed **and** the stock image can't boot.
- An update then goes into the stock bank, with room only up to the dumper. On success the SDK marks it valid and retires the dumper.
- The new image can be a fixed dumper, the original firmware rebuilt from the dump, or our own firmware.
- After a successful restore the service ignores writes, because an update would overwrite the stock firmware it just restored.
- The SDK allows a whole update 30 s from its start packet; the dumper raises that to 200 s, for a stock-sized image. Above 268 s the chip's tick counter would wrap.

## Identity
The dumper uses the watch's command channel and the name `KW18`.
- It answers `0C` (device info) as an **older KW18, version 1**.
- `pack.py` can fill in the watch's real address and its stock `0C` reply with the version lowered. Then the AdorHealth app would see an older KW18 and, if its server ever came back, offer its update.
- The app recognises models by the first three bytes of the address ([[Hardware]], listings).
- If the identity isn't filled in, the dumper uses the address the stock firmware keeps at `0x76000` (the SDK's spot), if there is one.
- **An image with a real address filled in never goes in the repo.**

It reads the radio calibration (`0x77000`, `0x77040`) from its physical address. The SDK reads it through the CPU's view of flash, which is shifted when running from the second bank, so that view would give the wrong values.

## Probes
All read-only, except the I²C ones, which are open drain:
- They never drive a pin high. A line goes low or is released, with the 10 kΩ pull-ups on.
- They never touch **PC7 (SWS)**. While the dumper runs, the stock firmware isn't holding that pin either, so [[Firmware Backup]] (Plan A) may work then.

| Probe | Tells us |
|---|---|
| Pin snapshot | input level, input enable, output enable, output latch, GPIO function for PA, PB, PC |
| Pin watch | every change, with a time stamp: press the buttons and see which pins move |
| I²C scan | which addresses answer on a given pin pair (try the `SDA`/`SCL` test pads first) |
| I²C register read | ID registers (`WHO_AM_I` and friends) of the sensors found |
| Analog registers | power and clock set-up |
| Flash and chip IDs | flash maker and size, unique ID, chip ID (`0x5316` expected) |

## Tests
- **`make test`**: the real `restore.c` runs on the PC against simulated NOR flash, where a write only clears bits and an erase sets a 4 KB sector to `0xFF`, plus a model of the boot ROM.
  - The power is cut at **every flash operation and every pair of them**, 11,049 dumper runs in all.
  - After every operation the test checks that something boots and that the ROM never picks an incomplete stock image.
  - At the end, the stock image must be back byte for byte, with nothing else changed.
  - Fault cases: write-protected flash, a sector that won't erase, a write that won't stick, an unexpected header, a duplicated signature. Each must stop cleanly, with the dumper still bootable.
  - Deliberately broken versions are caught: writing the flag together with the sector, and retiring the dumper first.
- **`make check`**: lists every function in the built image that refers to a flash write or erase, and fails on anything unexpected.
  - The SDK's pairing storage is linked in but unreachable: `bls_smp_enableParing(0)` returns first.
  - The update code is reachable only through the guarded write.
  - It also checks the image layout.
- **`test/test_pack.py`**: the packed image, split into packets the way the vendor app does it, goes through a model of the stock update code. The good image must be accepted and any single flipped bit refused.

## Recovery: getting the stock firmware back
Three ways back to the stock firmware, from any of our images (the dumper, and later our own firmware, which run the same restore from `firmware/common`):

| Route | When | What it needs | Tried on the KW18? |
|---|---|---|---|
| **1. Restart** | the restore finished (the normal case) | a restart of any kind: the app's Restart, the watchdog, a crash, the battery running flat | **yes**, 2026-12-16: dumper → Restart → stock 2806 |
| **2. Send the stock firmware** | the restore failed and the stock image can't boot | the update image `firmware/stock/kw18-stock-2806-update.bin`, sent from the app's Firmware screen while our image runs | no: that case has never happened, and it can't be staged without risking the watch |
| **3. Write the flash over SWS** | nothing boots | a programmer that can write the TLSR8232's flash over SWS, and the private full dump | no: `tools/swsdump` only reads, and it hasn't worked yet |

- Route 2's image is the stock 2806 image packed with the CRC check on (details in `firmware/stock/README.md`). Only bytes 6-7, the size field and a 16-byte tail differ from the original. The app's checks accept it, and the models of the watch's update code (`common/test/test_pack.py`, and `StockUpdateImageTest` in the app) end with the image in flash byte for byte.
- The update lands in the stock bank, with room only up to our image (128 KB from bank 0 when ours runs at `0x20000`), so it can't overwrite the image doing the update.
- The flash data outside the firmware (graphics at `0x3C000`, the address and calibration at `0x76000`, history) isn't touched by route 2. Route 3 would need the **private full dump** (`kw18-flash-20261216-1932.bin`), not the public copy, which has the address and calibration blanked.
- **Gap:** route 3 doesn't exist yet. Until it does, a watch where our image can't start *and* the stock image is broken can't be recovered. That's the case the restore's design keeps from happening: the stock flag is only set after the stock image is complete, and our own flag only cleared after that.

## Risks that remain
- **It has to start at all.** If it crashed on every boot before step 6, the watch would be stuck in it with SWS unusable. That's why the restore runs first, with nothing but the flash driver, built from the SDK and config the LT715 project runs on real TLSR8232 hardware. A rehearsal on a spare device covers the rest.
- **Power during step 4's erase.** An erase cut at exactly the wrong moment could in theory leave the flag byte reading `0x4B`. Keep the watch on the charger with a healthy battery; the app will refuse otherwise.
- **The KW18's stock update code may not be this SDK's.** The dumper accepts both known ways of zeroing the flag and refuses anything else without writing.

## Building
- Toolchain: Telink `tc32_gcc_v2.0` (x86-64 Linux only, so WSL on Windows). The download and its SHA-256 are in the LT715 project's Dockerfile.
- SDK: `telink_hawk_ble_sdk_v1.3.1`, from the [FitPro LT715 project](https://github.com/e-labInnovations/FitPro-LT715-TLSR8232) (`sdk/tlsr8232`).
- Neither is in our repo. Commands are in `firmware/dumper/README.md`.

## Before it touches the KW18
- [x] RetroWatch side (2026-12-14): **Settings → Watch firmware**, see [[Android App]]. Built and unit-tested, never used on a watch
- [x] ~~Rehearsal on a spare TLSR8232 device~~: there is none. Decided 2026-12-14: go ahead on the KW18 itself, accepting the risk, after hardening the part that runs before the restore (below)
- [ ] Explicit go-ahead on the day

### Where it could still go wrong
Once the restore has finished, any crash, reset or flat battery just starts the stock firmware. The only window that can lose the watch is the code that runs **before** the restore finishes:
- **Chip start-up and clock set-up.** These are the SDK's own calls, in the same order as the LT715 example that runs on real TLSR8232 hardware. The clock comes from the 24 MHz crystal, which every TLSR8232 needs for Bluetooth.
- **The restore itself.** Covered by the power-cut simulation (every single and double cut).
- **Flash writes crashing midway.** While the chip erases or writes, it can't run code from flash. `make check` now proves that the driver's inner routines, and everything they call down to `sleep_us`, are in RAM.
- **RAM.** Our variables end at `0x80B4FC`, leaving about 2.8 KB of stack. The restore keeps its buffers outside the stack and goes under 100 bytes deep.

If the restore stops on a check, which is plausible because the KW18's flash layout is unknown, the watch isn't lost as long as Bluetooth works. The flash can still be read, and a rescue image sent.

Outside that window:
- **The stock update code refuses safely.** It refuses an image over its size limit, a CRC mismatch or a gap, erases the partial copy and restarts with the stock firmware. On a timeout (30 s by default, from the start packet) the KW18 stays on its update screen instead, still on the stock firmware; **End a stuck update** gets it out.
- **A bonded phone would try to encrypt the link,** which the dumper can't do. The app refuses to send while Android has the watch paired in its Bluetooth settings.

### Send-day checklist
1. Build and check: `make check`, `make test`, `python test/test_pack.py _build/dumper.bin`.
2. `python pack.py _build/dumper.bin _build/kw18-dumper.bin`. The identity stays blank; the app fills it in. Then `DUMPER_IMAGE=<that file> gradlew :protocol:test`, which must print "DUMPER_IMAGE accepted".
3. Copy `kw18-dumper.bin` to the phone. It's git-ignored and never goes in the repo.
4. Watch on its charger if possible, battery ≥ 20 % (the app's minimum since build-53, as in the vendor app), close to the phone. No other app connected; the vendor app closed.
5. RetroWatch → Settings → Watch firmware → choose the file. Every check must show ✓. Send.
6. The app first waits for the link to settle on the watch's slow setting (build-52+). If the transfer then stops, the watch stays on its update screen with the stock firmware: reconnect and use **End a stuck update**. If every packet arrives, the watch restarts. Expect the dumper: screen dark, the app reports "our dumper", restore "stock firmware restored".
7. **Read the flash** and save a copy off the phone. Then the probes: chip IDs, pins with the buttons pressed, I²C on the SDA/SCL pads.
8. **Back to stock.** The watch should come back as itself, version 2806.

Built 2026-12-14: `kw18-dumper.bin`, 51,476 bytes, 3,218 packets, SHA-256 `8780a269…47c21a` (the earlier `3a616c22…` file had byte 7 = 0 and is refused by the watch; delete it).
