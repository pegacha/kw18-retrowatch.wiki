# K18 watch revival

A Casio-look retro smartwatch ("K18", advertises as **KW18**). It became e-waste once the vendor app (AdorHealth) and its server died.

**Goal:** our own **firmware** and our own **Android app**, built together. A small PC tool comes first, to test features.

## Status
- [x] Chip identified: **Telink TLSR82xx** → [[Hardware]]
- [x] Vendor app decompiled, BLE protocol mapped → [[Vendor App (AdorHealth)]], [[BLE Protocol]]
- [x] PC test tool written (`tools/k18tool`) → [[Tools and Setup]]
- [x] PC tool talks to the real watch: time, device info, activity, battery, vibrate and text notifications all ✅
- [ ] **Back up the stock firmware** (needs hardware) → [[Firmware Backup]]
- [ ] Custom firmware → [[Roadmap]]
- [x] Android app v0.1 works on the phone: pairing, clock, vibrate, notification forwarding, weather → [[Android App]]

## Notes
- [[Hardware]]: chip, GATT services, what's inside
- [[BLE Protocol]]: every command and reply we know
- [[Vendor App (AdorHealth)]]: where things live in the decompiled app
- [[Firmware Backup]]: why it needs the SWS pin, and how
- [[Tools and Setup]]: installed tools, how to run k18tool
- [[Android App]]: the RetroWatch app, its structure and how to build it
- [[Roadmap]]: phases and next steps
- [[Log]]: dated findings

## Where things are
- Code repo (git): `C:\Users\Pegacha\Desktop\Henrique\K18` → GitHub `pegacha/k18-retrowatch` (public), kept in sync
- GitHub wiki: a copy of these notes, published with `tools/sync_wiki.py`
- These notes: `HenriqueNotas\K18`
