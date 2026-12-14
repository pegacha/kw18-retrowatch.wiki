# Tools and setup

Back to [[KW18 Overview|Home]]

## Installed
| Tool | Where |
|---|---|
| Ghidra 12.1.4 | `ghidra_12.1.4_PUBLIC` (not in git) |
| JDK 21 (Temurin) | default install location |
| jadx 1.5.7 | `tools\jadx\bin\jadx-gui.bat` (not in git) |
| adb (platform-tools 37) | winget, on PATH in new shells |
| Python 3.14 + venv with `bleak` | `.venv` |
| git | system |
| BT dongle | on this PC, used by kw18tool |
| Android SDK | `%USERPROFILE%\Android\Sdk`: cmdline-tools, platform-tools 37, build-tools 37.0.0, platforms 36 / 37.0 / 37.1. Licenses accepted 2026-12-12 |
| Telink TC32 GCC (`tc32_gcc_v2.0`) | `..\tc32dl\tc32` (not in git). Linux-only: runs in the WSL distro `kfx-ubuntu`, nothing installed there. SHA-256 checked against the LT715 project's Dockerfile |
| Telink 8232 BLE SDK v1.3.1 | sparse clone of the FitPro LT715 repo (`sdk/tlsr8232`); passed to make as `SDK=` (not in git: NDA header) |
| Gradle 9.9.4 | `tools\gradle` (only used to generate the wrapper; not in git) |

## Still to get
- Android Studio, optional (`winget install Google.AndroidStudio`). Point it at the SDK above
- Hardware for SWS: an M5StickS3 with `tools/swsdump` (flash it from the Arduino IDE with the M5Stack board package), plus pyserial. See [[Firmware Backup]]
- Phone: **nRF Connect** (already have). Enable *Bluetooth HCI snoop log* in Developer options for sniffing

## kw18tool (PC test console)
Talks to the watch over the PC's Bluetooth. Code is in `tools\kw18tool\`:
- `protocol.py`: UUIDs, opcodes, packet builders and reply decoding (no Bluetooth code)
- `watch.py`: BLE connection (bleak)
- `cli.py`: interactive console

Run from `tools`:
```powershell
..\.venv\Scripts\python -m kw18tool
```
Add the watch's address (e.g. `AA:BB:CC:11:22:33`) to skip scanning. Disconnect nRF Connect / the phone first: the watch takes only one connection.

Commands: `info`, `battery`, `time`, `find on|off`, `hours 12|24`, `notify <type> <text>`, `activity`, `raw <hex>`, `help`, `quit`.
OTA is intentionally not exposed.

## Dumper firmware build
Run from PowerShell; paths are WSL views of the Windows folders. See [[Dumper Firmware]].
```
wsl -d kfx-ubuntu -- sh -c 'cd <repo>/firmware/dumper && make check TC32_HOME=<tc32> SDK=<lt715>/sdk/tlsr8232'
wsl -d kfx-ubuntu -- sh -c 'cd <repo>/firmware/dumper && make test'
python firmware/dumper/test/test_pack.py firmware/dumper/_build/dumper.bin
```
- `make check`: builds `_build/dumper.bin`, then checks every flash writer and the image layout
- `make test`: power-cut simulation of the restore, plain gcc, no SDK needed
