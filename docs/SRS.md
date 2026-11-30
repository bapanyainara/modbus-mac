# Kujang Modbus — Software Requirements Specification (SRS)

*Structured after ISO/IEC/IEEE 29148:2018 (software requirements specification content).*

| | |
|---|---|
| **Product** | Kujang Modbus (`bapanyainara/modbus-mac`) |
| **Version** | 0.1 draft · 30 Nov 2026 — first issue, written with portfolio decisions already applied |
| **Author** | Alli Nur Magribi |
| **Related** | PRD.md (features F-xx, stories US-xx), SAD.md, UI-UX-SPEC.md, TEST-PLAN.md |

---

## 0. Executive summary

**English.** This SRS turns the PRD into verifiable requirements. It defines functional requirements (FR-001 … FR-129: profiles, TCP master, reads, polling, address notations, typed views, writes, exceptions, serial RTU/ASCII, additional function codes, the TCP and serial slave simulators, export and application) and non-functional requirements for performance, reliability, security, accessibility, localization and maintainability. Every protocol requirement is grounded in an API that libmodbus v3.2.x actually provides, or is marked **Kujang** (UI, persistence, confirmation sheets, address-notation conversion). External interfaces (Modbus TCP, RTU, ASCII), the macOS privileged-port constraint on **502**, an ad-hoc-signed MVP DMG, LGPL-2.1-or-later relinking obligations and GPLv3 obligations for the app are specified, with a traceability matrix to the test plan. The product is planned; no application code exists yet.

**Bahasa Indonesia.** SRS ini menerjemahkan PRD menjadi kebutuhan yang dapat diverifikasi. Dokumen ini mendefinisikan kebutuhan fungsional (FR-001 … FR-129: profil, master TCP, baca, polling, notasi alamat, tampilan bertipe, tulis, eksepsi, serial RTU/ASCII, kode fungsi tambahan, simulator slave TCP dan serial, ekspor, dan aplikasi) serta kebutuhan non-fungsional. Setiap kebutuhan protokol berpijak pada API libmodbus v3.2.x, atau ditandai **Kujang**. Antarmuka eksternal, batasan port istimewa **502** di macOS, DMG MVP ber-tanda-tangan ad-hoc, kewajiban relink LGPL-2.1-or-later, dan kewajiban GPLv3 untuk aplikasi ditetapkan, beserta matriks keterlacakan ke rencana uji. Produk ini masih direncanakan; kode aplikasi belum ada.

---

## 1. Introduction

### 1.1 Purpose
Specify the externally observable behaviour and quality attributes of Kujang Modbus so that design (SAD), UI (UI-UX-SPEC) and verification (TEST-PLAN) can be derived and traced.

### 1.2 Scope
Kujang Modbus is a macOS desktop application acting as:
- a **Modbus TCP master** (client) from v0.1;
- a **Modbus RTU and Modbus ASCII master** from v0.2;
- a **Modbus TCP slave simulator** from v0.2 (unprivileged listen port, default 1502);
- a **Modbus RTU/ASCII slave simulator** from v1.0.

It is built on libmodbus (C) through a Swift package, `ModbusKit`. The application protocol is the *Modbus Application Protocol* as described in the Modbus Organization's *Modbus Application Protocol Specification* and *Modbus over Serial Line Specification*, accessed through libmodbus rather than re-implemented.

### 1.3 Product perspective
A standalone, offline desktop app. No server components, accounts or telemetry. The in-app slave, when present, is started explicitly by the user.

### 1.4 Definitions, acronyms, abbreviations

