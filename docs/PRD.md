# Kujang Modbus — Product Requirements Document (PRD)

| | |
|---|---|
| **Product** | Kujang Modbus (repository `bapanyainara/modbus-mac`) |
| **Owner** | Alli Nur Magribi — Industrial IoT Engineer (GitHub `bapanyainara`) |
| **Brand** | Kujang (kujang.org) — open-source Industrial IoT & Automation apps for macOS |
| **License** | GPL-3.0 (app) · built on libmodbus by Stéphane Raimbault (LGPL-2.1-or-later) |
| **Document version** | 0.1 (draft for review) · 30 Nov 2026 — first issue, written with the Kujang portfolio decisions already recorded on this date (distribution, signing, platform) |
| **Status** | Draft — planned product, no application code yet. Open questions are marked **[OQ-n]** and collected in §12 |

---

## 0. Executive summary

**English.** Kujang Modbus is a native, open-source macOS application (SwiftUI, macOS 14+, universal Apple Silicon + Intel) for talking Modbus to devices and for simulating them. It wraps the widely used C library *libmodbus* (LGPL-2.1-or-later) in a Swift package (`ModbusKit`) and gives Mac users a calm master and, later, a slave simulator: Modbus TCP first, then Modbus RTU and Modbus ASCII over USB–RS-485 adapters. The MVP (v0.1 "Lilit") is a solid TCP master — connection profiles, unit ID, function codes 01–06 and 15–16, a live register/coil table with typed views (uint16, int16, uint32, float with selectable word order), polling, activity log and CSV export — shipped as an ad-hoc-signed DMG on GitHub Releases (the project has no Apple developer account yet). v0.2 "Alur" adds RTU and ASCII serial, more function codes, and a TCP slave simulator (default listen port 1502, because TCP port 502 is privileged on macOS). v1.0 "Gulung" adds an RTU/ASCII slave, a multi-device workspace and Bahasa Indonesia localization. The long-term distribution target is the Mac App Store; a sandboxed edition would cover TCP master and the TCP simulator, while serial would stay in the direct-download edition until entitlements are proven. Because libmodbus is LGPL-2.1-or-later, the planned link is dynamic, so users can relink against a modified library; the app itself remains GPL-3.0. The project is also Alli's portfolio piece: it must actually build, be tested in CI against libmodbus's own test server, and comply cleanly with both licences.

**Bahasa Indonesia.** Kujang Modbus adalah aplikasi macOS native dan open-source (SwiftUI, macOS 14+, universal Apple Silicon + Intel) untuk berbicara Modbus dengan perangkat dan untuk mensimulasikannya. Aplikasi ini membungkus library C *libmodbus* (LGPL-2.1-or-later) yang sudah banyak dipakai ke dalam paket Swift (`ModbusKit`) dan memberi pengguna Mac master yang tenang serta, kemudian, simulator slave: Modbus TCP lebih dulu, lalu Modbus RTU dan Modbus ASCII melalui adapter USB–RS-485. MVP (v0.1 "Lilit") adalah master TCP yang solid — profil koneksi, unit ID, kode fungsi 01–06 dan 15–16, tabel register/coil langsung dengan tampilan bertipe (uint16, int16, uint32, float dengan urutan word yang dapat dipilih), polling, log aktivitas, dan ekspor CSV — dirilis sebagai DMG ber-tanda-tangan ad-hoc di GitHub Releases (proyek belum memiliki akun Apple developer). v0.2 "Alur" menambah serial RTU dan ASCII, lebih banyak kode fungsi, dan simulator slave TCP (port dengar bawaan 1502, karena port TCP 502 istimewa di macOS). v1.0 "Gulung" menambah slave RTU/ASCII, ruang kerja multi-perangkat, dan lokalisasi Bahasa Indonesia. Target distribusi jangka panjang adalah Mac App Store; edisi ber-sandbox akan mencakup master TCP dan simulator TCP, sementara serial tetap di edisi unduhan langsung sampai entitlement terbukti. Karena libmodbus berlisensi LGPL-2.1-or-later, tautan yang direncanakan bersifat dinamis agar pengguna dapat menautkan ulang ke library yang dimodifikasi; aplikasinya sendiri tetap GPL-3.0. Proyek ini juga menjadi portofolio Alli: harus benar-benar bisa di-build, diuji di CI terhadap server uji libmodbus, dan patuh pada kedua lisensi.

---

## 1. Vision

> *A calm, trustworthy Modbus workbench that feels at home on a Mac — sharp and precise like the kujang blade it is named after.*

