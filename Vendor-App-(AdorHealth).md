# Vendor app: AdorHealth

Back to [[K18 Overview|Home]]

|                  |                                                                    |
| ---------------- | ------------------------------------------------------------------ |
| Package          | `com.adorone`                                                      |
| Developer        | Adorone Co., Limited (Shenzhen)                                    |
| Version analysed | **2.0.60** (APKPure). Mirrors also list 2.0.50                     |
| Signer           | `CN=adorone`, cert from 2017-12-05, SHA-256 `7F:5E:02:CB:…:5F:5F`  |
| APK SHA-256      | `7C3DC55AB12D40662D990EA25D45CC1158651A616D0AF58C9CC2F6CC447CEFD5` |
| Size             | 214 MB (mostly AMap map SDK native libs)                           |
| Local copy       | `K18\vendor_apk\AdorHealth_2.0.60.apk` (not in git)                |
| Decompiled       | `K18\decompiled\adorhealth_2.0.60` (jadx 1.5.7, not in git)        |

## Key classes (`sources/com/adorone/…`)
| File | What's in it |
|---|---|
| `ble/BleService.java` | GATT UUIDs, connect/notify, write queue, OTA streaming |
| `ble/CommPacketParser.java` | splitting long commands into 20-byte packets |
| `ble/OtaPacketParser.java` | Telink OTA packets + CRC16 |
| `manager/CommandManager.java` | **every command the app can send** |
| `AppApplication.java` → `handleDatas()` | **decoding of every reply** |
| `service/SaveDataIntentService` | activity / sleep / HR record parsing (not yet read) |
| `ui/device/FirmwareUpdateActivity.java` | firmware update flow |
| `network/ApiService.java` | server API (`get_firmware_info?type=N`, login…) |

## Server (dead)
- Base URL: `http://www.adorone.cn/AdorHealth2/public/index.php/`. DNS still resolves (`112.74.73.109`), but ports 80 and 443 refuse connections.
- Firmware came from `get_firmware_info?type=<band type>` → `download_firmware?url=…`.
- **No firmware is bundled in the APK** (every asset was scanned for the Telink `KNLT` header). Nothing is archived on the Wayback Machine.
- So the only copy of the stock firmware is on the watch → [[Firmware Backup]]

## Also in the app
- Weather comes from AMap / tianqiapi / Yahoo, and the app forwards it to the watch (`sendLiveWeatherCommand`).
- Notifications are captured by an AccessibilityService and forwarded as opcode `0x12`.