| Term | Meaning |
|---|---|
| Coil / discrete input / input register / holding register | The four Modbus data tables (read/write bits, read-only bits, read-only 16-bit, read/write 16-bit) |
| Exception code | A Modbus exception response (`0x80 + function`), e.g. 01 illegal function, 02 illegal data address, 03 illegal data value, 04 slave device failure |
| FC | Function code (01–06, 15, 16, 17, 22, 23, …) |
| PDU / ADU | Protocol Data Unit / Application Data Unit (TCP MBAP header + PDU, or serial address + PDU + CRC/LRC) |
| RTU / ASCII | Modbus over Serial Line binary (CRC) and hexadecimal-ASCII (LRC) modes |
| Unit ID / slave address | The 1-octet address (1–247 typically; 0 broadcast on serial, and in TCP the "unit identifier" field of the MBAP header) |
| 0-based address | The address placed in the PDU (0 = first object of that table) |
| 1-based / 0xxxx–4xxxx notation | The common documentation convention: 00001+ coils, 10001+ discrete inputs, 30001+ input registers, 40001+ holding registers (sometimes shown with five or six digits) |
| Word order ABCD / DCBA / BADC / CDAB | Byte/word endianness conventions for packing two registers into a 32-bit value |
| libmodbus | https://github.com/stephane/libmodbus — LGPL-2.1-or-later |
| Nara Pastel | Shared Kujang UI color system (`PALETTE.md`) |

### 1.5 References
- libmodbus v3.2.0 README, `NEWS.md`, man pages and public headers — https://github.com/stephane/libmodbus · https://libmodbus.org
- *Modbus Application Protocol Specification* V1.1b3 and *Modbus over Serial Line Specification* V1.02, Modbus Organization (modbus.org)
- ISO/IEC/IEEE 29148:2018
- GNU GPL v3; GNU LGPL 2.1 or later
- Apple: Hardened Runtime, Notarization, App Sandbox documentation
- Kujang Brand Guide v1.0; Nara Pastel PALETTE.md v1.0.0

### 1.6 Requirement conventions
- **Shall** = mandatory for the stated release; **should** = desirable.
- ID format `FR-nnn` and `NFR-xxx-nn`. Gaps are intentional.
- **Rel.**: 0.1, 0.2 or 1.0. **Lib**: libmodbus API family, or **Kujang**.

---

## 2. Overall description

### 2.1 User classes
Automation/SCADA engineers, integrators, device-firmware developers, students (PRD §3). Users are assumed to be technical; they are not assumed to be administrators of their Mac, except when installing a USB serial driver.

### 2.2 Operating environment
- macOS 14 Sonoma or later; Apple Silicon and Intel (universal binary).
- Any IP network for Modbus TCP. USB–RS-232 / USB–RS-485 for RTU/ASCII (v0.2).
- libmodbus v3.2.0, dynamically linked.

### 2.3 Design and implementation constraints
- **C-1** UI shall be SwiftUI (AppKit interop allowed where needed, e.g. large tables).
- **C-2** All protocol functionality shall go through libmodbus; Kujang shall not re-implement CRC, LRC, MBAP or PDU codecs. Raw-request (F-12) still sends bytes *through* libmodbus.
- **C-3** v0.x/v1.0 releases are DMGs on GitHub Releases, **ad-hoc signed and not notarized**. Bundle ID (proposed): `org.kujang.modbus` **[OQ-7]**.
- **C-4** App Sandbox is **not** enabled for the Direct edition. The App Store edition is sandboxed. Serial and any future privileged helper sit behind `KUJANG_APPSTORE`.
- **C-5** App licence: GPL-3.0-or-later. libmodbus: LGPL-2.1-or-later, dynamically linked (see §7).
- **C-6** The in-app slave shall not attempt to bind TCP ports below 1024. Default listen port is 1502.

### 2.4 Assumptions and dependencies
See PRD §10.

---

## 3. Functional requirements

### 3.1 Connection profiles (F-01)

| ID | Requirement | Rel. | Lib |
|---|---|---|---|
| FR-001 | The system shall let the user create, edit, duplicate and delete named profiles and persist them atomically. | 0.1 | Kujang |
| FR-002 | A TCP profile shall store: name, notes, host, port (default 502), unit ID, connect timeout, response timeout, auto-reconnect, and a "Production" tag. | 0.1 | `modbus_new_tcp`, `modbus_set_response_timeout`, `modbus_set_slave` |
| FR-003 | A serial profile (v0.2) shall store: device path (`/dev/cu.*`), mode (RTU or ASCII), baud, parity, data bits, stop bits, unit ID, optional RTS mode, timeouts, Production tag. | 0.2 | `modbus_new_rtu`, `modbus_new_ascii` (or the v3.2 equivalent), `modbus_rtu_set_serial_mode` / `_rts` as available |
| FR-004 | Profiles shall export/import as UTF-8 JSON without secrets. | 0.1 | Kujang |

