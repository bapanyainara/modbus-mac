<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/kujang-horizontal-on-dark.png">
    <img src="docs/assets/kujang-horizontal.png" alt="Kujang" width="260">
  </picture>
</p>

<h1 align="center">
  <img src="docs/assets/modbus-mac-appicon.png" alt="" width="72"><br>
  Kujang Modbus
</h1>

<p align="center">
  <b>A native, open-source Modbus TCP/RTU/ASCII master and slave simulator for macOS.</b><br>
  TCP · RTU · ASCII · Read / write · Polling · Slave simulator — built on <a href="https://libmodbus.org">libmodbus</a> (LGPL-2.1-or-later).
</p>

<p align="center">
  <a href="https://github.com/bapanyainara/modbus-mac/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/bapanyainara/modbus-mac/ci.yml?branch=main&label=CI&logo=github"></a>
  <a href="LICENSE"><img alt="License: GPL-3.0" src="https://img.shields.io/badge/license-GPL--3.0-6F58B8"></a>
  <img alt="macOS 14+" src="https://img.shields.io/badge/macOS-14%2B-2C6FA0?logo=apple">
  <img alt="Universal" src="https://img.shields.io/badge/Apple%20Silicon%20%2B%20Intel-universal-1A7A70">
  <img alt="Swift 6" src="https://img.shields.io/badge/Swift-6-C05228?logo=swift&logoColor=white">
  <img alt="libmodbus 3.2.0" src="https://img.shields.io/badge/libmodbus-3.2.0-8A6A10">
  <img alt="Status" src="https://img.shields.io/badge/status-pre--alpha-B84460">
</p>

---

> **Status: pre-alpha.** The specification is complete ([docs/](docs/)); application code has not been written yet. Features below are the planned scope with their target release. Star/watch the repo to follow along.

**Ringkasan (Bahasa Indonesia).** Kujang Modbus adalah aplikasi macOS native dan open-source untuk Modbus: master TCP (profil, unit ID, kode fungsi 01–06 dan 15–16, tabel register/coil bertipe, polling, ekspor CSV), kemudian master RTU/ASCII melalui adapter USB–RS-485, dan simulator slave (TCP pada port 1502, lalu serial) — dibangun di atas libmodbus (LGPL-2.1-or-later), sementara aplikasinya berlisensi GPL-3.0. Cocok untuk insinyur otomasi, integrator, pengembang perangkat, dan mahasiswa pengguna Mac. Rilis awal berupa DMG di GitHub Releases yang belum dinotarisasi (proyek belum memiliki akun Apple developer) — lihat langkah *Install* di bawah. Target jangka panjang: Mac App Store.

Most desktop Modbus tools run only on Windows. **Kujang Modbus** brings a calm, keyboard-friendly, dark-mode-aware workbench to the Mac — for automation engineers, integrators, device developers and students.

## Features

| | Feature | Release |
|---|---|---|
| 🔌 | **Connection profiles** — TCP host/port 502, unit ID, timeouts | v0.1 |
| 📋 | **Read** coils and registers (FC 01–04) with polling | v0.1 |
| 🔢 | **Honest addresses** — 0-based and 0/1/3/4xxxx notation, plus word-order views | v0.1 |
| ✏️ | **Write** (FC 05, 06, 15, 16) with a confirmation sheet | v0.1 |
| 📄 | **CSV export** & activity log with raw PDU inspector | v0.1 |
| 📎 | **RTU and ASCII masters** via USB–RS-485 (`/dev/cu.*`) | v0.2 |
| 🧪 | **TCP slave simulator** on unprivileged port 1502 (not 502) | v0.2 |
| 🧵 | **Serial slave** | v1.0 |
| 🌗 | Light & dark mode (Nara Pastel), VoiceOver, keyboard; English & Bahasa Indonesia | v0.1 / v1.0 |

See the [roadmap](docs/ROADMAP.md).

## Requirements

- macOS 14 Sonoma or later, Apple Silicon or Intel
- For RTU/ASCII (v0.2): a USB–RS-232 or USB–RS-485 adapter that appears as `/dev/cu.*`. Adapter support on macOS is uneven; none are claimed as tested yet.

## Install

