# Hardware

Back to [[KW18 Overview|Home]]

## Identity
| | |
|---|---|
| Name on box / watch | KW18 |
| BLE advertised name | **KW18** |
| MAC | unique to each watch (stand-in used in these notes: `AA:BB:CC:11:22:33`) |
| Board marking | **KW28**, printed inside the case. The board is probably shared with (or carried over from) a KW28 model |
| Chip | **Telink TLSR8232F512ET32** (32 pins, QFN 5×5 mm), read off the chip on 2026-12-14. Markings: `TLSR8232` / `ZTC2215` / `DS1792` (the last two look like lot and date codes). 32-bit TC32 core, 16 KB SRAM, BLE 5.0 |
| Flash | **512 KB** internal (the 32-pin package only comes as F512) |
| Stock firmware version | **2806 (0x0AF6)**, band type **24**, BLE type 1, screen size 1 (from opcode `0C`) |
| PnP ID (0x2A50) | `02 AC05 A812 0100`: USB vendor **0x05AC (Apple)**, product 0x12A8. Spoofed, which is common for cheap HID shutter gadgets |
| GAP preferred conn. params | interval 0x0C–0x10 (15–20 ms), latency 4, timeout 2 s |

## GATT services (nRF Connect, 2026-12-12)
| UUID | What |
|---|---|
| `0x1800` / `0x1801` | Generic Access / Attribute |
| `0x180A` | Device Information |
| `0x1812` | HID (used as a camera shutter / media keys) |
| `0x180F` | Battery: `0x2A19` read/notify, works ✅ (read 41%) |
| `0x56FF` | **Vendor command channel**: write `0x33F3`, notify `0x33F4` → [[BLE Protocol]] |
| `00010203-0405-0607-0809-0a0b0c0d1912` | **Telink OTA** (write char `…0d2b12`) |

## Test points on the board (2026-12-14)
Easy-to-reach pads labelled **5V**, **-5V**, **VDD**, **SDA**, **SCL**, plus one unlabelled pad that traces to **chip pin 21**.
- 5V / -5V are most likely the charger input and its ground (the back contacts). Not measured yet. **Don't feed 5 V into VDD.**
- VDD should be the 3.3 V rail (the chip runs on 1.8–3.6 V).
- SDA / SCL: an I2C bus, most likely to the accelerometer.
- SWS is **pin 1 (PC7)**. It has no labelled pad, but its trace runs through a **0 Ω resistor** with a good solder pad; continuity to pin 1 checked (2026-12-14).
- Pad locations (photo, 2026-12-14): the **SWS pad** is at the top edge by the right-hand screw, next to the 0 Ω resistor and a flex cable (not shorted to it). **GND** is bottom left, labelled `GND` beside the battery leads. `5V+`, `5V-` and `VDD` are labelled in the middle of the board.
- Battery: 3.7 V Li-Po, label ending `401425`, dated 2022-11. Display flex printed `FPC_V1.3`, `2021.12.16`.
- Pin 21 isn't SWS. Our chip has 32 pins, so pin 21 is **PB7**: GPIO, I2C master data, or the 32 kHz crystal input. Pin 20 (PB6) is its I2C clock partner.
- The 32-pin chip has a real reset pin, **RESETB (pin 26)**.

## Pins read by the dumper (2026-12-16)
Read on the watch with the dumper's pin snapshot and pin watch, while the user pressed the button and touched the screen.

