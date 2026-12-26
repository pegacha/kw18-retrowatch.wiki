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
- SWS is **pin 1 (PC7)**, the button. It has its own pad on the **back of the board, labelled `SWS`** (confirmed 2026-12-17: the StickS3 talks to the chip through it).
- The pad at the top edge by the right-hand screw, next to the 0 Ω resistor, is **not SWS**: it reads shorted to ground whether or not the button is pressed (2026-12-17). The 2026-12-14 continuity check to pin 1 was wrong, and that pad is why the first SWS tries saw a flat 0 V.
- Pad locations (photo, 2026-12-14): **GND** is bottom left, labelled `GND` beside the battery leads. `5V+`, `5V-` and `VDD` are labelled in the middle of the board.
- Battery: 3.7 V Li-Po, label ending `401425`, dated 2022-11. Display flex printed `FPC_V1.3`, `2021.12.16`.
- Pin 21 isn't SWS. Our chip has 32 pins, so pin 21 is **PB7**: GPIO, I2C master data, or the 32 kHz crystal input. Pin 20 (PB6) is its I2C clock partner.
- The 32-pin chip has a real reset pin, **RESETB (pin 26)**.

## Pins read by the dumper (2026-12-16)
Read on the watch with the dumper's pin snapshot and pin watch, while the user pressed the button and touched the screen.

