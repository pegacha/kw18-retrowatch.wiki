# Firmware backup

Back to [[KW18 Overview|Home]]

> [!important] Back up the stock firmware before ANY firmware write. It exists nowhere else (see [[Vendor App (AdorHealth)]]).

## Online sources checked (2026-12-12, again 2026-12-13): all dead ends
| Source | Result |
|---|---|
| AdorHealth APK | No firmware bundled (every asset scanned for the Telink `KNLT` header) |
| Adorone server | The app would request `get_firmware_info?type=6172` (= 2806/100 + 24·256) then `download_firmware?url=…`. The host `112.74.73.109` times out on 80/443 from PT, US, EU, RU, HK, JP and SG (check-host.net). **Dead, not geo-blocked.** Retried 2026-12-13: DNS still gives `112.74.73.109` (Alibaba Cloud, Shenzhen); ports 80, 443, 8080, 8443, 8000, 8888, 21 and 22 all time out; 40 check-host nodes in 26 countries fail; and 5 probes inside mainland China (Globalping: Beijing, Shenzhen on Alibaba's own network, Wuhan, Chengdu, Shanghai) time out too, so it isn't a firewall on China's side either |
| Other Adorone hosts | The app knows only `www.adorone.cn`. `adorone.com` is an unrelated shop. `api.` and `ota.adorone.cn` don't exist. Adorone publishes no other app, and AdorHealth 2.0.60 (Dec 2024) is still the latest, so no newer build points elsewhere (checked 2026-12-13) |
| Wayback Machine | Only the old company site, privacy pages and a few 2019 images under `/uploads/` (291 captures of `*.adorone.cn`, rechecked 2026-12-13). No API responses or firmware |
| FunDo Pro 1.8.15 (`com.kct.fundo.btnotification`) | Has a "KW18" model, but it's a **different watch** (MediaTek MT2502C, board R02S_K89, firmware updates off). FunDo supports no Telink chips at all |
| FitCloudPro 2.6.6 (`com.topstep.fitcloudpro`, live) | Named by one seller of a look-alike "KW18". No code for our `0x56FF` service or Telink OTA; supports Realtek and Nordic watches only. Its firmware can't be ours (checked 2026-12-13) |
| AdoreMe (Adorone's second app, iPhone only) | Removed from the App Store (404 in every region tried, 2026-12-13) |
| Adorone support | Not tried: could email service@adorone.com and ask for firmware type 6172 / version 2806 |

Even if a vendor file turned up, it would be the *latest* release for type 6172, not necessarily our 2806. Only a chip dump is a true backup.

## Why we can't just download it over BLE
- The stock firmware has no "read flash" command in its protocol ([[BLE Protocol]]).
- Telink OTA can only write, not read.

## Plan A: SWS pin (recommended)
Telink chips have a single-wire debug interface (**SWS**) that can read and write the whole flash.
1. Open the watch and find the pads: **SWS, GND, VCC 3.3 V** (RST helps).
   On our board SWS (chip **pin 1**, PC7) has a pad on the **back of the board, labelled `SWS`**. VDD and ground have pads too.
2. Wire a programmer to SWS.
   - **Our own: an M5StickS3** running [swsdump](https://github.com/pegacha/kw18-retrowatch/tree/main/tools/swsdump) (written 2026-12-14, **not yet tested on the watch**). Two wires: StickS3 G1 (Hat header pin 7) → SWS (chip pin 1), and GND. A series resistor and the reset wire (G10 → pin 26) are optional. A ready-built image flashes from the browser (esptool-js) at 0x0. `tools/swsdump/swsdump.py COM5 dump.bin` reads all 512 KB. It only reads: no flash erase or write command exists in it.
   - **First try (2026-12-14): no reply.** Wiring checked (continuity to pin 1), watch fully working. But the SWS line sat at 0 V the whole time, even against the StickS3's pull-up: 0 changes in 3 s of listening, and 0 of 6,667 ID reads got any edge back. Earlier runs showed a few high spells, also without replies. Likely causes, untested:
     - the stock firmware turns PC7 into an ordinary pin driven low, so SWS only works for a moment after power-on;
     - something on the board holds that net low (the 0 Ω resistor suggests the pin has another job).
   - **Cause found (2026-12-17):** the wire was on the wrong pad. The pad by the right-hand screw is ground. The real SWS pad is on the back of the board, labelled `SWS`, and the chip answers through it.
   - **Next time:** measure the SWS pad to GND with the StickS3 unplugged (3.3 V = normal SWS idle, 0 V = held low). Wire **RESETB (pin 26) to G10**, so the StickS3 resets the chip and halts it within microseconds, before the firmware can take the pin over. A logic analyzer on the pad during a watch reboot would show how long SWS stays alive.
   - If that doesn't work, the route **proven on the TLSR8232** is the [FitPro LT715 project](https://github.com/e-labInnovations/FitPro-LT715-TLSR8232)'s:
   - A **Blue Pill (STM32F103C8)** flashed with pvvx's USB2Swire firmware, and their `tlsr82-debugger-client.py` (`dump_flash`, `get_soc_id`, which should read 0x5316).
   - Wiring: Blue Pill A7 through 1 kΩ, and A6 directly, to SWS; GND to GND; 3V3 to 3V3 only if the watch isn't on its battery.
   - Their 24-pin chip has no reset pin, so they power the watch and run the client at once. Ours is the 32-pin chip with **RESETB on pin 26**: wiring it to the programmer lets it hold the chip in reset while SWS takes over.
   - Read the whole **512 KB (0x00000–0x80000)**, not just the 0x7D000 their client reads by default.

   Other tools, none tested on the 8232:
   - **pvvx's TLSRPGM** (`TlsrPgm.py`): a TB-03F/TB-04 module (TLSR8253) flashed as the programmer, driven by a USB-UART adapter. Tested on TLSR8208, 825x, 8266 and 8269; its firmware claims "all types of TLSR82xx" over SWS. `rf 0 0x80000 dump.bin` reads 512 KB in about 13 s. The `-u` option switches to 2-byte SWire addresses (needed on 826x; the 8232 may need it too).
   - **pvvx's TlsrComSwireWriter**: a USB-UART adapter alone (no FTDI, no LED on RX). Only for 825x/826x, so less likely to work.
   - **Telink's own Burning EVK** with its BDT software: the official tool, supports every Telink chip. The safe fallback if the hobby tools can't talk to the 8232.
3. Read the full flash **twice**, and check that both dumps hash the same.
4. Save it to `backup\` **and** a second place off this PC. The dump is the vendor's firmware, so it stays out of the public repo (`backup/` and `*.bin` are git-ignored).

The same setup is our **unbrick/recovery path** for custom firmware.
- **Writing (2026-12-17):** swsdump's StickS3 firmware (version 5) can erase sectors and program pages. `tools/swsdump/flash.ps1` (one line in PowerShell) puts RetroWatch back on a watch stuck on a RetroWatch that can't take updates.
  - It writes the original dump with RetroWatch in the second bank, as a stock-firmware install would leave it.
  - The write order keeps an image bootable throughout.
  - See [[Log]] for 2026-12-17 (evening) and the tool's README. Not yet run on the watch.

**Shopping list:** a Blue Pill (STM32F103C8) plus an ST-Link to flash it (the proven route), or a 3.3 V USB-UART adapter and a TB-03F/TB-04 module for TLSRPGM; a few resistors, thin wire / pogo pins, maybe a fine soldering iron tip.

## Plan B: BLE-only "dumper" (built 2026-12-14, not yet run on hardware)
Plan A is stuck (the SWS line is held low), so this is now the main route. Nothing has been sent to the watch.

**Built:** `firmware/dumper/` in the repo. Full write-up: [[Dumper Firmware]]; commands in [[BLE Protocol]].
- Restores the stock firmware first (backup copy in its own image, flag byte written last, then retires itself), then serves the flash over the watch's own `0x56FF` channel (new opcodes `60`–`69`).
- Probes: pin snapshot, pin watch (buttons), open-drain I²C scan and register reads, analog registers, flash/chip IDs. Never drives a pin high, never touches PC7 (SWS).
- Stuck (restore failed and stock can't boot): the Telink update service takes a new image into the stock bank. Otherwise it ignores writes.
- Answers `0C` as an older KW18 (version 1); `pack.py` can fill in the real address and stock `0C` reply so the vendor app would offer its update.
- Display stays dark while it runs (no pins known yet).
- Tests: `make test` runs `restore.c` against simulated NOR flash with every single and double power cut (11,049 runs, all pass; deliberately broken variants are caught). `make check` lists every flash writer in the image. `test_pack.py` checks the packed image against a model of the stock update code.
- Toolchain: Telink `tc32_gcc_v2.0` (hash pinned by the LT715 project), run in WSL; SDK from the LT715 repo. Neither is in our repo.

**Before it touches the KW18:** the phone side in RetroWatch (battery/charger gate, send, receive, verify), and a rehearsal on a spare TLSR8232 device.

**How the chip boots (Telink 8232 SDK, `telink_hawk_ble_sdk_v1.3.1`)**
- Every image carries the magic `KNLT` at offset 8 (`.word 0x544c4e4b` in the startup code). The byte at +8, `0x4B`, is the **boot flag**.
- The boot ROM checks bank 0 (`0x00000`) first, then the second bank. The SDK default for the second bank is `0x20000` (`ota_program_bootAddr`); `FW_MAX_SIZE` is 256 KB. The running bank is remapped to address 0, so one image runs from either bank.
- OTA writes the new image to the bank that isn't running. When it ends with a good CRC, the stock code writes `0x4B` to the new bank's flag and **zeroes the old bank's flag**, then reboots. Flash bits only go 1 → 0, so setting a flag back to `0x4B` means erasing that 4 KB sector.
- From the vendor app (`OtaPacketParser`, `CommandManager.sendOtaLastCommand`): the old Telink flow, `[index, 16 bytes, CRC16]` packets, then `02 FF` + last index. No vendor command before it and no authentication.
- Not confirmed for the KW18: the second bank's address and size limit, and whether its stock OTA code is the SDK's. The FitPro LT715 (same chip) has a second 36 KB app at `0x20000` that may be an updater; the KW18 may differ.

**Why "just mark the dumper bad" isn't enough on its own.** After OTA the stock flag is already zeroed. Marking the dumper bad too would leave no valid bank: a brick.

**Safe order (the dumper's main(), before any Bluetooth code)**
1. Find the stock bank: the one that isn't running, with a zeroed flag.
2. Copy its first 4 KB sector to RAM (16 KB SRAM, so it fits).
3. Erase that sector and write it back **with byte +8 left at 0xFF**. Verify all 4 KB.
4. Write `0x4B` to byte +8 last: a single 1 → 0 write.
   - A power cut before step 4 leaves the stock flag invalid, so the ROM boots the dumper again and it retries.
   - After step 4 the ROM finds bank 0's flag first, so **every reboot goes to stock**. That's the "known good" fallback.
5. Zero the dumper's own flag (a single 1 → 0 write), so it never boots again.
6. Only then start Bluetooth and stream the flash. If the dumper crashes or hangs, the watchdog reboots into stock, and we just send the dumper again.

Restoring before dumping means steps 1–5 must be tiny and certain. If the dumper image doesn't start at all, we're stuck in it: the remaining risk. The step-3 write is the only window where a fault matters, and the ROM falls back to the dumper there.

Unverified hope: if neither bank is valid, the ROM may sit idle with SWS working, since the stock firmware wouldn't be running to hold the pin low.

**Before sending anything**
- Disassemble the SDK's OTA-end code in `liblt_5316.a` to confirm which flag bytes it writes.
- Build the dumper with the 8232 SDK (TC32 toolchain), its image checked with `tl_check_fw2`.
- Rehearse on a cheap TLSR8232 device (M6-style band or LT715 watch) first.
- Get explicit approval before the OTA.