| Pin | Chip pin | Idle | Seen | Meaning |
|---|---|---|---|---|
| **PC7** | 1 (SWS) | high | **low while pressed** | **the physical button**, active low; the pin stays in SWS mode |
| **PC2** | 28 | low | **high while touched** | **the "touch" input**, active high (a touch chip's output) |
| **PB2** | 16 | high | **low while the charger contact was touched** | most likely **charger detect**, active low |
| PA2, PA5 | 4, 11 | low | no change | unknown |
| PC1, PC3, PC5 | 27, 29, 31 | low | no change | unknown |
| everything else | | high | no change | |

- In GPIO mode: all of port A and port B, and PC0, PC1, PC6. PC2–PC5 and PC7 are in their other function, and still readable.
- **The button shares the SWS pin.** Pressing it pulls SWS to ground, so the button must stay untouched during SWS work. Its contact is also another place to reach SWS.
- Flash `0x134051` (maker 0x51, 512 KB), chip ID `0x5316`.

## TLSR8232 pins (datasheet DS-TLSR8232-E6, v0.8.5)
![TLSR8232F512ET32 pinout, top view, with reset, SWS, ground and supplies marked](attachments/TLSR8232-QFN32-pinout.svg)

Redrawn from the datasheet by `tools/draw_pinout.py`. The KW18 has this 32-pin package.

**Resetting a stuck watch:** RESETB (pin 26) restarts the chip when it's held low, so briefly connecting it to ground (pin 8, the centre pad or any ground pad) is a clean reset. Shorting VDD to GND also worked once (2026-12-14), but it puts the battery across the short and relies on its protection cutting off. Pin 26 is on the top side of the package, between ANT (25) and PC1 (27). It still has to be found on the KW28 board: a pad, via or trace reachable from the chip.

| | QFN24 (4×4 mm, F128 or F512) | QFN32 (5×5 mm, F512) |
|---|---|---|
| SWS (PC7) | 1 | 1 |
| RESETB | none | 26 |
| VDD3 (3.3 V) | 5 | 7 |
| Ground | 6 (DVSS) and the centre pad | 8 (DVSS) and the centre pad |
| Pin 21 | PC2 (SPI CS / GPIO) | PB7 (I2C data / GPIO / 32 kHz crystal in) |
| 24 MHz crystal | 16, 17 | 22, 23 |

SWS doesn't work while the chip is in deep sleep or suspend.

## Same chip, different watch: FitPro LT715
The [FitPro LT715 project](https://github.com/e-labInnovations/FitPro-LT715-TLSR8232) reverse-engineered a TLSR8232 (24-pin) watch end to end. Their findings carry over:
- Flash dumped over SWS with a **Blue Pill (STM32F103C8)** running pvvx's USB2Swire firmware and their own `tlsr82-debugger-client.py`. The SoC ID reads **0x5316**.
- Their 24-pin chip has no reset pin, so they power the watch and run the client straight away. Ours has RESETB (pin 26), which makes this easier. Their image fills 0x7D000 bytes.
- Their pin map is for the 24-pin package, so only the pin *names* (PC3, PA5…) can be compared with ours, not the numbers.
- Builds use `telink_hawk_ble_sdk_v1.3.1` with TC32 GCC 4.5.1, packaged as a Docker image.
- Ghidra 12 ships a `Telink_TC32` processor module. Load the dump at base 0x0. TC32 isn't Thumb.
- Their board: ST7735 128×128 TFT on SPI, touch key, vibration motor, battery on an ADC through a ÷4 divider. Ours has a different display, so the pins will differ.

## Why Telink matters
- The OTA protocol is the stock Telink one with **no authentication**, so custom firmware can go on over BLE.
- Telink publishes a dedicated **8232 BLE SDK** (v1.3.0 plus a patch), an 8232 Driver SDK (v1.2.0), the "8232 BLE SDK Developer Handbook" (AN_19112700-E) and the TC32 toolchain. Dev board: TLSR8232DK32D.
- The 8232 is its own series (TLSR823x), **not** the TLSR825x/B85m family that pvvx's Xiaomi-sensor firmwares use. Less hobbyist code applies directly, though the tools and the TC32 instruction set are shared.
- The debug interface is **SWS** (single wire), not SWD. A cheap USB-UART adapter plus a resistor can read and write flash → [[Firmware Backup]]

## To do when opening the watch
- [x] Read the chip markings: TLSR8232; the board is marked KW28 (2026-12-14)
- [ ] Photograph the PCB: chip package (24 or 32 pins), any external flash, battery spec
- [x] Find the test pads: 5V, -5V, VDD, SDA, SCL, pin 21. No SWS pad
- [x] Count the chip's pins: 32 (8 per side)
- [ ] Find pin 1 (the dot) and a via or trace from it for SWS
- [ ] Measure 5V / -5V / VDD with a multimeter
- [ ] Identify the display (segment LCD? driver chip?), buttons, vibration motor, sensors

## Listings and other apps (checked 2026-12-13)
"KW18" is used by several unrelated watches. The **KingWear KW18** is round, MediaTek, with SIM/phone support; it pairs with FunDo Wear or LinkTo Health. That is not ours. Only listings whose photos show our "Full metal body" case count:

| Seller / listing | App named | Notes |
|---|---|---|
| Our watch | AdorHealth (`com.adorone`) | Telink, 0x56FF protocol, server dead |
| Newegg (brand ZOSKVEE, seller WNYStore), "KW18 IP67 0.96 inch Steel Watchband" | none | 0.96" 80×160, 160 mAh, magnetic charging, BT 4.1. Black, silver and gold |
| Shenzhen Runton Technology (made-in-china.com), two KW18 listings | none ("Weather: Need App") | Same specs; zinc-alloy case, steel back. Runton sells headsets, power banks, tablets and more, so it's an exporter, not the maker |
| Noon UAE/KSA, brand **AROAQ** "KW18 Men Smart Watches" | **"App: fit cloud pro"** (FitCloudPro) | Same case and faces in photos, but lists BT 5.0, 170 mAh, "only single button, no touch". Noon also files AROAQ under "Wearfit Pro". **A different board in the same case**: FitCloudPro 2.6.6 has no code for our `0x56FF` service or Telink OTA, only Realtek and Nordic (checked 2026-12-13) |
| bol.com manual for an unnamed AdorHealth watch | AdorHealth | A different model (music control, mindfulness), same app |

The case back carries only generic text (no model, no FCC ID). The maker is still unknown.

**Other watches on AdorHealth.** The app recognises a watch by the first three bytes of its Bluetooth address. Ours is code **I2G**; **I2F** is a sibling shown with the same "kw18" picture. About 45 models in all: A5, I1S, I2, Q1, Q7, Q7S, Z80, Z13, BY1S, HR30, H30, H3, Longfen V5/V5T/V5+, Mi4/Mi5, Zhimi D20, MTB025T/030/033/036/043/048, T31, M1, M6, SL11, HT5, S5, ZM06/06L/06P/07/08/08L/09P/12, T10, T20, SW200, L17, L18, W-SP, Ares 3, FT807HR. Rebrands found: **Valore VHA-21** and **DAS 4 SP01**, whose manuals name only AdorHealth (firmware updates "through the mobile APP"). Adorone also had an iPhone-only app, **AdoreMe**, now removed from the App Store.
