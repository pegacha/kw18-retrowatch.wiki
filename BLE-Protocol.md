# BLE protocol

Back to [[KW18 Overview|Home]] · Source: [[Vendor App (AdorHealth)]] (`CommandManager`, `BleService`, `AppApplication.handleDatas`).
Implemented in the PC tool at `tools/kw18tool/protocol.py`.
**Status: read from the app's code. Not yet verified on the watch** unless marked ✅.

## Transport
| Service | Characteristic | Use |
|---|---|---|
| `0x56FF` | `0x33F3` **write without response only** ✅ | commands → watch (writing *with* response makes the watch drop the link) |
| `0x56FF` | `0x33F4` notify | replies / events ← watch |
| Telink OTA `…0a0b0c0d1912` | `…0d2b12` write (no response) | firmware update |

**The watch can't keep up with a fast link** (seen in Android's log, 2026-12-16):
- Android opens each link at 30 ms, runs it at 7.5 ms while it reads the services, then takes the watch's own requests: first 15–20 ms with latency 4 and a 2 s timeout, then **62.5 ms, latency 20, 6 s timeout**.
- Many connections fail before the first exchange (status 62), and others die during the 7.5 ms phase (status 8, the watch silent).
- Links that reach 62.5 ms stay up. Replies then come slowly: a few seconds is normal.
- So RetroWatch holds a firmware update until the link runs at the watch's own setting (build-52).

## Framing
- Every packet is **20 bytes** with the opcode in byte 0. Unused bytes are 0.
- Long commands are split into packets: bytes 0–1 are repeated, byte 2 is a sequence number (start value + packet index, or just the index for opcode `0x2C`), then 16 data bytes, then a trailing `0`.

## Commands (phone → watch)
Complete list: every opcode `CommandManager` writes (audited 2026-12-12). "BE16" = 16-bit big-endian.

