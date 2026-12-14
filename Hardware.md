# Hardware

Back to [[KW18 Overview|Home]]

## Identity
| | |
|---|---|
| Name on box / watch | KW18 |
| BLE advertised name | **KW18** |
| MAC | unique to each watch (stand-in used in these notes: `AA:BB:CC:11:22:33`) |
| Board marking | **KW28**, printed inside the case. The board is probably shared with (or carried over from) a KW28 model |
| Chip | **Telink TLSR8232**, read off the chip on 2026-12-14. Markings: `TLSR8232` / `ZTC2215` / `DS1792` (the last two look like lot and date codes). 32-bit TC32 core, 16 KB SRAM, BLE 5.0 |
| Flash | internal, **128 KB or 512 KB** depending on the part: TLSR8232F128 comes only as QFN24 (4×4 mm), F512 as QFN24 or QFN32 (5×5 mm). The dump will settle it |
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

## Why Telink matters
- The OTA protocol is the stock Telink one with **no authentication**, so custom firmware can go on over BLE.
- Telink publishes a dedicated **8232 BLE SDK** (v1.3.0 plus a patch), an 8232 Driver SDK (v1.2.0), the "8232 BLE SDK Developer Handbook" (AN_19112700-E) and the TC32 toolchain. Dev board: TLSR8232DK32D.
- The 8232 is its own series (TLSR823x), **not** the TLSR825x/B85m family that pvvx's Xiaomi-sensor firmwares use. Less hobbyist code applies directly, though the tools and the TC32 instruction set are shared.
- The debug interface is **SWS** (single wire), not SWD. A cheap USB-UART adapter plus a resistor can read and write flash → [[Firmware Backup]]

## To do when opening the watch
- [x] Read the chip markings: TLSR8232; the board is marked KW28 (2026-12-14)
- [ ] Photograph the PCB: chip package (24 or 32 pins), any external flash, battery spec
- [ ] Find the test pads: **SWS**, GND, VCC (3.3 V), RST, and maybe UART TX/RX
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
