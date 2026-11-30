# Kujang Modbus — Test Plan

| | |
|---|---|
| **Version** | 0.1 draft · 30 Nov 2026 — planned product; tests will be implemented with the code |
| **Standard reference** | Structure inspired by IEEE 829 / ISO/IEC/IEEE 29119-3 |
| **Related** | SRS.md (FR / NFR IDs), SAD.md §12 (CI) |

---

## 0. Executive summary

**English.** Testing is built around a simple idea: **libmodbus tests Kujang**. The same pinned libmodbus source is built into its unit-test server (and related examples), which serve as a deterministic **test slave** on loopback in CI. Levels: L1 unit tests of `ModbusKit` (address notation, word order, error mapping), L2 integration against the unit-test server, L3 serial (pty or lab adapter), L4 interop against real devices (manual), L5 UI/a11y, L6 non-functional. Each TC maps to SRS requirements. No test results are claimed — application code does not exist yet.

**Bahasa Indonesia.** Pengujian dibangun di atas ide **libmodbus menguji Kujang**. Server uji hulu dipakai sebagai slave deterministik di loopback CI. Tingkat L1–L6 direncanakan. Tidak ada hasil uji yang diklaim — kode aplikasi belum ada.

---

## 1. Scope
In scope: `ModbusKit`, the app, build scripts, packaging, LGPL dylib packaging. Out of scope: certifying libmodbus itself, performance of third-party devices, Modbus/TCP Security.

## 2. Test levels and tools

| Level | Tooling | Where | Trigger |
|---|---|---|---|
| L1 Unit | Swift Testing | CI | every push/PR |
| L2 Integration | Swift Testing + `scripts/run-test-servers.sh` | CI macOS 15, loopback | every push/PR |
| L3 Serial | pty pair or lab USB adapter | lab / optional CI pty (OQ-22) | nightly / pre-release |
| L4 Interop | Manual checklists | lab, community **[OQ-6]** | pre-release |
| L5 UI & a11y | XCUITest, VoiceOver | CI smoke + manual | PR / pre-release |
| L6 Non-functional | Instruments, soak | lab Mac | pre-release |

## 3. Test environment

### 3.1 Test servers
| Alias | Binary | Highlights | Start (CI) |
|---|---|---|---|
| **SRV-UNIT** | libmodbus `unit-test-server` (name confirmed against v3.2.0 when scripts are written, OQ-20) | Coils and registers, FC 01–06, 15, 16, exceptions | documented port on loopback |
| **SLV-SELF** | Kujang `ModbusSlave` (v0.2) | In-app map on 1502 | in-process |
| **SLV-RTU** | in-app or libmodbus serial server (v1.0) | pty or USB pair | lab / pty |

### 3.2 Machines
CI: GitHub-hosted `macos-15`. Lab: Apple Silicon and Intel Macs; no serial adapter is listed as tested today (OQ-11).

### 3.3 Test data
Gold values for word-order fixtures; exception-response fixtures; sample register maps under `Tests/Fixtures/`.

## 4. Entry / exit criteria

| Release | Entry | Exit |
|---|---|---|
| v0.1 | XCFramework builds; SRV-UNIT starts | 100 % v0.1 TCs; no P1/P2; coverage ≥ 70 % |
| v0.2 | v0.1 exit met | v0.1–v0.2 TCs; serial TCs on pty or lab; slave on 1502; 502 bind refused; coverage ≥ 75 % |
| v1.0 | v0.2 exit met | All TCs; soak + a11y; interop ≥ 3 targets; coverage ≥ 80 % |

Severity: P1 crash / wrong write / unsafe command; P2 broken, no workaround; P3 workaround; P4 cosmetic.

## 5. Test cases

Legend — **Lvl**: L1–L6; **Rel**: release where the TC becomes mandatory.

### 5.1 Profiles and TCP session

| ID | Title | Steps (abridged) | Expected | FR | Lvl | Rel |
|---|---|---|---|---|---|---|
| TC-CON-01 | Create/edit/delete profile | CRUD a TCP profile | Atomic persist | FR-001 | L1/L5 | 0.1 |
| TC-CON-02 | JSON import/export | Export 3, import clean | Identical non-secrets | FR-004 | L1 | 0.1 |
| TC-CON-04 | Serial profile fields | Create an RTU profile | Device, baud, parity stored | FR-003 | L1 | 0.2 |
| TC-CON-05 | TCP connect | Connect to SRV-UNIT | connected state | FR-010 | L2 | 0.1 |
| TC-CON-06 | Loss and reconnect | Kill server | Banner; back-off; no auto-write | FR-011, NFR-REL-03 | L2 | 0.1 |
| TC-CON-07 | Timeouts | Blackhole host | Fails within connect timeout ±10 % | FR-010 | L2 | 0.1 |

### 5.2 Reads, types, addresses, exceptions

| ID | Title | Steps (abridged) | Expected | FR | Lvl | Rel |
|---|---|---|---|---|---|---|
| TC-RD-01 | FC 01–04 | Read each table from SRV-UNIT | Values match the server fixture | FR-020 | L2 | 0.1 |
| TC-RD-02 | Poll | 1 s poll of 125 holdings | No missed intervals on loopback | FR-021, NFR-PERF-02 | L2 | 0.1 |
| TC-RD-03 | Address notation | Toggle 0-based / 4xxxx | Both shown; wire address is 0-based | FR-022 | L1/L5 | 0.1 |
| TC-RD-04 | Word order | Fixtures for ABCD/DCBA/BADC/CDAB | Float/int32 match the oracle | FR-023 | L1 | 0.1 |
| TC-RD-05 | Exception 02 | Read an illegal address | Labelled illegal data address, no crash | FR-024 | L2 | 0.1 |
| TC-RD-06 | Stale | Stop the server mid-poll | Values marked stale | FR-021 | L2 | 0.1 |