| Op        | Name                          | Layout                                                                                                                                                                                                                 |
| --------- | ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `01`      | time sync ✅                   | `[01, t0..t3, sum(t0..t3)&FF]`. `t` = **local** epoch seconds, little-endian. The watch echoes it back                                                                                                                 |
| `02`      | user info                     | b1 age (+128 if female), b2 height cm (≥ 60), b3 weight kg (≥ 20), b4 metric=0, b13–15 step goal (BE), b16 °C=0 / °F=1, b17 always 1                                                                                          |
| `03`      | current activity data ✅       | `[03]`                                                                                                                                                                                                                 |
| `04`      | find band (vibrate) ✅         | `[04, on]`                                                                                                                                                                                                             |
| `05`      | disconnect alert              | `[05, on]`                                                                                                                                                                                                             |
| `07`      | camera mode                   | `[07, on]`                                                                                                                                                                                                             |
| `08`      | sedentary reminder            | `[08,08,07,0,0, sh,sm, eh,em, on, days]`. days: bit 0 = Sunday … bit 6 = Saturday                                                                                                                                      |
| `09`      | sleep window                  | `[09,0,0,0,0, sh,sm, eh,em, on]`                                                                                                                                                                                       |
| `0B`      | battery                       | `[0B]`. ❌ no reply to the request; read `0x2A19` instead (✅). The watch does **push** `0B` on its own ✅                                                                                                                |
| `0C`      | device info ✅                 | `[0C]`. Replies only intermittently, cause unknown                                                                                                                                                                     |
| `0D`      | alarm                         | `[0D, slot 0–4, type, h, m, Sun, Mon, Tue, Wed, Thu, Fri, Sat, once]`, one 0/1 byte per day. type 0 off, 1 alarm, 2 alarm with a label (`1C`)                                                                          |
| `0E`      | reboot / **clear data**       | `[0E,01]` reboot, `[0E,02]` clear                                                                                                                                                                                      |
| `0F`      | data distribution             | `[0F]`                                                                                                                                                                                                                 |
| `10`/`24` | day detail sync               | `[op, day]`. `10` if BLE type is 0, **`24` for ours** (BLE type 1)                                                                                                                                                     |
| `11`      | delete stored messages        | `[11]`                                                                                                                                                                                                                 |
| `12`      | notification ✅                | see [Notifications](#notifications)                                                                                                                                                                                    |
| `14`      | measure now                   | `[14, kind]`: 1 heart rate, 2 blood pressure, 4 SpO₂, 0 stop. **The KW18 ignores it** (no reply, no reading), and the vendor app has no way to open its measure screens. Use `19` with `38` instead |
| `15`      | 12/24 h                       | `[15, v]`: **1 = 12-hour**, 0 = 24-hour                                                                                                                                                                                |
| `16`      | run real-time data            | `[16]`                                                                                                                                                                                                                 |
| `17`      | sport history sync            | `[17]`                                                                                                                                                                                                                 |
| `18`      | switch built-in face          | `[18, n]`. The app's screen for this is never opened (dead code)                                                                                                                                                       |
| `19`      | auto measure                  | `[19,0,0,0,0, on, interval min]`. The vendor app always sent `on=1, 30`. ✅ With interval **1** the KW18 starts measuring within about 80 s and keeps going, which is how our app measures on demand (then it restores the setting)                                                                                                                                                |
| `1A`      | language                      | `[1A, n]`: 0 English, 1 zh, 2 es, 3 fr, 4 de, 5 ja, 6 it, **7 pt**, 8 ru, 9 ar, 10 zh-TW, 11 ko, 12 th, 13 pl, 14 fa, 15 da, 16 fi, 17 nl, 18 cs, 19 ro, 20 nn, 21 sv, 22 sk, 23 tr, 24 uk, 25 el, 26 hu, 27 vi, 28 id |
| `1B`      | raise-to-wake                 | `[1B, on, sh, sm, eh, em]` (the vendor's "BE16" is hour·256 + minute)                                                                                                                                                  |
| `1C`      | alarm label                   | `[1C, slot, text…]` 18 bytes max. UTF-8 if BLE type 0, else UTF-16BE with BOM (**ours**: 8 characters)                                                                                                                 |
| `1D`      | weather ✅                     | see [Weather](#weather)                                                                                                                                                                                                |
| `1E`      | sport mode                    | `[1E, n]`                                                                                                                                                                                                              |
| `20`      | keep message history          | `[20, on]`                                                                                                                                                                                                             |
| `21`      | do-not-disturb                | `[21, on, sh, sm, eh, em]`                                                                                                                                                                                             |
| `22`      | auto sync                     | `[22, on]`                                                                                                                                                                                                             |
| `23`      | GPS data sync                 | `[23, local epoch BE32]`                                                                                                                                                                                               |
| `25`      | custom watch face             | see [Watch faces](#watch-faces)                                                                                                                                                                                        |
| `27`      | drink-water reminders         | `[27, 00, on, (h+128, m)…]`, up to 8 times. `[27, 01]` asks for drinking records instead (`A7` = none)                                                                                                                 |
| `28`      | SOS contact                   | `[28, 0, name UTF-16]` / `[28, 1, number ASCII]`, 18 bytes max                                                                                                                                                         |
| `29`      | period tracking               | `[29, on, start epoch BE32, period days, cycle days]`                                                                                                                                                                  |
| `2A`      | screen-on time                | `[2A, a, b]`                                                                                                                                                                                                           |
| `2C`      | device name                   | `[2C, 1D, idx, name…]` (long command), `[2C]` alone = query                                                                                                                                                            |
| `2D`      | ECG                           | `[2D, on]`                                                                                                                                                                                                             |
| `2E`      | screen-on schedule            | `[2E, on, start BE16, end BE16, x]`                                                                                                                                                                                    |
| `2F`      | sport mode selection          | `[2F, bitmask BE32]`                                                                                                                                                                                                   |
| `30`      | brightness                    | `[30, a, b]`                                                                                                                                                                                                           |
| `31`      | breathing / mindful reminders | `[31, 01, on, (h+128, m)…]`, up to 5 times. `[31, 00]` asks for breathing records instead (`B1` = none)                                                                                                                |
| `32`      | heart-rate alarm              | `[32, on, limit bpm]`, the vendor offers 90–180 in steps of 10 (default 180)                                                                                                                                           |
| `34`      | Bluetooth calling switch      | `[34, on, x]`                                                                                                                                                                                                          |
| `35`      | body temperature              | `[35, 01]`                                                                                                                                                                                                             |
| `36`      | motion state                  | `[36, 00]`                                                                                                                                                                                                             |
| `37`      | wake on touch                 | `[37, on, start BE16, end BE16]`                                                                                                                                                                                       |
| `38`      | live readings                 | `[38, on, seconds]`. ✅ The KW18 replies `[38, 01, seconds, HR, systolic, diastolic, SpO₂]` that often until `[38, 00]`. It reports the **last** reading and does not start one. The vendor app used it during runs |

Most of these are for other band models that share the app. Which ones the KW18 firmware handles is unknown until tried.

## Notifications
Three kinds of `12` packet, all with the same `id` in byte 1:
- header `[12, id, 01, 00, type]`
- title `[12, id, 02, utf8…]`, 32 bytes max. Exists in the app but is **never sent**; the title goes inside the content instead.
- content `[12, id, 04, utf8…]`, a long command (split into 16-byte chunks). The app caps the text at 255 bytes.

`id = ceil(len/16) + 3` (the accessibility-service path uses `+2`).

**Types** (`CommandManager.MASSAGE_*_ID`; 22 is unused):

| Code | App | Code | App | Code | App |
|---|---|---|---|---|---|
| 1 | call | 10 | "Anddo" | 19 | LINE |
| 2 | SMS ✅ | 11 | system reminder | 20 | Vimeo |
| 3 | WeChat | 12 | Instagram | 21 | Pinterest |
| 4 | QQ | 13 | Amazon | 23 | KakaoTalk |
| 5 | **Facebook Messenger** | 14 | Snapchat | 24 | Zalo |
| 6 | **Skype** | 15 | Gmail | 25 | Telegram |
| 7 | **Twitter** | 16 | YouTube | 100 | any other app |
| 8 | WhatsApp ✅ (shows the WhatsApp icon) | 17 | **Facebook** | | |
| 9 | "Q365" | 18 | LinkedIn | | |

An earlier version of this note had Facebook = 5 and Twitter = 6; that was wrong.

## Weather
Opcode `1D`; byte 1 is 0 and byte 2 picks the part. The app sends city, then now, then forecast after each weather fetch. ✅ **Verified 2026-12-12:** the watch shows the weather sent by RetroWatch. It sends no reply.

| Packet | Layout |
|---|---|
| city | `[1D, 00, 00, name…]`, 17 bytes max. UTF-16BE **with** a `FE FF` byte-order mark (Java's `"unicode"`); no BOM when the phone is in Chinese |
| now | `[1D, 00, 01, temp, icon, comfort, today low, today high, humidity %]` |
| forecast | `[1D, 00, 02, (month, day, icon, low, high) × 3]`: the 3 days after today |
| temperature only | `[1D, temp]` (`sendTempCommand`, used by one home screen) |

- **Temperatures** are sign-and-magnitude: below zero, set bit 7 (−5 °C → `0x85`).
- **Comfort** is the app's "air quality". It's worked out from humidity: 0 for 45–65 %, rising to 4 below 10 % or above 95 %.
- **Icons:**

| Code | Weather | Code | Weather |
|---|---|---|---|
| 0 | unknown | 7 | snow |
| 1 | sunny | 8 | heavy snow |
| 2 | overcast, few clouds, calm, windy | 9 | sleet (rain + snow) |
| 3 | light rain, drizzle, showers | 10 | partly cloudy |
| 4 | rain | 12 | fog |
| 5 | heavy rain, storm | | |
| 6 | thunderstorm | | |

## Watch faces
- **Switch built-in face:** `[18, n]`. The watch replies `18` on success. ❌ **The KW18 ignores it** (2026-12-13: `18 00`–`18 02` sent, no reply, face unchanged). So the phone can't pick or lock the face.
- **Upload a picture** (`CustomBandScreenActivity`):
  1. Start: `[25, 01, time position, R, G, B (time colour), 01, 04, 00, 00, slot]`. The watch replies `25 01 … b6=1` meaning "send it".
  2. Data: the image as **RGB565, little-endian, row by row**, in packets `[25, 02, index BE16, 16 bytes]`. Each packet is written without response and goes out when the previous write completes.
  3. End: `[25, 00]`. A reply of `A5` means it failed.
- **Picture sizes by screen size** (byte 12 of device info): 2 → 240 × 240, 3 → 128 × 128, 5 → 240 × 295, 7 → 240 × 280, other → 80 × 160. 0 = not supported.
- **List faces:** `[25, 03]`. The watch replies one `25 03` packet per face: b2 time position, b3–5 colour, b7 type, b8 number, b9 pointer type, b10 index (0 = first).
- **The KW18 reports screen size 1 and custom face 0**, so the vendor app hides the whole face section for it. Screen size 1 isn't in the app's size table. ✅ Tried `[25 03]` on fw 0x0AF6: no reply at all, not even `A5`. Most likely the stock firmware has no handler for faces. With our own firmware, we can add one.
- Not tried: `25 01` (start upload). If the firmware does handle it, it could erase flash, so it waits until the firmware is backed up ([[Firmware Backup]]).

## Replies / events (watch → phone)
**Rule:** a reply with the top bit set (opcode | `0x80`) means failed or no data. Examples:
- `8C`: device info check failed
- `90` / `A4`: day sync finished (no more data)
- `97`: no sport data
- `A5`: face transfer failed
- `A7`: no water data
- `B1`: no breathing data
- `B7`: wake-on-touch failed

| Op                   | Meaning                                                                                                                                             |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `01`                 | time echo (the app re-sends if it's off by ≥ 10 s)                                                                                                  |
| `03` ✅               | today's totals, all LE: b1–4 watch local time, b5–7 steps, b8–10 distance, b11–13 kcal, b14–15 total sleep, b16–17 light, b18–19 deep (min)         |
| `06`                 | buttons: `06 01 01` find phone start, `06 01 00` stop, `06 02` shutter, `06 04` open camera                                                         |
| `0B` ✅               | battery % in byte 1, **byte 2 = 1 while charging**. Sent unprompted (seen: `0B 27` = 39 %, `0B 26 01` = 38 % on the charger)                     |
| `0C` ✅               | **firmware version = b1 + b2·256**, **b3–b8 = MAC** (not used by the app), band type = b10 + b9·256, BLE type b11, screen size b12, b13 blood pressure, b15 pair type, custom face b16, screen type b17, time display b18, wake on touch b19 |
| `0F` ✅               | days that hold history: b1–4 = LE bit mask, bit n = n days ago (seen `0F 01 00 00 00` = today only). **Only answered after the clock was set on this connection** |
| `24` ✅               | one 15-minute history slot, see [[#History]]. `A4 FF` = no data for that day                                                                        |
| `17`                 | sport records. `97` = none (the KW18 answers it, so it supports the command)                                                                         |
| `10`, `23`…          | history / sleep records of other models (parser: `service/SaveDataIntentService`)                                                                   |
| `14`                 | live measurement: b2 heart rate, b3 systolic, b4 diastolic, b5 SpO₂ (read by the vendor's measure screens; not yet seen from the KW18) |
| `1F`                 | **reject call**: the vendor app hangs up the ringing call (Android 9 and older only). Ours hangs up with TelecomManager.endCall (Android 9+). Not yet seen from the KW18                                                |
| `18`                 | face switched                                                                                                                                       |
| `25`                 | face upload / face list (see above)                                                                                                                 |
| `28`, `2A`, `2D`, `30`, `34`, `36` | setting acknowledgements / ECG data                                                                                    |
| `33`                 | music screen key in byte 1: 0 play, 1 pause, 2 previous, 3 next, 4 volume up, 5 volume down, 6 camera, 7 call volume up, 8 call volume down        |

## History
Verified ✅ on 2026-12-12, from the phone and from the PC.

1. Set the clock (`01`), otherwise `0F` gets no answer.
2. `0F` → which days have data (bit mask, bit 0 = today).
3. For each day: `24 d` (d = days ago; watches with BLE type 1 use `24`, others `10`). The watch answers with one record per 15-minute slot that holds data, then the current slot, and always ends with the **23:45** slot. `A4 FF` means the day is empty.

A record, all little-endian:

| Bytes | Field |
|---|---|
| b1–4 | slot start, watch local time (seconds since 1970) |
| b5–6 | steps |
| b7–8 | distance |
| b9–10 | kcal |
| b11–14 | sleep: 2 bits per minute, low bits first, 4 minutes per byte (3 in b14) = 15 minutes. 0 awake, 1 light, 2 restless, 3 deep. All zero = no sleep |
| b15 | blood sugar (0 on the KW18) |
| b16 | heart rate |
| b17 / b18 | systolic / diastolic |
| b19 | SpO₂ % |

Captured:
```
-> 24 00
<- 24 24 8F 1D 6B 00 00 00 00 00 00 00 00 00 00 00 55 76 49 62   18:15  HR 85, BP 118/73, SpO2 98
<- 24 2C 96 1D 6B 24 00 16 00 02 00 00 00 00 00 00 00 00 00 00   18:45  36 steps, distance 22, 2 kcal
<- 24 B0 99 1D 6B 00 …                                            19:00  (current slot)
<- 24 7C DC 1D 6B 00 …                                            23:45  end of day
-> 24 01   <- A4 FF          (yesterday: nothing)
-> 17      <- 97             (no sport records)
-> 2C      <- 2C 1D 00 4B 57 31 38 …   device name "KW18"
```

## Captured on the real watch (2026-12-12, fw 0x0AF6, MAC replaced by a stand-in)
```
-> 0C 00…            <- 0C F6 0A AA BB CC 11 22 33 00 18 01 01 00 00 00 00 00 00 00
-> 01 17 8E 1D 6B 2D  <- 01 17 8E 1D 6B 2D 00…          (time echo)
-> 03 00…            <- 03 64 8E 1D 6B 00 00 00 …       (0 steps, nothing recorded)
```

## OTA (stock Telink, no auth)
1. `[01, FF]` start
2. Data packets: `[index LE16][16 bytes, FF-padded][CRC16 LE]`. The CRC is reflected, poly `0xA001`, init `0xFFFF`, over the first 18 bytes
3. `[02, FF, lastIdx LE16, ~lastIdx LE16]` end

What the watch does with them (8232 SDK `otaWrite`, disassembled 2026-12-14):
- Without the start packet, the first data packet makes it give up and restart.
- Data packets go to the bank that isn't running, each read back after writing. **Any index at or below the last one written is ignored** (checked before the CRC-16); a gap, a bad CRC-16 or a failed read-back makes it erase what it wrote and restart with the old firmware. The start packet sets the last index back to −1.
- **A dropped link doesn't end the update**: nothing resets the receiver's state on a disconnect, and its timeout check only runs while a link is up (from the slave main loop; it still measures from the start packet). So a send can **carry on after a reconnection**, without a new start packet, from a little before the last packet Android confirmed. The app does this since build 65 (`TelinkOta.resumeIndex`: 64 packets back; up to 5 times, while the window has 15 s left).
- **The first data packet decides the CRC check.** Byte 6 = `0x5D` turns it on, but only together with byte 7 = `0x02`; byte 6 = `0x00` turns it off; anything else makes the watch drop the update at once. Learned the hard way on 2026-12-14 (see [[Log]]).
- **The timeout doesn't always restart.** `bls_ota_procTimeout` erases and restarts only when no result handler is registered; with one, it just calls the handler (result 5). The KW18's stock firmware has one, and stays on its update screen after a stalled transfer. An end packet gets it out (below).
- **How the vendor app sends an update** (AdorHealth 2.0.60, `BleService` + `FirmwareUpdateActivity`), which RetroWatch copies exactly since build-49:
  1. `01 FF`; after Android confirms the write, wait **3 s**.
  2. Data packets, always 20 bytes (the last one padded with `FF`), write without response, each sent after Android confirms the previous one plus a 1 ms handler hop.
  3. `02 FF idx ~idx` naming the last index; after its confirmation, `02 FF`.
  - No connection-priority or MTU request, no reads, and no other commands while it runs. It gives up at the first refused or failed write.
- **Any end packet restarts the watch at once**, pass or fail. It passes only if the last index equals the size field / 16 and, when byte 6 of the image is `0x5D`, the CRC-32 matches. Only then is the boot flag set. The vendor app sends a second, 2-byte `02 FF` afterwards; it never arrives.
- The whole transfer has a fixed time from the start packet: 30 s in the SDK (`blt_ota_timeout_us`), unless the firmware sets its own. **The KW18's stock firmware sets 100 s** (`bls_ota_setTimeout` at `0x170D8`, called with 100,000,000 µs from `0x1D5E` and `0xC4F2`; checked by `0x174A0`). So an image must go over in under 97 s after the 3 s pause: RetroWatch 11 (4,701 packets) needs at least about 48 packets/s. The dumper went at about 68/s. What running out does depends on the result handler (above): on the KW18 the watch stays on its update screen with the old firmware.
- Packets go write-without-response, the next one after Android reports the last written (as the vendor app does).

> [!warning] Do not run OTA until the stock firmware is backed up: [[Firmware Backup]]

## Dumper commands
Only our [[Dumper Firmware]] answers these. What the stock firmware does with them is untested, so the app sends them only while the watch reports version < 100 (the dumper). Same service and characteristics (`0x56FF`, write `0x33F3`, notify `0x33F4`), same failure rule (`opcode | 0x80`). Addresses are 3 bytes, numbers little-endian. The dumper also answers `01` (time echo) and `0C` (device info, as version 1).

| Op | Command | Reply |
|---|---|---|
| `60` | status | `60 state error resumed banks_known own(3) stock(3) stock_size(3) backup_crc(4) update_allowed protocol` |
| `61 addr(3) blocks(2)` | read flash, up to 256 × 16 bytes | a stream of `61 addr(3) data(16)` |
| `62 addr(3) len(3)` | CRC-32 (zlib) of up to 4 KB | `62 addr(3) len(3) crc(4)` |
| `63` | reboot | `63`, then a reboot 0.3 s later |
| `64` | pin snapshot | `64` + per port A, B, C: input, input enable, output enable (1 = off), output latch, GPIO function |
| `65 on` | watch pins for changes | `65 on`; then `6A A B C time_ms(4)` on every change |
| `66 sda scl` | I²C scan, open drain | `66 count addresses…` |
| `67 sda scl addr reg len` | I²C register read, up to 16 bytes | `67 addr reg len data…` |
| `68 start count` | analog register read, up to 17 | `68 start count values…` |
| `69` | flash and chip IDs | `69 flash_mid(3) chip_id(2) flash_uid(14)` |

- State: `2` restored (stock boots next time), `3` stuck. Error codes are in `firmware/dumper/restore.h`.
- Pin ids 0–23 = PA0–PA7, PB0–PB7, PC0–PC7. PC7 (SWS) is refused.
- Protocol version `1`. Unknown opcodes `60`–`7F` get a failure reply.

## RetroWatch commands
Only [[RetroWatch Firmware]] answers these; the app sends them only while the device-info version says RetroWatch runs. Same channel and failure rule as the dumper's. RetroWatch also answers the maintenance commands `60`–`63` and `69` above.

| Op | Command | Reply |
|---|---|---|
| `6B` | keep RetroWatch | `6B error` (0 = kept) |
| `6C` | go back to the previous firmware | `6C error`, then a restart 0.3 s later |
| `6D` | prepare an update | `6D error gate erased total`: gate 0 closed, 1 open, 2 erasing, 3 failed. Repeat until open |
| `70 n (slot r g b) × n` | set up to 4 colours of the watch face. Slot 0 is the background, 1 the main colour (the stock face 2's cyan, `00 FF F7`) | `70 n`; `F0 1` bad packet, `F0 2` the face has no such slot (nothing changes) |

The colours are kept in RAM only; the app sends `70` again after every connection. The face format itself is in `firmware/faces/README.md`.

Stock commands RetroWatch also takes: `01`, `02` (only b16, °C or °F), `03` (time and today's steps; the rest 0), `04`, `0C`, `0F` (no days), `12`, `15`, `1D` "now" (temperature and icon, for the face), `24` (empty). It pushes `0B percent charging` once the phone has subscribed to `0x33F4` after connecting, and whenever either changes, as the stock firmware does; it also has the standard battery service (`0x180F` / `0x2A19`, read only) since version 13. Version 11 pushed `0B` before the phone listened and had no battery service, so the app never knew its battery.
