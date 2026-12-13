# Hardware

Back to [[KW18 Overview|Home]]

## Identity
| | |
|---|---|
| Name on box / watch | KW18 |
| BLE advertised name | **KW18** |
| MAC | unique to each watch (stand-in used in these notes: `AA:BB:CC:11:22:33`) |
| Chip | **Telink TLSR82xx** (likely TLSR8251/8253/8258), identified from the OTA service UUID |
| Flash | unknown, probably 512 KB internal. Confirm when opened |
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
- Telink publishes its BLE SDKs (B85m single-connection SDK, TC32 toolchain). There's a large hobbyist scene around them (pvvx's custom firmwares for Xiaomi sensors).
- The debug interface is **SWS** (single wire), not SWD. A cheap USB-UART adapter plus a resistor can read and write flash → [[Firmware Backup]]

## To do when opening the watch
- [ ] Photograph the PCB: chip markings, any external flash, battery spec
- [ ] Find the test pads: **SWS**, GND, VCC (3.3 V), RST, and maybe UART TX/RX
- [ ] Identify the display (segment LCD? driver chip?), buttons, vibration motor, sensors

## Listings and other apps (checked 2026-12-13)
"KW18" is used by several unrelated watches. The **KingWear KW18** is round, MediaTek, with SIM/phone support; it pairs with FunDo Wear or LinkTo Health. That is not ours. Only listings whose photos show our "Full metal body" case count:

| Seller / listing | App named | Notes |
|---|---|---|
| Our watch | AdorHealth (`com.adorone`) | Telink, 0x56FF protocol, server dead |
| Newegg (brand ZOSKVEE, seller WNYStore), "KW18 IP67 0.96 inch Steel Watchband" | none | 0.96" 80×160, 160 mAh, magnetic charging, BT 4.1. Black, silver and gold |
| Shenzhen Runton Technology (made-in-china.com), two KW18 listings | none ("Weather: Need App") | Same specs; zinc-alloy case, steel back. Runton sells headsets, power banks, tablets and more, so it's an exporter, not the maker |
| Noon UAE/KSA, brand **AROAQ** "KW18 Men Smart Watches" | **"App: fit cloud pro"** (FitCloudPro) | Same case and faces in photos, but lists BT 5.0, 170 mAh, "only single button, no touch". Noon also files AROAQ under "Wearfit Pro". Could be a different board in the same case |
| bol.com manual for an unnamed AdorHealth watch | AdorHealth | A different model (music control, mindfulness), same app |

The case back carries only generic text (no model, no FCC ID). The maker is still unknown.
