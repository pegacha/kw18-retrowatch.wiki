# Tools and setup

Back to [[K18 Overview|Home]]

## Installed
| Tool | Where |
|---|---|
| Ghidra 12.1.4 | `K18\ghidra_12.1.4_PUBLIC` (not in git) |
| JDK 21 (Temurin) | `C:\Program Files\Eclipse Adoptium\jdk-21.0.13.10002-hotspot` |
| jadx 1.5.7 | `K18\tools\jadx\bin\jadx-gui.bat` (not in git) |
| adb (platform-tools 37) | winget, on PATH in new shells |
| Python 3.14 + venv with `bleak` | `K18\.venv` |
| git | system |
| BT dongle | on this PC, used by k18tool |
| Android SDK | `C:\Users\Pegacha\Android\Sdk`: cmdline-tools, platform-tools 37, build-tools 37.0.0, platforms 36 / 37.0 / 37.1. Licenses accepted 2026-12-12 |
| Gradle 9.9.4 | `K18\tools\gradle` (only used to generate the wrapper; not in git) |

## Still to get
- Android Studio, optional (`winget install Google.AndroidStudio`). Point it at the SDK above
- Telink TC32 toolchain + B85m BLE SDK, for the firmware phase
- Hardware for SWS: see [[Firmware Backup]]
- Phone: **nRF Connect** (already have). Enable *Bluetooth HCI snoop log* in Developer options for sniffing

## k18tool (PC test console)
Talks to the watch over the PC's Bluetooth. Code is in `K18\tools\k18tool\`:
- `protocol.py`: UUIDs, opcodes, packet builders and reply decoding (no Bluetooth code)
- `watch.py`: BLE connection (bleak)
- `cli.py`: interactive console

Run from `K18\tools`:
```powershell
..\.venv\Scripts\python -m k18tool
```
Add the address (e.g. `A5:48:E3:96:D5:3F`) to skip scanning. Disconnect nRF Connect / the phone first: the watch takes only one connection.

Commands: `info`, `battery`, `time`, `find on|off`, `hours 12|24`, `notify <type> <text>`, `activity`, `raw <hex>`, `help`, `quit`.
OTA is intentionally not exposed.