### 3.2 TCP master (F-02)

| ID | Requirement | Rel. | Lib |
|---|---|---|---|
| FR-010 | The system shall connect and disconnect as a Modbus TCP client, emitting states disconnected → connecting → connected, and shall surface transport errors (refused, timed out, reset). Connecting *to* port 502 requires no privilege. | 0.1 | `modbus_connect`, `modbus_close` |
| FR-011 | When auto-reconnect is enabled, the system shall back off after a loss and reconnect without issuing writes automatically. | 0.1 | Kujang |

### 3.3 Reads, polling, addresses, types (F-03 – F-06, F-08)

| ID | Requirement | Rel. | Lib |
|---|---|---|---|
| FR-020 | The system shall read coils, discrete inputs, holding registers and input registers (FC 01–04) for a user-chosen start and quantity, within libmodbus's limits, and show a progress/error state. | 0.1 | `modbus_read_bits`, `_input_bits`, `_registers`, `_input_registers` |
| FR-021 | The system shall poll a selected range or watch list at a user-chosen interval, mark values stale if a poll is missed, and keep the UI within NFR-PERF. | 0.1 | Kujang (using the read APIs) |
| FR-022 | The system shall display each address as both the 0-based PDU address and the 1-based 0/1/3/4xxxx notation, and shall use the 0-based value on the wire. A user preference selects which column is primary. | 0.1 | Kujang |
| FR-023 | The system shall interpret register values as uint16, int16, uint32, int32, IEEE-754 float32 and hex, with a per-range or per-row word-order setting of ABCD, DCBA, BADC or CDAB. | 0.1 | `modbus_get_float_*` / `modbus_set_float_*` where they match; otherwise Kujang swaps on top of raw uint16 |
| FR-024 | The system shall display Modbus exception codes and libmodbus `errno` values (`EMBXILFUN`, `EMBXILADD`, …) as labelled errors (F-08). | 0.1 | `modbus_strerror` / exception return path |

### 3.4 Writes (F-07)

| ID | Requirement | Rel. | Lib |
|---|---|---|---|
| FR-030 | The system shall write a single coil, single register, multiple coils and multiple registers (FC 05, 06, 15, 16) with values taken from the typed editors. | 0.1 | `modbus_write_bit`, `_register`, `_bits`, `_registers` |
| FR-031 | The system shall require a confirmation sheet before every write, previewing unit ID, function code, both address notations, quantity and value. Production profiles require a second confirmation and a persistent `status.alarm` banner. | 0.1 | Kujang |
| FR-032 | A failed write shall show the exception or transport error and shall not retry automatically. | 0.1 | Kujang |

### 3.5 Serial master and extra function codes (F-10 – F-12)

| ID | Requirement | Rel. | Lib |
|---|---|---|---|
| FR-040 | The system shall open a user-selected `/dev/cu.*` as a Modbus RTU or ASCII master with the profile's serial parameters, and shall use the same read/write/table features as TCP once the port is open. | 0.2 | `modbus_new_rtu` / `_ascii`, `modbus_connect` |
| FR-041 | If the device cannot be opened, the system shall show a clear error (missing, permissions, exclusive use) and shall not crash. No adapter is guaranteed. | 0.2 | Kujang |
| FR-042 | The system should support FC 22, FC 23 and FC 17 as provided by libmodbus (`modbus_mask_write_register`, `modbus_write_and_read_registers`, `modbus_report_slave_id`). | 0.2 | those APIs |
| FR-043 | The system should offer a raw-PDU request (confirmation required) via `modbus_send_raw_request` / `modbus_receive_confirmation` (or `_tid` variants in v3.2). | 0.2 | raw-request APIs |
| FR-044 | The system should send FC 43/14 Read Device Identification via a typed helper if one exists in the pinned libmodbus, otherwise via raw request **[OQ-16]**. | 0.2 | raw or typed |

