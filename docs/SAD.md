# Kujang Modbus — Software Architecture Document (SAD)

| | |
|---|---|
| **Version** | 0.1 draft · 30 Nov 2026 — first issue; planned architecture, no application code yet |
| **Author** | Alli Nur Magribi |
| **Scope** | macOS app, `ModbusKit` Swift package, libmodbus build, CI/CD |
| **Related** | SRS.md (FR/NFR IDs), UI-UX-SPEC.md, TEST-PLAN.md |

---

## 0. Executive summary

**English.** Kujang Modbus has four layers: (1) the **C core** — libmodbus v3.2.0, built with CMake/autotools into a universal **dynamic** XCFramework `CLibmodbus` (a `.dylib`, so LGPL relinking stays practical); (2) the Swift package **`ModbusKit`**, which exposes a safe, `async`/`await` API (`ModbusMaster`, `ModbusSlave`, `RegisterTable`, `Address`, `WordOrder`) and isolates every `modbus_t` inside a Swift **actor** on a dedicated serial executor so blocking I/O never touches the main thread; (3) **`@Observable` view models** on the main actor, fed by `AsyncStream`s with coalescing; and (4) **SwiftUI views** themed by Nara Pastel. A TCP *client* may connect to port 502 without privilege. The in-app *slave* listens on an unprivileged port (default 1502) and refuses to bind 502. Serial RTU/ASCII uses libmodbus's serial backends and a user-selected `/dev/cu.*`. MVP releases are ad-hoc-signed DMGs on GitHub Releases; a future sandboxed Mac App Store edition is built from the same source with serial compiled out until entitlements are proven. CI runs on **macOS 15** runners against libmodbus's own unit-test server. This is a planned architecture; the repository does not yet contain application code.

**Bahasa Indonesia.** Kujang Modbus terdiri dari empat lapisan: (1) **inti C** — libmodbus v3.2.0, di-build menjadi XCFramework **dinamis** universal `CLibmodbus` (`.dylib`, agar relink LGPL tetap praktis); (2) paket Swift **`ModbusKit`** dengan API `async`/`await` yang aman dan setiap `modbus_t` diisolasi dalam **actor** pada executor serial tersendiri; (3) **view model `@Observable`** di main actor; serta (4) **tampilan SwiftUI** bertema Nara Pastel. Klien TCP boleh menyambung ke port 502 tanpa hak istimewa. Slave dalam aplikasi mendengarkan pada port yang tidak istimewa (bawaan 1502) dan menolak bind 502. RTU/ASCII memakai backend serial libmodbus dan `/dev/cu.*` pilihan pengguna. Rilis MVP berupa DMG ber-tanda-tangan ad-hoc; edisi Mac App Store ber-sandbox di masa depan mengeluarkan serial sampai entitlement terbukti. CI berjalan di runner **macOS 15** terhadap server uji libmodbus. Ini arsitektur yang direncanakan; repositori belum berisi kode aplikasi.

---

## 1. Architectural drivers

| Driver | Source | Architectural response |
|---|---|---|
| Use libmodbus, don't re-implement CRC/MBAP/PDU | SRS C-2 | Thin Swift wrapper; raw request still goes through libmodbus |
| LGPL-2.1-or-later relinking | SRS §7, NFR-MNT-05 | Dynamic XCFramework (`.dylib`), documented install_name, source archive |
| Responsive UI under blocking I/O | NFR-PERF-01 | Actor per `modbus_t` with a dedicated-thread serial executor |
| Port 502 is privileged to bind | SRS C-6, §6.1 | Slave default 1502; refuse ports < 1024; no helper in v0.1–v1.0 |
| Buildable by anyone | F-24 | One script builds the XCFramework; CI on every push |
| Honest addressing | F-05 | Address conversion lives in `ModbusKit`, not in views |

---

## 2. System context