Engineers who commission, test or study Modbus devices should not need a Windows VM to read a holding register or to stand up a small slave. Kujang Modbus brings a native, keyboard-friendly, dark-mode-aware tool to macOS, built on a library already used in many products, and published openly so others can learn from it and extend it.

---

## 2. Problem statement

1. **Platform gap.** The widely used Modbus desktop tools we could verify (Modbus Poll / Modbus Slave, and most commercial scanners) run on Windows. Mac-based automation engineers use virtual machines or borrowed laptops. Serial RTU through a VM and a USB–RS-485 adapter is especially awkward.
2. **Learning barrier.** Modbus is simple, but address conventions (0-based protocol addresses versus 1-based 0xxxx/1xxxx/3xxxx/4xxxx notation), word order for 32-bit values, and exception codes are easy to get wrong. Students lack a free Mac tool that *shows* both views and lets them practise against a simulated slave.
3. **Integration friction.** Integrators often only need to *quickly* verify a drive, meter or PLC: is TCP port 502 open, do holding registers match the map, can a coil be written safely? Heavyweight suites are overkill and typically licensed per seat.
4. **No native wrapper.** libmodbus provides a C API used on macOS, but no first-class Swift API. A well-tested `ModbusKit` Swift package is itself valuable to the community.

---

## 3. Target users and personas

| ID | Persona | Context | Key needs | Frustrations today |
|---|---|---|---|---|
| P1 | **Rani — Automation / SCADA engineer** (6 years) | Commissions VFDs, meters and RTUs from a MacBook | Fast TCP connect, poll holding registers, write a coil with confirmation, CSV evidence | Runs a Windows VM; serial through the VM is unreliable |
| P2 | **Dimas — System integrator** | Ties multi-vendor Modbus devices into a gateway | Profiles for many unit IDs, mixed TCP and RTU, a slave to stub a missing device | Spreadsheets of register maps; per-seat licences |
| P3 | **Sari — Electrical / control-systems student** | Learns Modbus at university, has a MacBook Air | Free tool, a safe slave to practise against, explanations of addresses and function codes | No hardware; Windows-only tools |
| P4 | **Ben — Device firmware developer** | Develops a Modbus server (often with libmodbus) | Interop testing, exception behaviour, RTU timing, later a TCP slave to talk to | Must switch machines to test |
| P5 | **Recruiter / reviewer** (secondary) | Reviews Alli's portfolio | Clear README, screenshots, CI badges, architecture docs | — |

---

## 4. Goals and non-goals

### 4.1 Goals

- **G1** Provide a native macOS Modbus TCP master covering the common function codes, a typed register/coil table, polling, writes with confirmation, and CSV export — backed by libmodbus's real APIs.
- **G2** Provide Modbus RTU and Modbus ASCII masters over a user-selected USB serial adapter, and a slave simulator (TCP first, then serial) so users can practise and stub devices.
- **G3** Make addressing honest: both 0-based protocol addresses and the common 1-based 0xxxx / 1xxxx / 3xxxx / 4xxxx notation, plus clearly labelled word order for 32-bit types.
- **G4** Be *buildable by anyone*: one documented command builds libmodbus as a universal XCFramework (dynamic, for LGPL relinking) and the app; CI proves it on every commit.
- **G5** Look and feel first-class on macOS: SwiftUI, light/dark, Nara Pastel theme, VoiceOver, keyboard navigation, English and Bahasa Indonesia.
- **G6** Comply fully with GPL-3.0 (app) and LGPL-2.1-or-later (libmodbus), with credit to Stéphane Raimbault.
- **G7** Reach the Mac App Store in the long term with a sandboxed edition, without compromising GPL compliance (see §4.3).

### 4.2 Non-goals

- **NG1** Not a SCADA HMI or historian — no process graphics, no alarm database, no long-term archival beyond CSV / session logs.
- **NG2** Not a certified protocol-conformance test tool.
- **NG3** No IEC 61850, IEC 60870-5-104 or DNP3 — those live in sibling Kujang apps (`iec61850-mac`, `iec104-mac`). No Modbus Plus, no J-Bus as a separate product mode.
- **NG4** No Windows/Linux builds of the app (the `ModbusKit` wrapper may be portable later, but that is not a goal).
- **NG5** No Mac App Store release in v0.x/v1.0. The App Store is the long-term target (G7, §4.3); the MVP ships as a DMG on GitHub Releases.
- **NG6** No cloud services, telemetry or accounts. The app works fully offline.
- **NG7** Not a claim that every USB–RS-485 chipset works on macOS. Compatibility is documented only after lab testing.
- **NG8** Modbus/TCP Security (TLS, typically port 802) is not in the v0.1–v1.0 plan: libmodbus does not provide that profile, and this project will not invent a stack for it without an explicit later decision **[OQ-15]**.

