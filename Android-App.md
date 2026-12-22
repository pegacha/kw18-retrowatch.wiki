# Android app: RetroWatch

Back to [[KW18 Overview|Home]] · Protocol reference: [[BLE Protocol]]

Code: `android\` (repo `pegacha/kw18-retrowatch`). Package `io.github.pegacha.retrowatch`.
Works with the **stock firmware**: no custom firmware is needed for this first version.

## Stack
Kotlin 2.4.21 · AGP 9.5.3 · Gradle 9.9.4 · Jetpack Compose (BOM 2026.12.00) · plain Android BLE API (no BLE library) · minSdk 26, target 36, compiled against **API 37.1** (Compose 1.13 requires it).

## Modules
| Module | What |
|---|---|
| `protocol/` | Plain Kotlin (no Android). `WatchUuids`, `Opcode`, `WatchCommands` (packet builders), `ReplyParser`/`WatchReply`. Unit tests use packets captured from the real watch |
| `app/` | The Android app |

## App structure (`app/src/main/java/io/github/pegacha/retrowatch/`)
| Package | Class | Role |
|---|---|---|
| (root) | `RetroWatchApplication` | creates the app-wide objects (no DI framework) |
| `ble` | `WatchConnection`, `WatchLookout` | GATT connection. One operation at a time; autoConnect for reconnection, with a low-power scan for the watch's address alongside it that connects directly the moment the watch is seen; `connectNow` for a direct attempt; follows the Bluetooth switch (`BLUETOOTH_OFF` state) |
| `ble` | `WatchScanner` | scans for the `0x56FF` service |
| `watch` | `WatchManager` | owns the connection and the status. On every connect: time sync → device info → activity → battery |
| `service` | `WatchService` | foreground service (`connectedDevice`) that keeps the connection alive |
| `notifications` | `NotificationForwarder` | NotificationListenerService that sends "Title: text" to the watch, emoji removed |
| `weather` | `WeatherUpdater` | sends a report after each connection and every hour; picks the source |
| `weather` | `IpmaClient`, `OpenMeteoClient` | the two weather sources, behind the `WeatherSource` interface |
| `weather` | `PlaceFinder` | approximate location + town and country (Android geocoder) |
| `history` | `HistorySync`, `HistoryStore` | copies the watch's 15-minute history to SQLite (`history.db`) after each connection and hourly |
| `phone` | `WatchEventHandler` | "find phone" rings the phone (alarm sound, up to 30 s); music keys control playback and volume |
| `settings` | `WatchSettings`, `WatchSettingsStore`, `WatchSettingsSync` | the watch's settings, stored on the phone and sent to the watch |
| `sleepasandroid` | `SleepAsAndroidAlarm` | buzzes the watch while a Sleep as Android alarm rings, snooze/dismiss from the watch, copies its next alarm to watch alarm 5 |
| `watch` | `LiveMeasurement` | "Measure now": auto-measure every minute plus live readings (`38`) until values change, then restores the user's settings; up to 120 s |
| `notifications` | `NotificationApps` | apps seen posting notifications, and which are muted |
| `health` | `HealthConnectExport` | copies the history into Health Connect after each sync |
| `history` | `HistoryCsv` | writes all history slots as CSV (Phone → Your data) |
| `battery` | `BatteryLog`, `BatteryLogger` | stores watch battery levels in `battery.db` (every change, every 15 min while connected, 90 days kept) |
| `battery` | `BatteryAnalysis` | pure: splits readings into discharges, forecasts run-out time and daily use, sums the last 7 days. Unit-tested in `app/src/test` |
| `phone` | `PhoneOptions`, `PhoneOptionsStore` | phone-side switches: follow Do Not Disturb, calls on the watch, low-battery alert |
| `phone` | `CallRejecter` | hangs up the ringing call when the watch sends `1F` (TelecomManager.endCall, ANSWER_PHONE_CALLS, Android 9+) |
| `phone` | `BatteryAlert` | phone notification when the watch is at 15 % or less, once per discharge |
| `appearance` | `Appearance`, `AppearanceStore` | theme mode, colour style, accent, pure black, outlines, background pattern, parallax |
| `update` | `AppUpdater`, `ReleaseChecker`, `UpdateInstaller`, `InstallResultReceiver` | self-update from GitHub releases, see [[#Updates]] |
| `firmware` | `DumperClient` (+ `ui/FirmwareScreen`, `ui/FirmwareViewModel`; protocol: `TelinkOta`, `FirmwareImage`, `Dumper`) | Settings → Watch firmware: sends the [[Dumper Firmware]], reads the flash, probes the board, see [[#Firmware screen]] |
| `service` | `StartupReceiver` | restarts the watch connection after a reboot or an update |
| `data` | `WatchPreferences`, `Permissions` | saved watch address; runtime permission sets per Android version |
| `ui` | `MainActivity`, `MainScreen`, `MainViewModel` | setup (permissions → pair), then four tabs on a bottom bar, see [[#Screens]] |
| `ui` | `TodayTab`, `WatchTab`, `SettingsTab`, `PhoneTab`, `Components` | one file per tab; `Components` has the shared `Section`, `InfoRow`, `SwitchRow` |
| `ui` | `NotificationAppsScreen`, `HealthPrivacyActivity` | the app list (opened from Phone) and the page Health Connect shows |
| `ui` | `AppearanceScreen`, `Backgrounds` | the look settings (opened from Settings) and the moving background patterns |
| `ui` | `BatteryChart` | Canvas chart of battery level with forecast, charging shading and a touch tooltip |

## Screens
Setup comes first and has no tabs: permissions, then pairing. After that, four tabs on a floating bar, each a scrolling list of titled sections:

| Tab | Sections |
|---|---|
| **Today** | Steps today (gradient card, with distance and calories) · Last measured · Measure (one button) · Last night · Steps this week |
| **Watch** | Connection (status, firmware, address, clock) · Battery (level, runs out, use per day, full-charge life, last charged, day/week/month chart, last 7 days) · Try it (vibrate, test notification, set clock) · Weather · Forget this watch |
| **Settings** | Display · Alarms · Reminders · Health · You · Appearance (**Customise**) · App updates · About (credits). A save pill appears at the top only while there are unsaved watch-setting changes |
| **Phone** | Notifications (+ **Choose apps**, follow Do Not Disturb) · Calls (show on watch, allow rejecting) · low watch battery alert · Health Connect · Your data (CSV export) |

Pull down on any tab to refresh: reads activity and battery, syncs history, and tries a direct connection if the watch is away.

Icons are Flaticon's, by juicy_fish (solid style), for the tabs and each section title: white 96 px PNGs in `res/drawable-xxxhdpi/`, tinted by the theme. Credited in Settings → About and, icon by icon, in the README. The user allows Flaticon icons anywhere in the app. `material-icons-core` was removed.

**Look** (2026-12-13, modelled on the Morphe app's screenshots, written from scratch: Morphe is GPLv3 and its name and logo are trademarks):
- RetroWatch's own blue/teal palette in light and dark (`ui/theme/Theme.kt`) by default; since build-26 Settings → Appearance also offers Material You and monochrome, a custom accent, pure black, outlines on/off, 12 background patterns (or none) and tilt parallax.
- A dark background with four large, faint circles drifting slowly (`AppBackground`).
- A floating rounded tab bar; the selected tab is an outlined pill (`FloatingBar`).
- Sections are rounded panels with a thin accent outline (`Panel`); the step count sits on a gradient card (`HighlightCard`).
- Each tab has a big bold title and a connection and battery pill (`ScreenHeader`, `StatusPill`).
- Things that can be pressed shrink a little while held (`pressableClick`).
- Gotcha: a see-through `Surface` colour doesn't match any theme colour, so Compose falls back to black text. Panels and the background set their text colour explicitly.

**App icon:** Flaticon's "watch" by juicy_fish (free licence: credit required, may be modified, not as a trademark unless changed into new content). It's white on the app's gradient, as an adaptive icon with a monochrome layer. Credit: Settings → About and the README, worded and linked as Flaticon asks ("Casio icons created by juicy_fish - Flaticon", flaticon.com/free-icons/casio). The original PNG is not in the repo.

## Behaviour notes
- Commands are written **without response** (required by the watch).
- Commands are spaced 500 ms apart on connect, because the watch seemed to drop replies when they came back to back.
- Notifications use the vendor's type for 20 known apps (full table in [[BLE Protocol]]). Everything else goes as SMS, the only type confirmed to show; the vendor sends OTHER (100) instead. Calls use CALL.
- Emoji are stripped from notification titles and text (`WatchText.removeEmoji`): the watch shows them as empty boxes. Accents are kept.
- If a connection keeps dropping, reconnects wait 1 s, 2 s, 4 s… up to 30 s. Without that it spun ~25 times in 100 ms after a reinstall.
- **Reconnecting on sight** (2026-12-18): Android's autoConnect can take minutes to notice the watch again, though the watch advertises all the time (every 30–35 ms, asleep or awake, so waking it changes nothing on the radio). While autoConnect waits, `WatchLookout` runs a low-power scan filtered on the watch's address; when it sees the watch it closes the waiting autoConnect and connects directly. A failed direct attempt falls back to the usual backoff. The scan stops when the link is up and restarts every 25 minutes (Android stops finding anything with a scan older than 30). First test: the watch at the edge of range, back in 10 s; the scan fired once, its direct attempt failed (133) and the next autoConnect took it. Build 104: the waiting request is disconnected and closed and the direct attempt follows 600 ms later (straight away it failed with 133), with the backoff reset to 1 s since the watch is in range.
- A dropped GATT object is **closed and replaced** on the next try, with only one retry scheduled at a time. Calling `connect()` again on the old autoConnect object stacked up requests that all failed together (status 62 every 200 ms). Fixed 2026-12-13.
- GATT operations take the callback's own `BluetoothGatt`: when the link is still up, Android reports "connected" and "services found" before `connectGatt()` returns.
- OTA is deliberately not in the app until the firmware is backed up ([[Firmware Backup]]).

## Weather
- **Source:** **IPMA** when the phone's country is PT, otherwise **Open-Meteo**. Open-Meteo is also the fallback if IPMA fails. Neither needs an account or key.
- **IPMA, privacy:** the phone's location is never sent. The app downloads IPMA's public lists and picks the nearest forecast place (about 35: district capitals and islands) and the nearest of 227 stations itself.
- **IPMA, current reading:** temperature and humidity come from the station's latest hourly reading. The catch: IPMA only publishes all stations in one ~1 MB file, so each update downloads about 1 MB. The icon is today's forecast type, because the observations have no sky field.
- **Open-Meteo:** gets the coordinates rounded to about 1 km.
- **Place:** coarse location, asked for on the weather card. It's saved while the app is open, and hourly background updates reuse it (no background-location permission).
- **When:** 3 s after each connection, every hour, and from **Send weather now**. Opening the app re-sends only if the last report is over 30 min old or the town changed.
- **Credits:** each source is credited on the card (Open-Meteo data is CC BY 4.0).

## History
- After each connection (6 s later, once the clock is set) and hourly: `0F`, then `24 d` for today and for every older day not yet stored up to its 23:45 slot. Records the watch pushes on its own are saved too.
- One SQLite row per slot. Sleep is kept as one digit per minute.
- The screen shows **Today** (steps, distance, kcal, last heart rate / blood pressure / SpO₂), **Last night** (sleep from 18:00 to 14:00, by stage) and **Steps this week**.
- Camera keys are ignored: the app has no camera screen.

## Measure now, notification apps, charging
- **Measure**: the KW18 ignores the measure command (`14`), so the app turns on auto-measure every minute and live readings (`38 01 05`); the watch takes a reading within about 80 s. See `LiveMeasurement` above.
- **Choose apps** (on the notification card): every app that has posted a notification is listed with a switch. New apps are on until switched off. App names need the `<queries>` entry for launcher apps.
- The battery level says "charging" once the watch reports it (`0B xx 01`). It is cleared on disconnect, so an old level never looks current.

## Battery log
- `BatteryLogger` stores each level the watch reports, plus one every 15 minutes while connected, in `battery.db`; 90 days are kept and 30 shown.
- **Forecast:** a least-squares fit over the current discharge (at least 1 h and a 2-point drop). Right after charging it falls back to the total drop over the total time of earlier discharges, and says so. A rise in percent counts as charging, because the watch doesn't always flag it.
- **Chart:** day, week or month, plus a quarter of that span ahead for the dashed forecast line; charging shaded; tap or drag for a tooltip. Gridlines at 0, 50 and 100 %.
- Only as good as the link: with the watch disconnected nothing is logged, so gaps show as straight lines.

## Calls, Do Not Disturb, export
- Not forwarded: ongoing notifications, ones the phone shows silently (below default importance), progress and service/status/media notices, and the same text from the same app within 15 minutes (build 113).
- Ringing calls reach the watch as call notifications (before build-28 they were dropped as "ongoing"). Detected by `EXTRA_CALL_TYPE` on Android 14+, by a full-screen intent before that.
- The watch's reject key (`1F`) hangs up via `CallRejecter`, once ANSWER_PHONE_CALLS is allowed from the Phone tab. Not yet seen from the KW18.
- **Do Not Disturb:** a notification is skipped if the phone's DND silences it (`Ranking.matchesInterruptionFilter`), so DND exceptions still come through.
- **Export:** Phone → Your data writes every 15-minute slot as CSV (0 written as empty).

## Health Connect
- After every history sync (and when the app opens), the slots since the last copy, minus one day, go to Health Connect: steps, distance (m), active calories, heart rate, blood pressure, SpO₂, and one sleep session per night with stages (restless counts as "sleeping"). The first copy covers 30 days.
- Each record's id is fixed per slot or night (`steps-2026-12-12T18:45`, `sleep-2026-12-13`), and its version grows with the value. Health Connect replaces a record when the version is higher, so re-sending doesn't create duplicates.
- **Google Health** (the renamed Fitbit app) reads all of these from Health Connect except blood pressure, once it's turned on in Google Health: Connections → Partner apps → Sync your favorite health apps. The Phone tab says so.
- **Write permissions only.** `HealthPrivacyActivity` is the page Health Connect shows about this. Health Connect needs it (an intent filter up to Android 13, an activity alias from 14).

## Camera, restart, name (build 105, 2026-12-20)
- **Camera remote** (Watch tab → Try it): the app's own camera screen (CameraX). While it's open the watch shows its camera screen (`07 01`); the watch's press (`06 02`) takes a photo into Pictures/RetroWatch; a hold on the watch (`06 03`) or leaving the screen closes both.
- **Restart** and **Clear its data** (Watch tab → Restart), each confirmed: `0E 01`, `0E 02`.
- **Watch name** (Settings → Display): `2C 1D 00 name`, printable ASCII up to 13 characters, sent with the other settings.

## Your own face (build 108, 2026-12-20)
- Settings → Watch face → **Your own face**: a template (digital, analog, polar, bars), a font, one text effect (drop shadow, glow, outline, worked out on the phone as a second layer under the text), colours, seconds, and which of weekday, date, steps, heart rate and battery to show. The preview is the app's copy of the watch's renderer.
- **Send to the watch** builds the face (`FaceTemplates`, fonts drawn by `AndroidGlyphs`) and sends it (`WatchManager.sendFace`, commands `79`-`7B`); **Back to the built-in face** sends `7D`. Both need RetroWatch 31.

## Watch screens (build 111, 2026-12-20)
- Settings → **Watch screens**: a switch for each screen the button steps through (activity, sleep, heart rate, messages, music, find phone, stopwatch, power, info; the face is always there). Sent with the settings as `7E 01 mask`; needs RetroWatch 32.
- Settings → **Messages**: what the watch shows when a message comes: only the app, its text cut short, or its text scrolling. Sent with the settings as `7E 02 style`; needs RetroWatch 34.

## Watch settings
The **Settings** tab:
- Edits wait for **Save**, also after leaving the page; the watch face has a button of its own (build 115).
- With RetroWatch, what it ignores is hidden: menu language, heart-rate alert, half-hourly measuring (build 115).
- **Display:** 12/24-hour clock, menu language (defaults to the phone's), raise-to-wake hours.
- **Alarms:** 5 slots. Time, days (none = once) and an optional 8-letter label.
- **Reminders:** move reminder (hours and days), do not disturb, sleep tracking hours, buzz when the phone is out of reach.
- **Health:** drink-water reminders (up to 8 times a day), breathing reminders (up to 5), high heart rate alert (90–180 bpm), and measuring heart rate / blood pressure / SpO₂ every half hour (on by default, as in the vendor app).
- **You:** sex, age, height, weight (for distance and calories) and the daily step goal.

- **Watch face** (only while the watch runs [[RetroWatch Firmware]]): a preview of the face, preset colours and a hue slider for its main colour (the stock cyan by default). Sent as opcode `70` with the other settings. The preview is drawn from the face file in the app's assets (`assets/faces/digital.rwf`, the same file the firmware has built in) by `FaceFile` in the protocol module, so it matches the watch pixel for pixel.

The settings are saved on the phone and sent when saved and again after every connection, like the vendor app did. **Nothing is sent until they have been saved once**, so installing the app doesn't overwrite what was set on the watch. The watch doesn't acknowledge these commands, so the only check is looking at the watch.

## Sleep as Android
Uses its public **Intent API** (docs: `urbandroid-team/sleep-docs` on GitHub, `devs/intent_api.md`; the docs website has a broken certificate). Its **wearable add-on API** would also let the watch feed sleep tracking, but Urbandroid must whitelist the app's package first (email support@urbandroid.org), and the KW18 can't stream motion data anyway.

- **Ringing:** on `com.urbandroid.sleep.alarmclock.ALARM_ALERT_START_AUTO` the watch gets a "Wake up" notification and buzzes (`04 01`) every 15 s for up to 10 min. `ALARM_ALERT_DISMISS_AUTO` / `ALARM_SNOOZE_CLICKED_ACTION_AUTO` stop it. These events only reach receivers registered at runtime, which is fine because the watch service keeps the app running.
- **Answering from the watch** while it rings: "find phone" or music **next** sends `ALARM_SNOOZE`; music **play/pause** sends `ALARM_DISMISS_CAPTCHA`. Both are explicit to `com.urbandroid.sleep`, hence the `<queries>` entry in the manifest. The KW18 shows no music menu, so in practice only "find phone" (snooze) works from the watch. At other times the keys do their usual job.
- **Backup alarm:** Android's next alarm clock, if Sleep as Android set it and it's under 23 h away, goes into watch alarm 5 with the label "Sleep". It's refreshed on every connection, whenever the next alarm changes, after each dismiss or snooze, and every 30 min. The watch rings at the alarm's set time (no smart wake-up). A switch in **Settings → Alarms** turns it off and gives alarm 5 back. Android only reveals the soonest alarm of all apps, so the last seen Sleep as Android time is remembered and kept while another app's earlier alarm hides it.

## Updates
The goal: ask Claude for an app change from anywhere, and the phone installs it on its own.

1. Changes are committed and pushed to GitHub.
2. `python tools/release.py` (on the PC) runs the firmware's and the app's tests, checks that the firmware image is what the source builds, builds the app (the release build, from 115 on; the debug build, with the same key, is for adb work) and publishes a GitHub release tagged `build-N`, with the APK attached. N is the commit count, which is also the app's versionCode.
3. The app checks the latest release when it starts and then hourly (or with **Check now**). If N is higher than its own, it downloads the APK and installs it with Android's PackageInstaller.
4. After the update Android restarts nothing, so `StartupReceiver` (MY_PACKAGE_REPLACED) restarts the watch connection.

Setup and limits:
- Builds are signed with a key kept **outside the repo** in a `kw18-signing` folder next to the repo (a copy of the debug key the phone already had). Lose it and the phone refuses updates until the app is reinstalled.
- The phone must allow **Install unknown apps** for RetroWatch once (the **Allow updates** button on the updates card).
- The first self-update after an adb install asks for a tap (a notification). From then on the app owns its updates and Android 12+ installs them silently.
- Publishing needs the GitHub CLI logged in on the PC (`gh auth login`, done 2026-12-13).

## Firmware screen
**Settings → Watch firmware**, for the [[Dumper Firmware]] and [[RetroWatch Firmware]]. Built 2026-12-14; the dumper part used on the watch 2026-12-16. What runs comes from the device-info version (stock 2806, dumper 1, RetroWatch below 100).

- **Stock firmware running:** choose a packed dumper image (`pack.py` output) from the phone's files. Before **Send to the watch** is enabled, the screen ticks off every check:
  - connected, and the stock device info read;
  - the image checks out like the watch would check it (KNLT, size field, CRC-32);
  - it's ours (dumper or RetroWatch), with an identity block;
  - it fits in 112 KB (the second bank ends where the stock graphics start);
  - the battery: only a warning since build 63 (it was a gate: 20 %, 60 % before build-53).

  A dialog then asks to confirm "on its charger" and "I understand the risk". The app fills in the identity block (the watch's address, and its own `0C` reply with version 1) and fixes the CRC. It then sends the image, with nothing else going out meanwhile.
- **Lost links (build 65):** when a send stalls or the link drops, the app reconnects and carries on from 64 packets before the last confirmed one, without the start packet, up to 5 times and while the watch's time limit (100 s stock, 200 s ours) has 15 s left. Nothing else is sent to the watch on those reconnections. Since build 66 it first checks the watch is still in the update (our firmware's status `60`; the stock firmware's update-screen link setting), and stops if it restarted. See [[BLE Protocol]].
- **Pace (build 66):** the vendor app's pace (1 ms after each confirmation) for the stock firmware; 15 ms between packets for ours, whose 60 ms link and 8-packet receive buffer overflowed unpaced.
- **RetroWatch running** (2026-12-16; its update path used on the watch 2026-12-17): its state (on trial, kept, stuck), **Keep RetroWatch**, **Go back**, and, once kept, **Send an update**: the app asks RetroWatch to free and erase its other bank (`6D`, progress shown), then sends the image as usual. Flash backup and chip IDs as for the dumper.
- **Dumper running** (device info version 1):
  - restore status, with a **Back to stock** restart once the restore is done;
  - **Read the flash**: 4 KB at a time, each checked against the dumper's CRC and retried up to 4 times. The copy is kept in the app's private storage with its SHA-256; **Save a copy** exports it;
  - chip and flash IDs;
  - pin snapshot, and a pin watch that names each pin that changed (for finding the buttons);
  - I²C scan and register reads on any pin pair (pins typed as `PB3`);
  - analog registers.
- **Dumper stuck** (restore failed, the dumper takes updates): the same image sender as a rescue path. It checks the image fits before the dumper.
- Safety in the app:
  - Dumper opcodes only go out while the watch reports version < 100.
  - Device info is forgotten on every disconnect, so a stale reply can't make the stock firmware look like the dumper.
  - After a complete transfer, or when the update service is missing, the next connection clears Android's cached service list (the hidden `BluetoothGatt.refresh()`), because the address stays the same. Not otherwise: a full re-read is the phase the watch is worst at.
  - An update waits for the link to settle on the watch's own slow setting (interval ≥ 50 ms, up to 30 s), then 3 s of quiet (build-52+). See [[BLE Protocol]].
- **End a stuck update** (stock firmware, build-48+): sends an end packet, which restarts a watch left on its update screen. The update is short of its packets, so the watch comes back on the firmware it had. It waits for the slow setting too (build-52+).
- **Bluetooth log** (build-51+), at the bottom: the last 400 link events with times, and **Copy log**. It records:
  - link up/down with Android's status (8 = the watch went silent, 19 = the watch hung up, 22 = the phone did);
  - connection parameters whenever they change;
  - MTU, and whether the update service was found;
  - refused writes with Android's code (201 busy);
  - transfer progress every 32 packets.
- Unit tests: `TelinkOta`, `FirmwareImage`, `Dumper` (protocol module). The image tests run the packets through a model of the watch's update code. Its CRC is computed with the SDK's own table, and its vectors come from `pack.py`.

## Build
```powershell
cd android                       # from the repo folder
.\gradlew :protocol:test        # no Android SDK needed
.\gradlew :app:testDebugUnitTest # battery forecast tests
.\gradlew :app:assembleDebug    # needs the Android SDK
```
The SDK lives at `%USERPROFILE%\Android\Sdk`. `android/local.properties` (not in git) points at it.

## Status
- [x] Protocol module + tests pass (11 tests)
- [x] App compiled (`app/build/outputs/apk/debug/app-debug.apk`)
- [x] Installed on the phone (Android 16, HyperOS). HyperOS needs **Developer options → Install via USB** and a tap on the phone for every adb install
- [x] ✅ 2026-12-12: pairs and connects. On connect it set the clock and read firmware 2806 and battery 39 %. Vibrate, the test notification and a real **WhatsApp** notification all reached the watch
- [x] Weather sends from IPMA (✅ 2026-12-12: the packets went out, the card shows the report)
- [x] ✅ Weather shows on the watch's screen
- [x] Self-update built. First release **build-13** published 2026-12-13 and ✅ installed by the phone from build 5
- [x] ✅ 2026-12-13: history sync on the phone. `0F 03` = data for today and yesterday; the 12:15 slot decoded to heart rate 75, blood pressure 117/73, SpO₂ 98 %, as shown in the app
- [ ] Find phone: built and unit-tested, not yet tried on the phone (2026-12-13: couldn't be tried, the watch wasn't connected)
- [ ] Appearance screen (build-26, modelled on Morphe's: theme mode, colour style and accent, pure black, outlines, moving backgrounds, tilt parallax): built, not yet seen on the phone
- [ ] Pull down to refresh, which connects directly if the watch is away (build-25): built, not yet confirmed. The top pill reads "Connected · 93%"
- Music keys: the watch shows no music menu (2026-12-13), so they can't be tried. The handling stays in case it turns up
- [x] ✅ 2026-12-13: 12-hour clock setting and a watch alarm work on the watch
- [ ] Other watch settings: built and unit-tested, not yet checked on the watch
- [ ] Sleep as Android alarm: built, not yet tried
- [x] ✅ 2026-12-13: Measure now (build-22: auto measure every minute + live readings `38`; the watch ignores `14`). Also carried on after a dropped link
- [x] ✅ 2026-12-13: vibrate, test notification and Health Connect copy work
- [ ] Notification app switches: built, not yet tried
- [ ] Build-29, built, not yet tried: battery log (battery.db, every change + every 15 min while connected, 90 days), Watch tab → Battery: runs-out time, %/day, full-charge life (least-squares fit of the current discharge, or total drop / total time of earlier ones), day/week/month chart with dashed forecast and shaded charging, last 7 days used/charged. Unit tests in app/src/test (BatteryAnalysisTest)
- [ ] Firmware screen (Settings → Watch firmware, build-44): built and unit-tested, never used on a watch. See [[#Firmware screen]]
- [ ] Watch face colour (RetroWatch only, 2026-12-17): built, protocol tests check the preview against the firmware's frames; not yet installed on the phone
- [ ] Build-28, built, not yet tried: incoming calls on the watch (ringing-call notifications, which were dropped as "ongoing" before), reject key `1F` hangs up (needs ANSWER_PHONE_CALLS, Android 9+), Do Not Disturb respected (Ranking.matchesInterruptionFilter), low watch battery alert at 15% (re-arms at 30% or charging), CSV export of all slots (Phone tab → Your data)
