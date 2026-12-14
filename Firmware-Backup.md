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
   On our board there's **no SWS pad**: SWS is chip **pin 1**, so solder a thin wire to it or to a via traced from it. VDD and ground have pads.
2. Wire a programmer to SWS.
   - **Our own: an M5StickS3** running [swsdump](https://github.com/pegacha/kw18-retrowatch/tree/main/tools/swsdump) (written 2026-12-14, **not yet tested on the watch**). Two wires: StickS3 G1 (Hat header pin 7) → SWS (chip pin 1), and GND. A series resistor and the reset wire (G10 → pin 26) are optional. A ready-built image flashes from the browser (esptool-js) at 0x0. `tools/swsdump/swsdump.py COM5 dump.bin` reads all 512 KB. It only reads: no flash erase or write command exists in it.
   - **First try (2026-12-14): no reply.** Wiring checked (continuity to pin 1), watch fully working. But the SWS line sat at 0 V the whole time, even against the StickS3's pull-up: 0 changes in 3 s of listening, and 0 of 6,667 ID reads got any edge back. Earlier runs showed a few high spells, also without replies. Likely causes, untested:
     - the stock firmware turns PC7 into an ordinary pin driven low, so SWS only works for a moment after power-on;
     - something on the board holds that net low (the 0 Ω resistor suggests the pin has another job).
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

**Shopping list:** a Blue Pill (STM32F103C8) plus an ST-Link to flash it (the proven route), or a 3.3 V USB-UART adapter and a TB-03F/TB-04 module for TLSRPGM; a few resistors, thin wire / pogo pins, maybe a fine soldering iron tip.

## Plan B: BLE-only "dumper" (risky)
Telink OTA writes the new image to the *other* flash bank, so the old firmware usually survives there.
A tiny custom image sent by OTA could read that bank back over BLE.
- Risk: if the dumper doesn't boot, the watch is bricked until we have SWS anyway.
- Only worth trying once Plan A's recovery path works, which makes Plan B mostly pointless.