```mermaid
flowchart LR
    user[Engineer / student] --> app[Kujang Modbus]
    app -->|Modbus TCP client<br/>port 502 typical| dev[Device / PLC / meter]
    app -->|Modbus TCP slave<br/>listen 1502| peer[Other master or in-app master]
    app -->|RTU / ASCII<br/>USB-RS-485 v0.2| serial[Serial device]
    app -.->|same library, CI| ex[libmodbus unit-test server]
    app --> fs[CSV, profiles, register maps]
```

---

## 3. Layered architecture

```mermaid
flowchart TB
    subgraph L4["Layer 4 · SwiftUI views"]
      V1[Welcome · Connections]
      V2[Register / coil table · write sheet]
      V3[Activity log · CSV]
      V4[Slave map editor]
      V5[Serial session]
    end
    subgraph L3["Layer 3 · View models (@MainActor, @Observable)"]
      VM1[SessionVM]
      VM2[TableVM · WriteSheetVM]
      VM3[LogVM]
      VM4[SlaveVM]
    end
    subgraph L2["Layer 2 · ModbusKit (Swift package)"]
      K1[ModbusMaster actor]
      K2[Address · WordOrder · codecs]
      K3[ModbusSlave actor]
    end
    subgraph L1["Layer 1 · C core (CLibmodbus.xcframework, dylib)"]
      C1[libmodbus TCP / RTU / ASCII]
      C2[mapping · reply · raw request]
    end
    V2 --> VM2 --> K2
    V2 --> VM1 --> K1 --> C1
    V4 --> VM4 --> K3 --> C2
```

| Layer | Responsibility | Must not |
|---|---|---|
| L1 C core | PDU/ADU, CRC/LRC, sockets, serial | Know about Swift |
| L2 ModbusKit | Safe wrappers, address notation, word order, concurrency, errors | Import SwiftUI/AppKit |
| L3 View models | UI state, polling schedules, persistence | Call C directly |
| L4 Views | Layout, theming, accessibility | Contain protocol logic |

---

## 4. Module decomposition

### 4.1 Repository layout

```text
modbus-mac/
├─ App/
│  ├─ KujangModbusApp.swift
│  ├─ Features/{Welcome,Connections,Session,Table,Write,
│  │            Log,Export,Slave,Serial,Settings}/
│  ├─ Theme/PastelTheme.swift
│  ├─ Resources/{Localizable.xcstrings, Assets.xcassets, SampleMaps/}
│  └─ KujangModbus.entitlements
├─ Packages/
│  ├─ ModbusKit/
│  │  ├─ Package.swift
│  │  ├─ Sources/CLibmodbusShim/
│  │  ├─ Sources/ModbusKit/
│  │  └─ Tests/ModbusKitTests/
│  └─ NaraPastel/
├─ Vendor/
│  ├─ libmodbus.lock          # tag v3.2.0 + commit SHA
│  └─ patches/                # none planned
├─ scripts/{bootstrap.sh,build-libmodbus.sh,run-test-servers.sh}
├─ docs/
└─ .github/workflows/{ci.yml, release.yml}
```

Today the repository contains only `LICENSE`, `README.md` and `docs/`.

### 4.2 ModbusKit public API (sketch)

```swift
public actor ModbusMaster {
    public init(endpoint: TCPEndpoint, unitID: UnitID, timeouts: Timeouts) throws
    public init(endpoint: SerialEndpoint, unitID: UnitID, timeouts: Timeouts) throws
    public func connect() async throws
    public func disconnect() async
    public func read(_ query: ReadQuery) async throws -> [ElementValue]
    public func write(_ write: WriteQuery) async throws
    public func sendRaw(_ pdu: Data) async throws -> Data
}

public struct Address: Sendable {
    public var table: Table  // coil, discrete, inputRegister, holding
    public var zeroBased: UInt16
    public var oneBasedNotation: String { /* 40001, … */ }
}

public enum WordOrder: Sendable { case abcd, dcba, badc, cdab }

public actor ModbusSlave { /* v0.2 TCP, v1.0 serial: start/stop, mapping, exceptions */ }
```