| Pin | Chip pin | Idle | Seen | Meaning |
|---|---|---|---|---|
| **PC7** | 1 (SWS) | high | **low while pressed** | **the physical button**, active low; the pin stays in SWS mode |
| **PC2** | 28 | low | **high while touched** | **the "touch" input**, active high (a touch chip's output) |
| **PB2** | 16 | high | **low while the charger contact was touched** | **charger detect, high on the charger** (2026-12-20: RetroWatch's pin report `64` read PB2 high with the watch on its charger; the touched contact was a different thing) |
| PA2, PA5 | 4, 11 | low | no change | unknown |
| PC1, PC3, PC5 | 27, 29, 31 | low | no change | unknown |
| everything else | | high | no change | |

- In GPIO mode: all of port A and port B, and PC0, PC1, PC6. PC2–PC5 and PC7 are in their other function, and still readable.
- **The button shares the SWS pin.** Pressing it pulls SWS to ground, so the button must stay untouched during SWS work. Its contact is also another place to reach SWS.
- Flash `0x134051` (maker 0x51, 512 KB), chip ID `0x5316`.

## Display (from the stock firmware, 2026-12-16)
Read from the disassembled stock firmware 2806 (`tc32-elf-objdump -D -b binary -m tc32`).
- **A colour TFT driven over SPI with MIPI DCS commands** (`2A`/`2B` window, `2C` write, `11` sleep out, `29` on), 16-bit colour (`3A` = `65` or `05`). The controller is a 128 × 160 one; the stock firmware sets `36` (memory access) to `60`, `A8` or `A0`, i.e. rotated, and draws only **160 × 80** of it: the 0.96" 80 × 160 glass the listings give. Every stock face is 160 × 80.
- Pins:

| Signal | Pin | How |
|---|---|---|
| SPI data out (MOSI) | PC3 | hardware SPI master, pin group C |
| SPI data in (MISO) | PC4 | used to read the panel's ID |
| SPI clock | PC5 | |
| Chip select | **PA1** | plain GPIO, low during a transfer |
| Reset | **PA0** | the display set-up (`0x5BE8`) drives it high before anything else; confirmed 2026-12-18: 10 ms low unstuck a panel nothing else could. RetroWatch 22 pulses it at every set-up |
| Command / data | **PC6** | low = command, high = data |
| Backlight | **PA2** | off, fully on, or PWM for dimming |

- **Several panel makes are supported.** At start the firmware reads the panel's ID (command `04`) and picks one of three init tables at flash `0x19308`, `0x19418` and `0x194F0`, plus a column-offset table at `0x19574`. IDs it knows include `7C 89 F0`, `E3 85 8D`, `00 91 xx` and `00 93 07`. Two of the tables start with `FF A5` and one with `FE EF`, which looks like GalaxyCore controllers. Which panel this watch has is still to be read.
- Write routine: `0x11520` (`dc`, `byte`); transfer setup `0x116b4`; SPI setup `0x1149c`; backlight `0x5afc`.
- **Our KW18's panel is probably the stock firmware's type 9** (seen on the watch, 2026-12-17): with its table the picture is upright and fits. The colours aren't settled yet: **a chip restart doesn't reset the panel**, so the colour inversion (`21`) that the default table switched on stayed through later tests. RetroWatch 14 sends the software reset (`01`) first. **The panel answers reads** (2026-12-18): command `04` gives the ID `33 30 25 80` (type 9, as the stock firmware reads it at `0xD9F8`), `09` the display status. It doesn't answer the memory read (`2E`). **It can get stuck**: answering, set up, display on, and blank, through restarts and the software reset; a pulse on its reset line (PA0) clears it, as cutting its power does.
- **Each panel type has its own offset** for where the visible 160 × 80 starts in the controller's memory, used by the window routine `0x5F1C`: columns from the table at `0x19574` and rows from `0x19404`, both indexed by type − 1. Columns `0 1 1 0 1 1 1 1 0`, rows `24 26 26 24 26 26 26 26 24`; type 9 → column 0, row 24.

## Peripherals (from the stock firmware, 2026-12-17)
Traced in the disassembly of 2806. Pin numbers in the code are the SDK's (`0x000`/`0x100`/`0x200` + bit for ports A/B/C), often built as a byte shifted left, e.g. `0x90 << 2` = PC6. Stock GPIO helpers: `0x10d64` function select, `0x10da0` input enable, `0x116b4` write, `0x11724` output enable, `0x10e60` drive strength, `0x10f20` pull, `0x10fd4` interrupt.

| Pin | Chip pin | What | How it's driven |
|---|---|---|---|
| PA0 | 2 | display reset (confirmed) | high at start; RetroWatch 22 pulses it low 10 ms first |
| PA1 | 3 | display chip select | |
| PA2 | 4 | backlight | GPIO or PWM |
| PA3, PA4 | 5, 6 | an I²C pin group the SDK also offers; set up with pulls, nothing found on it | |
| **PA5** | 11 | **vibration motor** | on = output high with the 10 kΩ pull-up; off = low with the 100 kΩ pull-down |
| **PB1** | 15 | **battery voltage** | ADC |
| PB2 | 16 | charger detect, high on the charger (corrected 2026-12-20) | input with interrupt |
| PB3 | 17 | switched with the display (most likely) | set as an output and driven high at `0xEEF4` just before the display set-up (`0x5BE8`), low again on that function's other branch and before deep sleep (`0x1FB0`). the stock firmware sets its level from a stored setting (`0xEEF4`: high or low, then the same display set-up either way). RetroWatch leaves it alone and its display works; 18 drove it high as a guess during a blank-panel scare that turned out to be the ribbon cable, 19 leaves it alone again |
| PB5 | 19 | switched off for sleep, pulsed around ADC reads | driven low before the off/sleep wake pins are armed (`0x2CFC`), high again after; low then high inside the ADC routine (`0x3CB4`). Most likely the enable of a sensor or of a measuring divider |
| PB4 | 18 | an analog voltage | read by the same ADC routine as the battery (`0x3CB4`, called with PB1 = `0x102` and PB4 = `0x110` from the state machine at `0x21DC`). What it measures isn't known yet |
| **PB6, PB7** | 20, 21 | **accelerometer I²C** (the SCL / SDA pads) | hardware I²C master |
| **PC1** | 27 | **accelerometer INT1**, active high | a wake-up pin for sleep (pull-down, wakes on high; `0x548C`). The raise-to-wake set-up routes the movement interrupt to INT1, active high (see the accelerometer) |
| PC2 | 28 | touch key, active high | input with interrupt |
| PC3, PC5 | 29, 31 | display SPI data and clock | |
| PC4 | 30 | display SPI data in | |
| PC6 | 32 | display command/data | |
| PC7 | 1 | button and SWS, active low | |

### Accelerometer: SC7A20 (Silan), I²C address `0x18`
- On the hardware I²C master, pins PB6/PB7, clock divider 12. **I²C and SPI share the hardware**: the stock firmware's I²C write (`0x113A8`) and read (`0x1134C`) wrappers switch the pins to I²C, clear bit 7 of `reg_spi_sp`, run the transfer and hand the pins back, every time.
- `WHO_AM_I` (`0x0F`) reads `0x11`.
- Set-up (`0x4FFC`), after a reboot write `24 = 80`: `2E=00, 38=00, 20=47` (50 Hz, all axes), `21=00, 22=00, 23=98` (block update, high resolution, ±4 g), `24=40` (FIFO on), `30=00`, `2E=4F` (stream mode).
- **Raise to wake** (`0x507C`, register writes in order): `23=90` (block update, ±4 g), `24=08` (latch the INT1 interrupt), `25=00` (interrupts active high), `30=2A` (X, Y or Z high), `21=81` (high-pass filter, applied to interrupt 1), `32=04` (threshold), `33=02` (duration), `22=40` (interrupt 1 on the INT1 pin), `20=27` (10 Hz, all axes), then `30=0A` (X or Y high only). INT1 is wired to **PC1**, which wakes the chip from sleep.
- Power-down (`0x50E8`): `2E=00, 38=00, 20=00, 24=00, 22=00, 1E=05, 57=0C`.
- Samples come from the FIFO: `FIFO_SRC` (`0x2F`) gives the count, then 6 bytes per sample from `0xA8` (auto-increment). Other set-ups: `0x507C` raise-to-wake, `0x50E8` power-down.
- RetroWatch reads it every 200 ms and counts steps itself (`firmware/retrowatch/accel.c`, `pedometer.c`).

### The heart-rate sensor at I²C `0x38` (2026-12-17)
- Same bus as the accelerometer. The stock firmware talks to it through two helpers: `0xD74C` writes one register (device byte `0x70`), `0xD768` reads one or more.
- **Chip ID: register `0x0F` reads `0x73`.** The probe (`0x17E18`, run once at start-up from `0xD540`) writes `00=00, 01=F0, 02=00, 03=03, 15=F0, 16=1F, 31=03, 07=42, 08=02, 09=02, 1A=02, 3A=00, 00=13`, reads registers 0–3 back (they must be `13 F0 00 03`) and requires `0F = 73`. Then it stops the chip (`0x17CD4`: `00=00, 01=00, 3A=00`, a read, `7F=01`).
- **No markings on the package and no name anywhere in the image**, so the part is still unidentified. Searches for a PPG chip at `0x38` with ID `0x73` found nothing yet.
- What the registers do, from how they're used (`0x17738`, the measuring routine, about once a second from `0xD5B4`):
  - `00`: start (`13`) and stop (`00`); `7F = 01` after stopping, most likely power-down or reset.
  - `05`/`06`: a 16-bit setting, `0x04D0` or `0x01D8` (most likely the sample period).
  - `07`, `09`, `0A` (and `08`, `0B`–`0E`): LED drive and gain. The routine rewrites them in a loop, starts, waits, and reads the result, the shape of an LED/gain auto-calibration.
  - `16` (`3F`/`1F`/`0F`), `1A` (`0A`/`02`), `0D=91`, `0E=57`, `31`, `32`, `3A`: further set-up.
  - `30`: status (polled for "ready"); `20`: the sample, 2 or 3 bytes; `3D`: a value capped at 100 and checked against 15; `07` can be read as 4 bytes.
- The samples go to an algorithm at `0x5344`, `0x52AC`, `0x5180`, configured at start-up through `0x1766C(4, 8, 8, 3)`, `0x17704(1, 50)` and `0x17718(16, 240)`. That library makes heart rate, blood pressure and SpO₂ out of one optical signal.
- RetroWatch doesn't use the sensor yet.

### Power saving (2026-12-17)
RetroWatch never sleeps (`bls_pm_setSuspendMask(SUSPEND_DISABLE)`), so it draws far more current than the stock firmware. How the stock firmware (2806) sleeps:
- **Between Bluetooth events.** The decision is made every main-loop pass at `0x1F10`: unless a "busy" flag is set (bit 1 of the byte at `0x80B4FB`) or an update/transfer flag (`0x80A9D9` = 1) is on, it calls `bls_pm_setSuspendMask(SUSPEND_ADV | SUSPEND_CONN)` (`0x15868`, value 3) and sets the wake source to `PM_WAKEUP_CORE` (GPIO, `0x1585C`, value `0x20`). The SDK's `blt_brx_sleep` (`0x0D7C`) then suspends the chip between connection events. With the link at 62.5 ms and latency 20 (the watch's own request) it sleeps most of the time.
- **Its own work wakes it on time.** The firmware keeps a software timer list (add at `0x19A0`, run at `0x1A38`, registered as the SDK's app-wakeup callback at `0x1B84`). Before sleeping it calls `bls_pm_setAppWakeupLowPower(next timer, 1)` (`0x15948`) when the next timer is due within 3 s or 8 s, so a read of the accelerometer FIFO or a screen update isn't late.
- **Pins that wake it** (set up with the SDK's `gpio_set_wakeup`, `0x10FD4` in the image; `0x548C` arms them, `0x5530` and `0x555C` change them):
  - PC7, the button: pull-up 10 kΩ, wakes on low;
  - PC2, the touch key: pull-down 100 kΩ, wakes on high;
  - PC1, the accelerometer's INT1 (raise to wake): pull-down 100 kΩ, wakes on high;
  - PB2, the charger: its polarity is flipped each time (`0x53D8`), so the next change wakes it.
- **Deep sleep.** When bit 2 of the same flag byte is set, `0x1F10` stops Bluetooth and calls `cpu_sleep_wakeup(DEEPSLEEP_MODE, PM_WAKEUP_TIMER, …)` directly (`0x1FAC`), most likely the "off" or flat-battery state.
- **PB3 and PB5 are driven low for deep sleep** (`0x1FB0`; port B's output register `0x80058B` and output enable `0x80058A`, bits 3 and 5). See the pin table.
- **What RetroWatch needs to copy:** suspend between events when nothing is busy, the same four wake pins, an app wake-up for its own timers (the step counter's FIFO holds 0.64 s, so the accelerometer read must be scheduled; the FIFO watermark interrupt could also go out on INT1/PC1), and PB3/PB5 low when sleeping deeply.

### Vibration motor
- PA5, see the table. The stock firmware plays patterns (`0xAEC8(count, on, off)`, ticked every 40 ms by `0xAE68`): `1, 3, 22` (one 120 ms buzz), `1, 2, 18`, `1, 2, 23`, `6, 5, 55` (six 200 ms buzzes) and `10, 8, 42` (ten 320 ms buzzes, 1.68 s apart). Which one belongs to notifications, calls, alarms and "find my watch" is my reading of the code, not checked on the watch.
- RetroWatch: one 120 ms buzz for a notification, six for a call, ten for "find my watch" (`motor.c`).

### Battery
- PB1 through the ADC (SDK `adc_init`, `adc_base_init(GPIO_PB1)`; result in mV = raw × 295 / 256).
- Stock: percent from a table in raw counts: 100 % at 2250, then 10 % steps every 30 counts down to 1950. Readings are filtered as (old × 9 + new) / 10.
- A full battery settles at 2200 to 2215 raw once the charger stops, so the stock table shows it as 83 to 88 %. RetroWatch has its own table from 35 (`battery.c`).

## TLSR8232 pins (datasheet DS-TLSR8232-E6, v0.8.5)
The KW18 has the 32-pin package (TLSR8232F512ET32): see the datasheet's Figure 1-4 and Table 1-2. Pin 1 is SWS/PC7, pin 8 and the centre pad are ground, pin 26 is RESETB. `tools/draw_pinout.py` draws the pinout as an SVG.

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
- [x] Find the test pads: 5V, -5V, VDD, SDA, SCL, pin 21, and SWS on the back of the board
- [x] Count the chip's pins: 32 (8 per side)
- [x] Find SWS: the pad labelled `SWS` on the back of the board (2026-12-17)
- [ ] Measure 5V / -5V / VDD with a multimeter
- [x] Display, button, touch key, vibration motor, accelerometer: found in the stock firmware (2026-12-16/17)
- [ ] Read the markings on the sensor chip at I²C `0x38`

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