### 3.6 Slave simulators (F-13, F-14)

| ID | Requirement | Rel. | Lib |
|---|---|---|---|
| FR-050 | The system shall start and stop a TCP slave on a user-chosen interface and unprivileged port (default 1502) from an editable coil/register map, only after an explicit user action. | 0.2 | `modbus_new_tcp` (listen), `modbus_tcp_listen` / `_accept`, `modbus_mapping_new_start_address`, `modbus_reply` |
| FR-051 | An attempt to listen on a port below 1024 (including 502) shall be refused with an explanation; the app shall not escalate privilege. | 0.2 | Kujang |
| FR-052 | The slave shall answer FC 01–06, 15 and 16 from its map, and should honour per-address "return exception N" rules. | 0.2 | `modbus_reply`; exception injection is Kujang |
| FR-053 | The system should run an RTU or ASCII slave on a user-selected serial device in v1.0, using the same map editor. | 1.0 | `modbus_new_rtu` / `_ascii` in server mode, `modbus_receive` + `modbus_reply` |

### 3.7 Export and application (F-09, F-20 – F-25, F-30)

| ID | Requirement | Rel. | Lib |
|---|---|---|---|
| FR-090 | The system shall keep a ring-bounded request/response log (function code, address, quantity, result or exception, raw PDU hex) and export it and the table to UTF-8 RFC 4180 CSV with ISO 8601 timestamps and `.` decimals. | 0.1 | Kujang |
| FR-110 | Light/dark/system appearance via Nara Pastel; adjustable table density. | 0.1 | Kujang |
| FR-111 | Primary flows operable with VoiceOver and keyboard (NFR-ACC). | 0.1 | Kujang |
| FR-112 | String Catalogs; English complete in v0.1, Bahasa Indonesia in v1.0. Function-code numbers, exception-code names and address notations are not translated. | 0.1 / 1.0 | Kujang |
| FR-113 | A glossary for function codes, exception codes, address notations and word order should appear in the inspector in v0.2. | 0.2 | Kujang |
| FR-114 | A clean clone shall build the XCFramework, the Swift package and the app with documented scripts; CI on every push/PR (SAD §12). | 0.1 | Kujang |
| FR-120 | Several concurrent master sessions (and the local slave) should be supported in v1.0 with no cross-talk. | 1.0 | one actor per context |
| FR-121 | A welcome window shall offer recent profiles, new connection, documentation, and an honest pre-alpha status until v0.1 ships. | 0.1 | Kujang |
| FR-122 | About / Acknowledgements shall credit Stéphane Raimbault / libmodbus (LGPL-2.1-or-later) and the bundled fonts, and shall link `LICENSE` and `THIRD_PARTY_NOTICES.md`. | 0.1 | Kujang |
| FR-123 | Release DMGs shall be ad-hoc signed with a published SHA-256 and README Gatekeeper instructions until a Kujang-owned developer account exists. | 0.1 | Kujang |

---

## 4. Non-functional requirements

### 4.1 Performance

| ID | Requirement |
|---|---|
| NFR-PERF-01 | UI hitch < 100 ms during any I/O; no libmodbus call on the main actor. |
| NFR-PERF-02 | Poll 125 holding registers at 10 Hz on loopback without falling behind (latest values always shown). |
| NFR-PERF-03 | A 125-register read on LAN (≤ 5 ms RTT) shall complete and display in ≤ 200 ms plus the slave's own delay. |
| NFR-PERF-04 | Cold launch to welcome ≤ 2 s on Apple M-series. |

### 4.2 Reliability and availability

| ID | Requirement |
|---|---|
| NFR-REL-01 | Malformed or hostile PDUs shall never crash the app; errors become Swift errors. Upstream fixes are taken by pinning the latest patched libmodbus. |
| NFR-REL-02 | All C resources (`modbus_t`, mappings, sockets) are released deterministically; 8-hour soak with `leaks` clean and growth < 50 MB. |
| NFR-REL-03 | Connection loss is visible within the response timeout. |
| NFR-REL-04 | Profiles and maps are written atomically. |
| NFR-REL-05 | The activity log is ring-bounded at 50 000 entries/session. |