### 4.3 Distribution and signing strategy (decided 2026-11-30, portfolio-wide)

| Stage | Channel | Signing | Feature set |
|---|---|---|---|
| MVP v0.1 → v1.0 | DMG on GitHub Releases | **Ad-hoc signed, not notarized** — the project has no Apple developer account yet. README documents the Gatekeeper bypass and publishes SHA-256 checksums; building from source is always possible. | Full ("Direct edition"): TCP master, (from v0.2) RTU/ASCII master and TCP slave, (from v1.0) serial slave |
| When a Kujang-owned Apple Developer Program account exists | DMG, Developer ID signed + notarized; optional Homebrew cask | Developer ID + Hardened Runtime + notarization | Full. Binding TCP port 502 still requires privilege on macOS, so the simulator keeps 1502 as the supported default; a helper to bind 502 is a later option, not a v1.0 commitment |
| Long-term target | **Mac App Store** ("App Store edition") | Apple distribution signing, App Sandbox | TCP master, TCP slave on an unprivileged port (1502), CSV export. **Serial** is included only if App Sandbox serial/USB entitlements prove sufficient; otherwise it stays in the Direct edition. |

Design considerations for the App Store edition:
- **App Sandbox:** network client (and network server for the simulator); user-selected file access for CSV and maps; security-scoped bookmarks. Serial may need `com.apple.security.device.serial` — **[OQ-10]**.
- **Licensing:** Apple's App Store terms are widely considered to conflict with GPLv3. libmodbus's LGPL-2.1-or-later is easier to combine with a store build than a GPL library, but *Kujang's own* GPL-3.0 still needs a solution (a GPLv3 §7 additional permission, or a separately licensed edition). See **[OQ-18]** and **[OQ-19]**.
- Homebrew cask is optional and comes later.

---

## 5. Competitive landscape

Only tools whose existence and platform we could verify from public sources are listed. Pricing is intentionally **not** stated.

| Tool | Publisher / license | Platform | Relevant capabilities (public sources) | Kujang Modbus position |
|---|---|---|---|---|
| **libmodbus examples and tests** | Stéphane Raimbault, LGPL-2.1-or-later | Linux, macOS, Windows, others (C library / CLI) | TCP and RTU master and slave, common function codes | Foundation layer. Kujang adds the UI, a Swift API and commissioning workflows. |
| **QModMaster** (and related Qt tools such as QModBus) | Community, GPL (SourceForge / GitHub) | Linux and Windows (Qt) | TCP/RTU master, register table, plots in some forks | Closest open-source desktop peer. Kujang differentiates with a native macOS UI, a reusable Swift package, tests and CI, and an in-app slave. |
| **Modbus Poll / Modbus Slave** | Witte Software (commercial) | Windows | Widely used master and slave simulators, many data types | Reference professional tools. Kujang targets Mac users and learners, free and open source; it does not try to match every power-user feature in v1.0. |
| **pymodbus** | Community, BSD-style | Any OS with Python | Master and slave, TCP/RTU/ASCII, a large function-code set | Complement for scripts. Kujang is a native desktop app, not a Python library. |
| **Wireshark** | Wireshark Foundation, GPLv2 | macOS, Windows, Linux | Dissects Modbus/TCP (and RTU with the right capture) passively | A complement, not a competitor. Kujang can later export a pcap (post-1.0 "Could"). |

---

## 6. User stories

Format: *As a ⟨persona⟩, I want ⟨capability⟩ so that ⟨value⟩.* Each story maps to features in §7.