### 5.3 Writes

| ID | Title | Steps (abridged) | Expected | FR | Lvl | Rel |
|---|---|---|---|---|---|---|
| TC-WR-01 | Sheet dismiss | Open write sheet, Esc | No PDU sent | FR-031 | L5 | 0.1 |
| TC-WR-02 | FC 05/06/15/16 | Write to SRV-UNIT | Values read back; log records FC | FR-030 | L2 | 0.1 |
| TC-WR-03 | Preview notations | Write 40001 | Sheet shows 40001 and PDU 0 | FR-031 | L5 | 0.1 |
| TC-WR-04 | Production confirm | Production profile | Second confirm + banner | FR-031, NFR-SEC-01 | L5 | 0.1 |

### 5.4 Serial, extra FCs, raw

| ID | Title | Steps (abridged) | Expected | FR | Lvl | Rel |
|---|---|---|---|---|---|---|
| TC-SER-01 | Open pty RTU | Master against a pty slave | Session up or a clear error | FR-040, FR-041 | L3 | 0.2 |
| TC-SER-02 | ASCII mode | Same on ASCII | Reads succeed | FR-040 | L3 | 0.2 |
| TC-SER-03 | Missing device | Open `/dev/cu.doesnotexist` | Error, no crash | FR-041 | L1 | 0.2 |
| TC-FC-01 | FC 22 / 23 / 17 | Against SRV-UNIT if it supports them | Documented behaviour or labelled exception | FR-042 | L2 | 0.2 |
| TC-FC-02 | Raw request | Send a legal FC 03 PDU | Response displayed; confirmation required | FR-043 | L2 | 0.2 |
| TC-FC-03 | FC 43/14 | If in scope (OQ-16) | Device ID parsed or raw shown | FR-044 | L2 | 0.2 |

### 5.5 Slaves

| ID | Title | Steps (abridged) | Expected | FR | Lvl | Rel |
|---|---|---|---|---|---|---|
| TC-SLV-01 | Start/stop 1502 | Start on localhost:1502 | Port open then closed | FR-050, NFR-SEC-02 | L2 | 0.2 |
| TC-SLV-02 | Refuse 502 | Ask to listen on 502 | Refused with an explanation, no bind | FR-051 | L1/L5 | 0.2 |
| TC-SLV-03 | Self-connect | In-app master → in-app slave | FC 01–06, 15, 16 work | FR-052 | L2 | 0.2 |
| TC-SLV-04 | Forced exception | Map rule returns 02 | Master sees labelled exception | FR-052 | L2 | 0.2 |
| TC-SLV-05 | Serial slave | v1.0 on a pty | A master can read the map | FR-053 | L3 | 1.0 |

### 5.6 Export, UI, build

| ID | Title | Steps (abridged) | Expected | FR | Lvl | Rel |
|---|---|---|---|---|---|---|
| TC-EXP-01 | CSV table / log | Export after a poll | RFC 4180, ISO 8601, `.` decimals, no secrets | FR-090 | L1 | 0.1 |
| TC-EXP-03 | Log ring | > 50 000 events | Memory bounded | NFR-REL-05 | L1 | 0.1 |
| TC-APP-01 | Appearance / VO | Light/dark; primary flow with VO | Contrast + completable | FR-110, FR-111 | L5 | 0.1 |
| TC-APP-03 | String Catalog | `id` build in v1.0 | Identifiers untranslated | FR-112 | L1 | 0.1 / 1.0 |
| TC-APP-04 | Welcome / About | Cold launch | Honest status; libmodbus credit | FR-121, FR-122 | L5 | 0.1 |
| TC-APP-05 | Ad-hoc DMG | release.yml | Universal, ad-hoc, SHA-256, dylib present and replaceable | FR-123, NFR-MNT-05 | L2 | 0.1 |
| TC-APP-06 | App Store flag | `KUJANG_APPSTORE` | Serial compiled out | NFR-SEC-07 | L2 | 1.0 |
| TC-APP-07 | Two sessions | Two masters | No cross-talk | FR-120 | L2 | 1.0 |
| TC-NFR-01 | Hitch / cold launch | GI-equivalent poll; launch | Hitch < 100 ms; launch ≤ 2 s | NFR-PERF-01, 04 | L6 | 0.1 |
| TC-NFR-04 | Hostile PDU | Truncated response fixture | No crash | NFR-REL-01 | L1 | 0.1 |
| TC-NFR-05 | 8-hour soak | Poll + local slave | leaks clean, growth < 50 MB | NFR-REL-02 | L6 | 1.0 |

## 6. Interoperability matrix (L4)
A living empty table until a lab or community report exists (vendor, model, firmware if publication is allowed, TCP/RTU, FCs tried, result, date, reporter). **[OQ-6]** No results are invented.

## 7. Automation and CI mapping
L1, L2, L5 smoke: `ci.yml` on `macos-15`. L3: lab or optional pty. L4, L6, full L5: pre-release / manual.

## 8. Risks for testing
Example binary names confirmed at bootstrap time (OQ-20). No real device? Ship v0.1 on unit-test-server evidence only. Serial adapters missing in CI? Skip L3 with a notice. Never point CI at a live plant.