### 4.3 Security and safety

| ID | Requirement |
|---|---|
| NFR-SEC-01 | Every write, and every raw request, requires confirmation (FR-031). Production profiles: banner + second confirm. |
| NFR-SEC-02 | The slave listens only when started, on the chosen interface and an unprivileged port, and is stoppable in one click. |
| NFR-SEC-04 | No secrets in logs, CSV or crash reports. Keychain if a secret is ever stored. |
| NFR-SEC-06 | SHA-256 on releases; ad-hoc sign now; Developer ID + notarization once a Kujang-owned account exists. |
| NFR-SEC-07 | App Store edition: App Sandbox (network client, network server, user-selected files); serial omitted until OQ-10; no privileged helper. |
| NFR-SEC-08 | libmodbus is pinned by version and hash. |

### 4.4 Usability and accessibility

| ID | Requirement |
|---|---|
| NFR-ACC-01 | Nara Pastel pairs meet WCAG 2.1 AA (4.5:1 text, 3:1 UI). |
| NFR-ACC-02 | Status is never colour alone (chips + symbols). |
| NFR-ACC-03 | VoiceOver and keyboard for primary flows (⌘F find, ⌘R read, ⌘E write sheet, ⌘K palette). |
| NFR-ACC-04 | Respect Reduce Motion and Increase Contrast. |
| NFR-ACC-05 | Minimum hit target 24 × 24 pt; compact/regular density. |

### 4.5 Localization

| ID | Requirement |
|---|---|
| NFR-L10N-01 | English (`en`) and Bahasa Indonesia (`id`). |
| NFR-L10N-02 | Function-code numbers, exception-code identifiers and 0xxxx–4xxxx notation are never translated. |
| NFR-L10N-03 | UI uses the user's locale; CSV uses ISO 8601 and `.` decimals. |
| NFR-L10N-04 | Layouts tolerate +40 % expansion. |

### 4.6 Maintainability and portability

| ID | Requirement |
|---|---|
| NFR-MNT-01 | `ModbusKit` has no SwiftUI dependency; coverage ≥ 70 % at v0.1, ≥ 80 % at v1.0. |
| NFR-MNT-02 | Swift 6, strict concurrency, zero warnings in CI. |
| NFR-MNT-03 | libmodbus upgrade = change one pin + run CI. |
| NFR-MNT-04 | Universal binary (arm64 + x86_64), macOS 14.0 deployment target. |
| NFR-MNT-05 | The shipped libmodbus is a replaceable `.dylib` (see §7). |

---

## 5. External interface requirements

### 5.1 User interfaces
Defined in UI-UX-SPEC.md.

### 5.2 Hardware interfaces
- Any macOS network interface for TCP.
- For RTU/ASCII (v0.2): a USB serial adapter appearing as `/dev/cu.*` (PRD OQ-11).

### 5.3 Software interfaces

| Interface | Description |
|---|---|
| libmodbus v3.2.0 C API | TCP/RTU/ASCII master and slave, mapping, float helpers, raw request |
| macOS Keychain | Optional secrets |
| POSIX serial (`termios`) | RTU/ASCII, via libmodbus |
| Swift / SwiftUI / AppKit on macOS 14+ | Application |

### 5.4 Communications interfaces

| Protocol | Role | Port / medium | Notes |
|---|---|---|---|
| Modbus TCP | Master (client) | Default peer port 502 | Unprivileged as a client |
| Modbus TCP | Slave (simulator, v0.2) | Default listen **1502** | Binding 502 is refused |
| Modbus RTU | Master (v0.2), slave (v1.0) | Serial, CRC | libmodbus RTU backend |
| Modbus ASCII | Master (v0.2), slave (v1.0) | Serial, LRC | libmodbus ASCII backend |

### 5.5 File formats

| Format | Use |
|---|---|
| Profile JSON (no secrets) | Import/export |
| Register-map JSON (Kujang, v0.2) | Slave configuration |
| CSV (RFC 4180, UTF-8) | Table and activity log |
| pcap (post-1.0) | Optional capture |