Names will be aligned with libmodbus v3.2.0 headers when the package is first implemented **[OQ-20]**.

### 4.3 C module map

```text
CLibmodbus.xcframework
├─ Headers/  modbus.h, modbus-tcp.h, modbus-rtu.h, modbus-ascii.h, ...
└─ libmodbus.dylib    # dynamic, LGPL relinkable; rpath inside the app bundle
```

---

## 5. Concurrency model

### 5.1 Threads
Main (UI); one dedicated thread per `ModbusMaster` / `ModbusSlave` actor; libmodbus itself is typically synchronous on the caller's thread (no extra library threads unless a future version adds them).

### 5.2 Actors and executors

```mermaid
sequenceDiagram
    participant UI as MainActor VM
    participant A as ModbusMaster actor
    participant C as libmodbus
    UI->>A: await read(holding, 0, 10)
    A->>C: modbus_read_registers
    C-->>A: rc / errno / buffer
    A->>A: copy to Swift values, apply WordOrder
    A-->>UI: [ElementValue]
```

C pointers are never stored in view models. `modbus_t` lives only on its actor.

### 5.3 Shutdown ordering
Disconnect (or stop listen) on the actor; `modbus_close` + `modbus_free` / `modbus_mapping_free`; finish streams; join the dedicated thread.

---

## 6. Data flow

### 6.1 Read / poll

```mermaid
sequenceDiagram
    participant U as User
    participant VM as TableVM
    participant M as ModbusMaster
    participant P as Peer
    U->>VM: Poll holdings 40001–40010 @ 1 s
    loop each interval
      VM->>M: read(...)
      M->>P: FC 03
      P-->>M: registers
      M-->>VM: values
      VM-->>U: table (coalesced)
    end
```

### 6.2 Write

```mermaid
sequenceDiagram
    participant U as User
    participant VM as WriteSheetVM
    participant M as ModbusMaster
    U->>VM: Write 40001 = 123
    VM->>VM: confirmation (both address notations + FC)
    U->>VM: Confirm
    VM->>M: write(...)
    M-->>VM: ok or exception
```

### 6.3 TCP slave (v0.2)

```mermaid
flowchart LR
    map[Map editor] --> slave[ModbusSlave actor]
    slave --> lib[libmodbus listen + reply]
    master[Local or remote master] -->|TCP 1502| lib
```

---

## 7. Build system

### 7.1 libmodbus → XCFramework

```bash
# scripts/build-libmodbus.sh (planned)
# 1. fetch Vendor/libmodbus.lock (tag v3.2.0, verified commit)
# 2. build twice (arm64, x86_64), macOS 14 deployment target, shared library
# 3. xcodebuild -create-xcframework → CLibmodbus.xcframework
# 4. install_name / rpath so the dylib is found inside Kujang Modbus.app
# 5. also build the upstream unit-test server used by scripts/run-test-servers.sh
```

### 7.2 Swift Package
Binary (dynamic) target `CLibmodbus`, shim, `ModbusKit` (no SwiftUI), tests. Swift 6, macOS 14.

### 7.3 Xcode project
`KujangModbus.xcodeproj`, scheme "Kujang Modbus". `KUJANG_APPSTORE` excludes serial and any helper. Hardened Runtime entitlements must allow loading the bundled dylib.

---

## 8. Privileged access

No helper is planned for v0.1–v1.0. Clients connect to 502 freely. The slave refuses ports below 1024 (FR-051). Serial devices are opened as the user (FR-041). A port-502 helper is a post-1.0 option (PRD F-27) and needs a Developer ID-signed build.

---

## 9. Persistence

