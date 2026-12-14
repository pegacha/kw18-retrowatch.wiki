# KW18 watch revival

<p align="center"><img src="https://raw.githubusercontent.com/pegacha/kw18-retrowatch/main/docs/kw18.png" alt="The KW18: a square, Casio-style smartwatch in silver metal on a steel link bracelet" width="220"></p>

A Casio-look retro smartwatch, the **KW18** (also the name it advertises over Bluetooth). It became e-waste once the vendor app (AdorHealth) and its server died.

**Goal:** our own **firmware** and our own **Android app**, built together. A small PC tool comes first, to test features.

## Status
- [x] Chip identified: **Telink TLSR8232** → [[Hardware]]
- [x] Vendor app decompiled, BLE protocol mapped → [[Vendor App (AdorHealth)]], [[BLE Protocol]]
- [x] PC test tool written (`tools/kw18tool`) → [[Tools and Setup]]
- [x] PC tool talks to the real watch: time, device info, activity, battery, vibrate and text notifications all ✅
- [ ] **Back up the stock firmware** → [[Firmware Backup]]. SWS is stuck; a BLE [[Dumper Firmware]] is built and tested on the PC, not yet run on hardware
- [ ] Custom firmware → [[Roadmap]]
- [x] Android app v0.1 works on the phone: pairing, clock, vibrate, notification forwarding, weather → [[Android App]]

## Notes
- [[Hardware]]: chip, GATT services, what's inside
- [[BLE Protocol]]: every command and reply we know
- [[Vendor App (AdorHealth)]]: where things live in the decompiled app
- [[Firmware Backup]]: the routes to a backup (SWS pin, BLE dumper)
- [[Dumper Firmware]]: our small firmware that restores the stock one, then dumps and probes over BLE
- [[Tools and Setup]]: installed tools, how to run kw18tool
- [[Android App]]: the RetroWatch app, its structure and how to build it
- [[Roadmap]]: phases and next steps
- [[Log]]: dated findings

## Where things are
- Code: GitHub `pegacha/kw18-retrowatch` (public)
- GitHub wiki: a copy of these notes, published with `tools/sync_wiki.py`
- These notes: an Obsidian vault kept off GitHub; `tools/sync_wiki.py` finds it through `.vault-path`