| ID | Story | Feature(s) |
|---|---|---|
| US-01 | As Rani, I want to save a TCP profile (host, port, unit ID, timeouts) so that I can reconnect in one click. | F-01 |
| US-02 | As Rani, I want to read holding registers and coils into a table I can poll, so that I can watch a drive while I commission it. | F-02, F-03, F-04 |
| US-03 | As Sari, I want to switch the address display between 0-based and 4xxxx notation, and see the function code used, so that I learn the map. | F-05, F-23 |
| US-04 | As Dimas, I want to view four registers as a float with a chosen word order (ABCD / DCBA / BADC / CDAB) so that I can match a vendor manual. | F-06 |
| US-05 | As Rani, I want to write a single register or coil with a confirmation sheet so that I do not nudge a live output by accident. | F-07 |
| US-06 | As Dimas, I want a CSV of the table and the request log as commissioning evidence. | F-09 |
| US-07 | As Rani, I want to talk RTU or ASCII on a USB–RS-485 adapter with configurable baud, parity and RS-485 RTS, so that I can reach a serial meter. | F-10 |
| US-08 | As Ben, I want Report Slave ID and Mask Write Register, and a raw-request escape hatch, so that I can test less common functions. | F-11 |
| US-09 | As Sari, I want to start a TCP slave from a register map and connect to it from the same app so that I can practise without hardware. | F-13 |
| US-10 | As Dimas, I want an RTU slave on a second serial port so that I can stub a device in a lab loop. | F-14 |
| US-11 | As any user, I want light/dark mode, keyboard and VoiceOver. | F-20, F-21 |
| US-12 | As an Indonesian student, I want the UI in Bahasa Indonesia. | F-22 |
| US-13 | As a reviewer, I want to build from a clean clone with one script and see green CI. | F-24 |

---

## 7. Feature list (MoSCoW)

| ID | Feature | Description | MoSCoW | Release |
|---|---|---|---|---|
| F-01 | Connection profiles | TCP: host, port (default 502 for the master *client*), unit ID (1–247, plus 0 for broadcast where the function allows), connect and response timeouts, notes. Serial (v0.2): device `/dev/cu.*`, baud, parity, data/stop bits, RS-485 RTS mode if the adapter exposes it. Secrets, if any, in Keychain. JSON import/export. | Must | v0.1 (TCP) / v0.2 (serial) |
| F-02 | TCP master session | Connect/disconnect, connection state, auto-reconnect option. Client connections to port 502 do not require privilege. | Must | v0.1 |
| F-03 | Read functions | FC 01 Read Coils, 02 Read Discrete Inputs, 03 Read Holding Registers, 04 Read Input Registers, with user-chosen start address and quantity (within the Modbus limits implemented by libmodbus). | Must | v0.1 |
| F-04 | Polling / watch | Periodic read of a selected range or a watch list, with a configurable interval, stale detection, and coalesced UI updates. | Must | v0.1 |
| F-05 | Address display | Toggle and side-by-side display of 0-based protocol addresses and 1-based data-model notation (0xxxx coils, 1xxxx discrete inputs, 3xxxx input registers, 4xxxx holding registers). The on-the-wire address is always the 0-based value sent by libmodbus. | Must | v0.1 |
| F-06 | Typed views | Interpret registers as uint16, int16, uint32, int32, IEEE-754 float32, and hex; word order ABCD / DCBA / BADC / CDAB for 32-bit types (libmodbus helpers plus explicit swaps). Bit views for coils. | Must | v0.1 |
| F-07 | Write functions | FC 05 Write Single Coil, 06 Write Single Register, 15 Write Multiple Coils, 16 Write Multiple Registers, with a confirmation sheet previewing unit ID, address (both notations), function code and value. Production profiles: second confirm and a persistent banner. | Must | v0.1 |
| F-08 | Exception handling | Surface Modbus exception codes (01 illegal function, 02 illegal data address, 03 illegal data value, 04 slave device failure, …) and libmodbus transport errors as labelled errors, never as a hang or a crash. | Must | v0.1 |
| F-09 | CSV export & activity log | Export the table and a request/response log (function code, address, quantity, exception or values, raw PDU hex) as UTF-8 RFC 4180 CSV. | Must | v0.1 |
| F-10 | RTU and ASCII master | Modbus RTU and Modbus ASCII over a user-selected `/dev/cu.*`, using libmodbus's serial backends, including CRC/LRC handling in the library. | Should | v0.2 |
| F-11 | Additional function codes | FC 22 Mask Write Register, 23 Read/Write Multiple Registers, 17 Report Slave ID, as provided by libmodbus. FC 43/14 Read Device Identification via `modbus_send_raw_request` if the library has no typed helper — **[OQ-16]**. | Should | v0.2 |
| F-12 | Raw request | An advanced escape hatch to send a user-supplied PDU (libmodbus `modbus_send_raw_request` / `_tid`) and display the response. Confirmation required. | Could | v0.2 |
| F-13 | TCP slave simulator | A libmodbus mapping (`modbus_mapping_new_start_address`) edited as a register/coil map; listen on a configurable interface and **unprivileged** port (default **1502**). Bind of port 502 is refused with an explanation (SRS §6.1). Started only by an explicit user action. Optional per-address "fail with exception N" behaviour. | Should | v0.2 |
| F-14 | Serial slave | RTU or ASCII slave on a user-selected serial device, same map editor as the TCP slave. | Should | v1.0 |
| F-20 | Appearance | Light/dark/system via Nara Pastel; adjustable table density. | Must | v0.1 |
| F-21 | Accessibility | VoiceOver, full keyboard, colour never the only signal. | Must | v0.1 |
| F-22 | Localization | English (base) and Bahasa Indonesia via String Catalogs. | Should (id) | strings ready v0.1, id complete v1.0 |
| F-23 | Learning aids | Inline glossary for function codes, exception codes, address notations and word order. | Could | v0.2 |
| F-24 | Reproducible build & CI | `scripts/build-libmodbus.sh` → dynamic universal XCFramework; SPM package; GitHub Actions on macOS 15; tests against libmodbus's unit-test server. | Must | v0.1 |
| F-25 | Multi-device workspace | Several concurrent master sessions (and the local slave) in tabs/windows. | Could | v1.0 |
| F-26 | PCAP export | Save observed TCP (and later serial) frames as pcap for Wireshark. | Could | post-1.0 |
| F-27 | Bind port 502 via a helper | Optional privileged helper so the simulator can listen on the registered Modbus port | Could | post-1.0 / when a developer account exists |
| F-28 | Modbus/TCP Security (TLS, port 802) | — | Won't (this release line) unless OQ-15 changes it | Not provided by libmodbus |
| F-29 | Mac App Store edition | Sandboxed TCP master + TCP slave on 1502; serial only if entitlements allow | Could (long-term target) | Future |
| F-30 | Notarized Developer ID release + Homebrew cask | Signed/notarized DMG; optional cask | Should | when developer account exists |