| Data | Store |
|---|---|
| Profiles (no secrets) | Application Support JSON, atomic write |
| Optional secrets | Keychain, access group proposed `org.kujang.modbus` **[OQ-7]** |
| Register maps, CSV bookmarks | Security-scoped bookmarks |
| Window layout, density, address-notation preference | `UserDefaults` |

---

## 10. Error handling and logging
Typed `ModbusError` values (exception code or transport), a stable identifier, and a human-readable message. Activity log + OSLog (no payload dumps at default level). A user-triggered raw-PDU inspector.

---

## 11. Packaging, signing and distribution

Bundle ID `org.kujang.modbus` (proposed, OQ-7), macOS 14.

**Stage 1 — MVP: ad-hoc-signed DMG on GitHub Releases.** `xcodebuild archive` universal, `CODE_SIGN_IDENTITY=-`, `codesign --force --deep -s - "Kujang Modbus.app"`, DMG with Nara Pastel background, `LICENSE`, `THIRD_PARTY_NOTICES.md` (both GPL and LGPL notices, plus how to replace `libmodbus.dylib`), SHA-256, Gatekeeper README.

**Stage 2 — Developer ID + notarization** once a Kujang-owned account exists. Optional Homebrew cask.

**Stage 3 — Mac App Store edition** with `KUJANG_APPSTORE`, sandbox, serial omitted until OQ-10. Blocked on the account and on Kujang's GPLv3 store question (OQ-18/19).

---

## 12. CI/CD (GitHub Actions)

```mermaid
flowchart LR
    push[push / PR] --> lint[swiftformat + swiftlint]
    push --> lib[build libmodbus dylib<br/>XCFramework + unit-test server<br/>cache by lock hash]
    lib --> unit[ModbusKit unit tests]
    lib --> integ[integration tests<br/>start unit-test server on loopback]
    lib --> app[xcodebuild build + UI smoke]
    unit --> art[artifacts]
    integ --> art
    app --> art
    tag[tag v*] --> rel[release.yml: archive, ad-hoc sign,<br/>DMG, SHA-256, GitHub Release]
```

- Runners: **`macos-15`** (hosted `macos-14` images have been retired; the app still targets macOS 14). Universal build checked with `lipo`.
- Serial tests: lab or optional pty job (OQ-22); otherwise skipped with a visible notice.
- Stage 1 `release.yml` needs no secrets.

---

## 13. Security architecture summary
- Least privilege: no helper; slave on 1502; writes always confirmed.
- Ad-hoc DMGs compensated by SHA-256 and a reproducible build until notarization.
- v0.1 is a TCP client only. v0.2 adds a listener started by the user.
- libmodbus is pinned; the lock file is bumped on security releases.

---

## 14. Architecture decisions (ADR log)

| ADR | Decision | Status |
|---|---|---|
| ADR-001 | Wrap libmodbus via a **dynamic** XCFramework + SPM binary target (LGPL relink) | Accepted (planned) |
| ADR-002 | One actor + dedicated serial executor per `modbus_t` | Accepted (planned) |
| ADR-003 | No privileged helper in v0.1–v1.0; slave default port 1502; refuse bind < 1024 | Accepted (planned) |
| ADR-004 | Address-notation and word-order conversion live in `ModbusKit` | Accepted (planned) |
| ADR-005 | MVP: non-sandboxed, ad-hoc-signed DMG; Developer ID later; App Store long-term (portfolio 2026-11-30) | Accepted |
| ADR-007 | Shared `NaraPastel` package across Kujang apps | Proposed |
| ADR-008 | Two editions from one tree (`KUJANG_APPSTORE`) | Accepted (App Store future) |
| ADR-009 | Modbus/TCP Security (TLS / port 802) is out of scope unless OQ-15 changes it | Accepted (planned) |

---

## 15. Open questions

See PRD §12 and SRS §9 (OQ-3, OQ-7, OQ-10, OQ-15, OQ-16, OQ-18/19, OQ-20, OQ-22).