---

## 6. macOS platform constraints

### 6.1 Privileged TCP ports
Ports below 1024, including the registered Modbus TCP port **502**, require privilege to bind. The simulator's supported default is **1502**. A request to bind 502 is refused with an explanation (FR-051). A future helper (PRD F-27) is not in v0.1–v1.0.

### 6.2 App Sandbox and the Mac App Store edition
Direct edition: not sandboxed. App Store edition (future): sandboxed, TCP only until OQ-10, `KUJANG_APPSTORE` excludes serial and any helper.

### 6.3 Local network privacy
Local Network permission may apply; a denial is a clear error, not a crash.

### 6.4 Signing, Hardened Runtime and notarization
Ad-hoc now; Developer ID + Hardened Runtime + notarization later. Hardened Runtime shall be designed in from v0.1, including the entitlements needed to load the bundled libmodbus dylib.

### 6.5 Serial device access
List `/dev/cu.*` (not `tty.*` as the primary choice). No kernel extensions ship with Kujang.

---

## 7. Licensing compliance (GPL-3.0 and LGPL-2.1-or-later)

Kujang code is **GPL-3.0-or-later**. libmodbus is **LGPL-2.1-or-later** and will be **dynamically linked**.

| Obligation | Implementation |
|---|---|
| Combined work under GPLv3 (§5c) for Kujang + any GPL-only parts | App, scripts and Swift package are GPL-3.0-or-later; `LICENSE` is the full GPLv3; SPDX headers on Kujang source |
| LGPL-2.1-or-later for libmodbus: allow relinking (§6) | Ship libmodbus as a `.dylib` inside the app (or XCFramework); document how to replace it; provide Corresponding Source for the pinned libmodbus and the link/install_name flags used |
| Corresponding Source for the app (§6 GPL) | Each GitHub Release links the tagged source and a source archive that rebuilds the DMG |
| Notices | Acknowledgements and `THIRD_PARTY_NOTICES.md` credit Stéphane Raimbault and state both licences; libmodbus notices are kept intact |
| Modifications to libmodbus | Dated patches under `Vendor/patches/` if unavoidable; none planned |
| No extra restrictions on the Direct edition | No EULA. App Store terms remain a problem for *Kujang's* GPLv3 (OQ-18/19); libmodbus's LGPL is not the blocker |
| Contributions | Inbound = outbound GPL-3.0-or-later, DCO (CONTRIBUTING.md) |
| Trademarks | "Kujang" name/logo are brand assets, not under the GPL |

This section is engineering guidance, not legal advice.

---

## 8. Traceability matrix (PRD → SRS → Test)

| Feature | Requirements | Tests |
|---|---|---|
| F-01 Profiles | FR-001 – FR-004 | TC-CON-01 – TC-CON-04 |
| F-02 TCP master | FR-010, FR-011 | TC-CON-05 – TC-CON-07 |
| F-03 – F-06, F-08 Reads / types / exceptions | FR-020 – FR-024 | TC-RD-01 – TC-RD-06 |
| F-07 Writes | FR-030 – FR-032 | TC-WR-01 – TC-WR-04 |
| F-09 Export | FR-090 | TC-EXP-01 – TC-EXP-03 |
| F-10 Serial master | FR-040, FR-041 | TC-SER-01 – TC-SER-03 |
| F-11, F-12 Extra / raw | FR-042 – FR-044 | TC-FC-01 – TC-FC-03 |
| F-13, F-14 Slaves | FR-050 – FR-053 | TC-SLV-01 – TC-SLV-05 |
| F-20 – F-25, F-30 Application | FR-110 – FR-114, FR-120 – FR-123 | TC-APP-*, TC-NFR-* |

---

## 9. Open questions (in addition to PRD OQ-*)

| ID | Question |
|---|---|
| OQ-20 | Confirm exact libmodbus v3.2.0 symbol names (especially ASCII constructor and raw-request `_tid` variants) when `ModbusKit` is first sketched. |
| OQ-22 | For v0.2 serial tests, is a pty pair (`socat`) in CI acceptable in addition to a lab adapter? |
