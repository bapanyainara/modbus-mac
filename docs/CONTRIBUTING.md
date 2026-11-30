# Contributing to Kujang Modbus

**English.** Thank you for helping! Kujang Modbus is GPL-3.0-or-later software built on libmodbus (LGPL-2.1-or-later). Contributions of code, tests, translations (especially Bahasa Indonesia), documentation and interoperability reports are welcome. Please open an issue before large changes, sign off your commits (DCO), keep protocol logic in `ModbusKit`, use Nara Pastel tokens instead of raw colors, and make sure CI is green.

**Bahasa Indonesia.** Terima kasih sudah ingin berkontribusi! Kujang Modbus adalah perangkat lunak GPL-3.0-or-later yang dibangun di atas libmodbus (LGPL-2.1-or-later). Kontribusi berupa kode, test, terjemahan (terutama Bahasa Indonesia), dokumentasi, dan laporan interoperabilitas sangat diterima. Buka issue dulu sebelum perubahan besar, tandatangani commit Anda (DCO), letakkan logika protokol di `ModbusKit`, gunakan token Nara Pastel alih-alih warna mentah, dan pastikan CI hijau.

## Ground rules

- Be kind and constructive; we follow the [Contributor Covenant](https://www.contributor-covenant.org/) v2.1.
- **Safety first.** This tool can write coils and registers on live equipment. Never weaken confirmation dialogs or Production indicators. Test against libmodbus's unit-test server or other test slaves, never live plants.
- **Security issues**: do not open a public issue; email the maintainer (address in `SECURITY.md`) **[OQ: maintainer security contact]**.

## Licensing of contributions

- All contributions to Kujang are licensed under **GPL-3.0-or-later** (inbound = outbound).
- Sign off every commit with the [Developer Certificate of Origin](https://developercertificate.org/): `git commit -s`.
- New source files start with:
  ```swift
  // SPDX-License-Identifier: GPL-3.0-or-later
  // Copyright (c) 2026 The Kujang Modbus contributors
  ```
- Do not add dependencies with licences incompatible with GPLv3. Ask first.
- **libmodbus is upstream, not ours** (LGPL-2.1-or-later). Report library bugs upstream. We ship it as a dylib; do not switch the release link to static without a new ADR. Local patches, if unavoidable, live in `Vendor/patches/` with an explanation.
- **Future App Store edition.** App Store terms are widely considered incompatible with plain GPLv3, so a future edition may need extra permission from contributors (for example a GPLv3 §7 additional permission). Nothing changes for today's contributions; if this is adopted it will be announced and asked for openly (PRD OQ-19).

## Getting started

Requirements: macOS 14+, Xcode 16+ (Swift 6), CMake or the autotools libmodbus needs, Ninja if used.

```bash
git clone https://github.com/bapanyainara/modbus-mac.git
cd modbus-mac
./scripts/bootstrap.sh
swift test --package-path Packages/ModbusKit
./scripts/run-test-servers.sh start
open KujangModbus.xcodeproj
```

> The scripts above are part of the v0.1 work; until they land, see SAD.md §7. This repository currently contains the specification only.

## Project structure

See SAD.md §4.1. In short: `App/` (SwiftUI), `Packages/ModbusKit` (Swift wrapper, no UI), `scripts/`, `docs/`.

## Coding guidelines

- Swift 6, strict concurrency; no new warnings.
- `ModbusKit` must not import SwiftUI/AppKit. `modbus_t` never leaves the package.
- No blocking libmodbus calls on the main actor.
- Copy C buffers into Swift values *inside* the actor; never retain C pointers.
- `swiftformat` + `swiftlint`; Nara Pastel tokens only; every user-facing string in `Localizable.xcstrings`. Never translate function-code numbers, exception identifiers, or 0xxxx–4xxxx notation.
- Accessibility labels for all interactive elements; never use colour as the only signal.

## Tests

- Add or update tests for every change (Swift Testing). Tag with `FR-xxx` / `TC-xxx`.
- Integration tests use the libmodbus unit-test server; don't depend on external hosts.
- Serial tests are tagged `serial` and skipped unless `KUJANG_SERIAL=1`.

## Commits and pull requests

- Conventional Commits: `feat(table): ABCD word order`, `fix(write): show exception 02`, `docs: …`, `test: …`, `l10n(id): …`.
- One topic per PR; say how you tested. Screenshots for UI changes in light **and** dark mode. CI green; maintainer review required.

## Translations

Bahasa Indonesia is the first non-English language. Use the glossary in UI-UX-SPEC.md §8. Other languages are welcome after v1.0.

## Interoperability reports

Tested Kujang against a real device? Open an issue with the *Interop report* template: vendor, model, firmware, TCP or RTU, function codes tried, results, sanitised pcap if possible. Never share plant addresses or confidential maps.

## Design and brand

Follow the Kujang Brand Guide and Nara Pastel. The Kujang name and logo are brand assets; please don't use them for forks' distributions without permission.
