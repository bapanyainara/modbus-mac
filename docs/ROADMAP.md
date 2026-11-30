# Kujang Modbus — Roadmap

**English.** Three milestones take Kujang Modbus from a solid TCP master (v0.1 "Lilit") through RTU/ASCII masters and a TCP slave simulator on port 1502 (v0.2 "Alur") to a workbench with a serial slave, a multi-device workspace and Bahasa Indonesia (v1.0 "Gulung"). Releases ship as ad-hoc-signed DMGs on GitHub Releases until the project has its own Apple developer account; notarization follows then, and the Mac App Store is the long-term target. Later ideas (PCAP export, a port-502 helper, the App Store edition) are listed but not committed. Modbus/TCP Security is an explicit non-goal unless OQ-15 changes it. This product is planned; application code does not exist yet.

**Bahasa Indonesia.** Tiga milestone membawa Kujang Modbus dari master TCP yang solid (v0.1 "Lilit"), lalu master RTU/ASCII dan simulator slave TCP pada port 1502 (v0.2 "Alur"), hingga workbench dengan slave serial, ruang kerja multi-perangkat, dan Bahasa Indonesia (v1.0 "Gulung"). Rilis berupa DMG ber-tanda-tangan ad-hoc sampai proyek memiliki akun Apple developer sendiri. Ide lanjutan dicatat tetapi belum dijanjikan. Modbus/TCP Security adalah non-tujuan kecuali OQ-15 mengubahnya. Produk ini masih direncanakan; kode aplikasi belum ada.

> Milestone names are workshop words for a coil of wire: *lilit* (to wind), *alur* (the groove / channel), *gulung* (the finished coil). Dates are not fixed until Alli confirms capacity and sequencing after the current `iec61850-mac` focus (PRD OQ-3).

## v0.1 — "Lilit" · TCP master core (MVP)

- [ ] `scripts/build-libmodbus.sh` → universal dynamic `CLibmodbus.xcframework` (libmodbus v3.2.0)
- [ ] `ModbusKit`: `ModbusMaster` actor, address notation, word order, error mapping
- [ ] TCP profiles + JSON import/export
- [ ] FC 01–04 reads, polling, typed views, exception display
- [ ] FC 05, 06, 15, 16 writes with confirmation (Production double-confirm)
- [ ] CSV export + activity log with raw PDU inspector
- [ ] Nara Pastel light/dark, VoiceOver & keyboard for primary flows
- [ ] GitHub Actions on macOS 15 against the libmodbus unit-test server
- [ ] Ad-hoc-signed DMG + SHA-256; README Gatekeeper steps; LGPL dylib replaceability documented

## v0.2 — "Alur" · serial master and TCP slave

- [ ] RTU and ASCII masters over `/dev/cu.*`
- [ ] FC 22, 23, 17; raw request; FC 43/14 if OQ-16 agrees
- [ ] TCP slave simulator on port 1502; refuse bind of 502; per-address exceptions
- [ ] Glossary in the inspector

## v1.0 — "Gulung" · workbench

- [ ] RTU/ASCII slave
- [ ] Multi-device windows/tabs
- [ ] Bahasa Indonesia complete; accessibility audit
- [ ] Docs section on kujang.org; demo video

## When a Kujang-owned Apple developer account exists

- Developer ID signing + Hardened Runtime + notarization in `release.yml`
- Optional Homebrew cask

## Later (not committed)

- **Mac App Store edition**: sandboxed TCP master + TCP slave on 1502; serial only if entitlements allow (OQ-10). Needs the developer account and a licensing solution for Kujang's GPLv3 (OQ-18/19)
- PCAP export
- Optional helper to bind port 502
- Shared `NaraPastel` / `KujangKit` packages
- Modbus/TCP Security only if OQ-15 is revisited

## Explicit non-goals

A SCADA HMI, Modbus Plus, IEC 61850 / IEC 104 / DNP3 (sibling apps), conformance certification, Windows/Linux UI, inventing a TLS stack that libmodbus does not provide.