DMGs will be published on [GitHub Releases](https://github.com/bapanyainara/modbus-mac/releases) starting with v0.1.

> **Unsigned build notice.** The project has no Apple developer account yet, so release builds will be **ad-hoc signed and not notarized**. macOS Gatekeeper will refuse to open the app the first time. Check the SHA-256 checksum from the release notes, then use one of the options below. If you prefer, [build from source](#build-from-source) instead.

1. Verify the download: `shasum -a 256 Kujang-Modbus-*.dmg` and compare with the release notes.
2. Open the DMG and drag **Kujang Modbus** to *Applications*.
3. Open the app once. macOS reports that it cannot verify the app. Click **Done** (or **OK**).
4. Allow it:
   - **macOS 15 Sequoia and later:** open *System Settings › Privacy & Security*, scroll to *Security*, click **Open Anyway** next to the Kujang Modbus message, and confirm with your password. (The old Control-click › Open shortcut no longer works on macOS 15.)
   - **macOS 14 Sonoma:** Control-click the app in *Applications*, choose **Open**, then **Open** again. *Open Anyway* in System Settings also works.
   - **Terminal alternative (any version):**
     ```bash
     xattr -dr com.apple.quarantine "/Applications/Kujang Modbus.app"
     ```

You only need to do this once per downloaded version. Developer ID signing and notarization will follow once the project has its own Apple developer account. The **Mac App Store** is the long-term goal. A Homebrew cask may come later.

The in-app slave (v0.2) listens on port **1502** by default. macOS does not allow an unprivileged process to bind the registered Modbus port 502; the app will refuse that port rather than escalate.

## Build from source

Prerequisites: Xcode 16+ (Swift 6), plus the tools needed to build libmodbus (CMake or autotools; Ninja recommended).

```bash
brew install cmake ninja
git clone https://github.com/bapanyainara/modbus-mac.git
cd modbus-mac
./scripts/bootstrap.sh        # clones libmodbus at the pinned tag, builds a universal
                              # dynamic CLibmodbus.xcframework and the unit-test server
open KujangModbus.xcodeproj   # build & run the "Kujang Modbus" scheme
```

> The bootstrap script and Xcode project are part of the v0.1 work and are not in the repository yet. The planned build is described in [docs/SAD.md](docs/SAD.md) §7. libmodbus is shipped as a dylib so you can relink against a modified build (LGPL-2.1-or-later).

```bash
./scripts/run-test-servers.sh start
swift test --package-path Packages/ModbusKit
./scripts/run-test-servers.sh stop
```

Architecture: libmodbus (C) → `ModbusKit` (Swift actors, async/await) → view models → SwiftUI. Details in [docs/SAD.md](docs/SAD.md).

## Documentation

| Document | |
|---|---|
| [PRD](docs/PRD.md) | Vision, personas, features (MoSCoW), release plan |
| [SRS](docs/SRS.md) | Functional & non-functional requirements, GPL/LGPL compliance, traceability |
| [SAD](docs/SAD.md) | Architecture, concurrency, build, CI |
| [UI/UX spec](docs/UI-UX-SPEC.md) | Screens and Nara Pastel tokens |
| [Test plan](docs/TEST-PLAN.md) | Test cases mapped to requirements |
| [Roadmap](docs/ROADMAP.md) | Milestones and later ideas |
| [Specification PDF](docs/Kujang-Modbus-Specification.pdf) | All of the above in one document |

## Contributing

Contributions are welcome — code, tests, Bahasa Indonesia translations and interop reports with real devices. Please read [CONTRIBUTING.md](docs/CONTRIBUTING.md). Safety first: test against libmodbus's unit-test server or other test slaves, never live plants.

## License & credits

**Kujang Modbus** is free software, licensed under the **GNU General Public License v3.0 or later** — see [LICENSE](LICENSE).

This application is built on **[libmodbus](https://github.com/stephane/libmodbus)**, © Stéphane Raimbault and contributors, used under the terms of the **GNU LGPL 2.1 or later**. Kujang ships libmodbus as a dynamic library so that you can replace it with a modified build. Kujang Modbus is an independent project and is not affiliated with or endorsed by the libmodbus project.

Other components: Inter, Plus Jakarta Sans and JetBrains Mono fonts (SIL OFL 1.1). Full notices will live in `THIRD_PARTY_NOTICES.md` and the app's *About › Acknowledgements*.

Modbus is a trademark of Schneider Electric, licensed to the Modbus Organization. Modbus Poll, Wireshark and other names are trademarks of their respective owners.

---

<p align="center">
  Part of <b><a href="https://kujang.org">Kujang</a></b> — open-source Industrial IoT &amp; Automation apps for macOS ·
  <a href="https://github.com/bapanyainara/iec61850-mac">iec61850-mac</a> ·
  <a href="https://github.com/bapanyainara/iec104-mac">iec104-mac</a> ·
  <a href="https://github.com/bapanyainara/plc-editor-mac">plc-editor-mac</a><br>
  Made by <a href="https://github.com/bapanyainara">Alli Nur Magribi</a>
</p>