---

## 8. Success metrics

| Metric | Target | How measured |
|---|---|---|
| Build reproducibility | Clean clone → app built with one script on macOS 15 runners; CI green ≥ 95 % of main-branch runs | GitHub Actions history |
| Interop coverage | v0.1: all master test cases pass against the libmodbus unit-test server; v1.0: ≥ 3 vendor devices or third-party slaves verified (community reports) **[OQ-6]** | TEST-PLAN interop matrix |
| Performance | Poll 125 holding registers at 10 Hz on loopback without falling behind; UI hitch < 100 ms | Benchmarks in CI + manual |
| Stability | 0 known crash bugs at release; 8-hour soak with polling and a local slave, memory growth < 50 MB | Soak test TC-NFR |
| Adoption (portfolio) | 100 GitHub stars and 10 external issues/PRs within 6 months after v1.0 | GitHub insights |
| Learning value | With the test server started via `scripts/run-test-servers.sh`, a new user performs connect → read → write in ≤ 5 minutes | Hallway test with 3 students |
| Accessibility | All primary flows completable with VoiceOver and keyboard only | Manual audit checklist |

---

## 9. Release plan

Implementation of this product is planned to follow the current focus on `iec61850-mac`. Dates below are indicative placeholders only.

### MVP — v0.1 "Lilit" (TCP master core)

Scope: F-01 (TCP), F-02 – F-09, F-20, F-21, F-24; English UI with all strings in a String Catalog.

Exit criteria: all v0.1 test cases in TEST-PLAN pass in CI against the libmodbus unit-test server (or an equivalent example slave); universal binary; **ad-hoc signed, non-notarized DMG** on GitHub Releases with SHA-256 and Gatekeeper instructions.

### v0.2 "Alur" (serial master and TCP slave)

Scope: F-01 (serial), F-10, F-11, F-12, F-13, F-23.

Exit criteria: RTU/ASCII tests pass on a pty pair or a lab adapter; TCP slave on 1502 answers the in-app master and the libmodbus test client; port 502 bind is refused cleanly.

### v1.0 "Gulung" (workbench)

Scope: F-14 serial slave, F-22 complete, F-25; documentation section on kujang.org. Still an ad-hoc-signed DMG unless a Kujang-owned developer account exists (then F-30).

Exit criteria: full regression green; soak passed; Bahasa Indonesia complete; accessibility audit passed.

### Future (not scheduled)

F-26 PCAP, F-27 port-502 helper, F-29 App Store edition, F-30 notarized releases. F-28 remains a non-goal unless OQ-15 changes it.

