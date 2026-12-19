<p align="center">
  <img src="docs/assets/icon.png" alt="NOOP" width="88">
</p>

<h1 align="center">NOOP</h1>

<p align="center"><b>Your strap. Your data. Your machine. Offline, on-device, no cloud.</b></p>

NOOP reads a WHOOP 4.0, 5.0 or MG strap you own directly over Bluetooth and keeps everything in a local database on your device. No account, no server, no telemetry. It runs on iPhone, Mac and Android.

<p align="center">
  <img src="docs/assets/shot-today.png" alt="Today" width="200">
  <img src="docs/assets/shot-menu.png" alt="The + menu: Add Activity, Strength Trainer, Start Activity" width="200">
  <img src="docs/assets/shot-strength.png" alt="Strength Trainer, live" width="200">
  <img src="docs/assets/shot-sleep.png" alt="Sleep" width="200">
</p>
<p align="center"><sub>Today, the + menu, Strength Trainer and Sleep on iPhone, with demo data.</sub></p>

## This fork

A personal build of [ParthJadhav/noop](https://github.com/ParthJadhav/noop). `main` here is upstream `main` plus the pull requests below, merged so they all run together.

| Change | Upstream PR |
|---|---|
| New theme: one dark sheet, glass tiles, dial gauges | [#9](https://github.com/ParthJadhav/noop/pull/9) |
| Onboarding fixes | [#8](https://github.com/ParthJadhav/noop/pull/8) |
| Start Activity, Strength Trainer and mark sliders | [#13](https://github.com/ParthJadhav/noop/pull/13) |
| Copy: two sentences at most | [#11](https://github.com/ParthJadhav/noop/pull/11) |
| Scroll stutter fix on Trends and Sleep | [#12](https://github.com/ParthJadhav/noop/pull/12) |
| Charts: honest gaps, weekly averages, a Deep Timeline that reads | [#14](https://github.com/ParthJadhav/noop/pull/14) |
| Soft light theme with dark mode, and a new app icon | [#15](https://github.com/ParthJadhav/noop/pull/15) |
| Android: WHOOP 5/MG history decoding | [#10](https://github.com/ParthJadhav/noop/pull/10) |
| Apple Health sleep export, by BLABLA1000gg | [#4](https://github.com/ParthJadhav/noop/pull/4) |
| Garmin export import fix, by endvater | [#6](https://github.com/ParthJadhav/noop/pull/6) |

Releases, the wiki and the issue tracker live upstream.

## Built on top of geniuses

This fork only adds to work other people did first:

- **NoopApp**, the original developer, who built NOOP.
- **[ParthJadhav](https://github.com/ParthJadhav/noop)**, who recovered the source and keeps the project alive.
- **[johnmiddleton12/my-whoop](https://github.com/johnmiddleton12/my-whoop)**, the WHOOP 4.0 Bluetooth protocol work that `WhoopProtocol` and `WhoopStore` are adapted from.
- **[b-nnett/goose](https://github.com/b-nnett/goose)**, the WHOOP 5.0 / MG protocol documentation.
- **[GRDB.swift](https://github.com/groue/GRDB.swift)** and **[ZIPFoundation](https://github.com/weichsel/ZIPFoundation)**.
- Everyone who has sent a pull request upstream.

Full credits are in [`ATTRIBUTION.md`](ATTRIBUTION.md).

## Build

```bash
brew install xcodegen && xcodegen generate && open Strand.xcodeproj
```

Run the `Strand` scheme for Mac or `NOOPiOS` for iPhone. For Android:

```bash
cd android && ./gradlew :app:assembleDebug
```

More in [`docs/IOS.md`](docs/IOS.md), [`docs/ANDROID.md`](docs/ANDROID.md) and [`docs/PROTOCOL.md`](docs/PROTOCOL.md).

## Notices

- Independent and unofficial. Not affiliated with, endorsed by, or connected to WHOOP, Inc.
- Not a medical device. Its numbers are approximations, not medical advice. See [`DISCLAIMER.md`](DISCLAIMER.md).
- [PolyForm Noncommercial 1.0.0](LICENSE), Copyright 2026 NoopApp. Free for personal and other non-commercial use.