```mermaid
gantt
    title Kujang Modbus release plan (indicative)
    dateFormat  YYYY-MM-DD
    todayMarker off
    axisFormat  %b %Y
    section v0.1 TCP master
    ModbusKit + XCFramework build     :a1, 2027-06-07, 21d
    Read, types, poll, write, CSV     :a2, after a1, 28d
    section v0.2 Serial + slave
    RTU/ASCII master                  :b1, after a2, 21d
    TCP slave on 1502 + extra FCs     :b2, after a2, 28d
    section v1.0
    Serial slave + l10n               :c1, after b2, 28d
```

Dates are indicative and assume work starts after the current `iec61850-mac` focus; Alli to confirm capacity and sequencing. **[OQ-3]**

---

## 10. Assumptions and dependencies

- libmodbus **v3.2.0** (latest tagged release at time of writing, 2 Jul 2026) is used, pinned by tag/commit; upgrades are deliberate. Licence: **LGPL-2.1-or-later**.
- The XCFramework is **dynamic** (`.dylib`) so LGPL relinking is practical; see SRS §7.
- TCP *clients* may connect to port 502 without privilege. TCP *servers* on macOS cannot bind port 502 without privilege; the simulator's supported default is 1502.
- Users who need RTU/ASCII have a USB serial adapter that appears as `/dev/cu.*`. Some chipsets have poor support on modern macOS / Apple Silicon; this is a risk, not a compatibility list. **[OQ-11]**

---

## 11. Risks

| Risk | Impact | Mitigation |
|---|---|---|
| LGPL relinking forgotten (static-only ship) | Licence defect | Dynamic XCFramework; notices explain how to replace the dylib; source archive includes the pinned libmodbus and the link flags (SRS §7) |
| GPL-3.0 app vs App Store terms | Store edition blocked | Decide OQ-18/19 early; libmodbus LGPL is not the hard part |
| USB–RS-485 support uneven on macOS | RTU unusable for some users | Document known-good adapters only after lab tests; keep TCP useful without serial |
| Writing a live coil from a laptop | Safety incident | Confirmation sheets, Production banner, CONTRIBUTING safety rule; CI uses loopback only |
| Address-notation confusion | Wrong register written | Always show both notations; confirmation sheet shows both and the function code |
| Unsigned MVP DMG blocked by Gatekeeper | Users give up | README bypass + checksums; notarize once a Kujang account exists |
| libmodbus behaviour on macOS serial | RTU timing bugs | pty tests in CI if possible; lab confirmation for v0.2 exit |

---

## 12. Open questions for Alli

| ID | Question |
|---|---|
| OQ-1 | **Resolved 2026-11-30 (portfolio).** Long-term target is the Mac App Store; the MVP ships as a DMG on GitHub Releases. Homebrew cask is optional/later. See §4.3. |
| OQ-2 | **Resolved 2026-11-30 (portfolio).** No developer account yet. MVP DMGs are ad-hoc signed with Gatekeeper bypass instructions. |
| OQ-3 | Available weekly capacity and target date for v0.1, and whether `modbus-mac` waits until `iec61850-mac` v0.1 (recommended) or is developed in parallel. The Gantt dates are placeholders. |
| OQ-6 | Open — not decided. Which real devices can be used for interop testing, and can results be published? |
| OQ-7 | **Proposed.** Bundle identifier `org.kujang.modbus`, display name "Kujang Modbus". Please confirm. |
| OQ-9 | **Resolved 2026-11-30 (portfolio).** Minimum macOS 14 Sonoma confirmed. |
| OQ-10 | Can a sandboxed App Store edition open user-selected USB serial devices reliably enough to ship RTU/ASCII in that edition? Default: serial stays Direct-edition-only until proven. |
| OQ-11 | Which USB–RS-485 adapters should be listed as "lab-tested" once v0.2 work starts? None are claimed today. |
| OQ-14 | Is a headless CLI (`kujang-modbus`) wanted together with the v0.2 slave, or not? |
| OQ-15 | Should Modbus/TCP Security (TLS, port 802) be reconsidered after v1.0, knowing libmodbus does not implement it? Default: out of scope for this release line. |
| OQ-16 | Is FC 43/14 (Read Device Identification) in v0.2 scope via raw request, or later? |
| OQ-18 | App Store edition licensing for *Kujang's* GPL-3.0 code (libmodbus is LGPL and is not the blocker). Same class of question as the other Kujang apps. |
| OQ-19 | Should Kujang add a GPLv3 §7 additional permission (App Store exception) to its own code now, and ask contributors to accept it? |
