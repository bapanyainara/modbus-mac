# Kujang Modbus — UI / UX Specification

| | |
|---|---|
| **Version** | 0.1 draft · 30 Nov 2026 — planned product, no screens implemented yet |
| **Design system** | Nara Pastel v1.0.0 (`PALETTE.md`, `palette.json`, `PastelTheme.swift`) · Kujang Brand Guide v1.0 |
| **Platforms** | macOS 14+, light and dark mode |
| **Related** | SRS.md (FR IDs in brackets) |

---

## 0. Executive summary

**English.** The app follows a calm, three-pane macOS layout: a **sidebar** (profiles, the local slave), a **content** area (register/coil table, polling, activity log) and an **inspector** (typed value, both address notations, glossary, write preview). Neutral lilac surfaces keep the data calm; colour is reserved for meaning — **status** tokens and **protocol** tokens (sky for TCP, teal for RTU, butter for ASCII, peach for an outstanding write). Lavender is the only primary accent. Screens for v0.1–v1.0: welcome, connection manager, session table, write sheet, activity log, slave map editor, serial session. Writes always use an explicit confirmation that shows both address notations and the function code; colour is never the only signal.

**Bahasa Indonesia.** Aplikasi mengikuti tata letak macOS tiga panel: **sidebar** (profil, slave lokal), area **konten** (tabel register/coil, polling, log), dan **inspector** (nilai bertipe, kedua notasi alamat, glosarium, pratinjau tulis). Warna hanya untuk makna. Layar v0.1–v1.0: welcome, pengelola koneksi, tabel sesi, lembar tulis, log, editor peta slave, sesi serial. Setiap penulisan memakai konfirmasi yang menampilkan kedua notasi alamat dan kode fungsi; warna tidak pernah menjadi satu-satunya penanda.

---

## 1. Design principles

1. **Calm by default, loud only for meaning.**
2. **The address is honest.** Every row shows 0-based and 1-based (0/1/3/4xxxx) notations; the confirmation sheet repeats both.
3. **Safe hands.** Writes, raw requests and starting a slave on a non-loopback interface are deliberate and previewed.
4. **Teach while working.** Function codes, exception codes and word order have a one-line glossary entry.
5. **Mac-native.** Standard toolbar, sidebar, inspector, ⌘-shortcuts, sheets, `Table`, SF Symbols.

---

## 2. Foundations

### 2.1 Color tokens used

The surface, border, text, brand, selection and shadow tokens are the same Nara Pastel set as in Kujang IEC 61850 / IEC 104 (`naraCanvas`, `naraBase`, `naraSunken`, `naraRaised`, `naraOverlay`, `naraRowAlt`, `naraHover`, `naraPressed`, `naraBorder*`, `naraText*`, `naraLavender*`, `naraSelected*`, `naraShadow`).

**Status mapping:** good = connected / poll ok; warning = poll late; alarm = exception, failed write, Production banner; offline = disconnected / stale; invalid = decode error (e.g. a NaN float); selected = current row.

**Protocol mapping:** TCP → `protocol.mms` (sky); RTU → `protocol.sv` (teal); ASCII → `protocol.report` (butter); outstanding write → `protocol.goose` (peach). PALETTE.md ink/fill rules apply.

### 2.2 Typography
SF Pro for chrome; JetBrains Mono (or SF Mono) 12 pt (compact 11 pt) for values, hex, addresses and function codes. Scale: Title 20/600, Section 13/600 uppercase, Body 13/400, Caption 11/500.

### 2.3 Layout and spacing
4-pt grid; paddings 8/12/16/24; chips pill, cards radius 10; sidebar 220–300 pt; inspector 280–360 pt; minimum window 1100 × 700 pt; rows 26 / 22 pt.

### 2.4 Iconography
SF Symbols; Kujang Modbus app icon (`icons/modbus-mac-appicon.png`) in About and Welcome. Protocol chips use a `.mid` dot plus the label TCP / RTU / ASCII.

### 2.5 Motion
≤ 200 ms transitions; a just-updated cell flashes `status.good.fill` (or `status.alarm.fill` on exception) for 600 ms; static marker under Reduce Motion.

---

## 3. Information architecture

```mermaid
flowchart TB
    W[Welcome] --> CM[Connection manager]
    W --> SL[Slave map editor · v0.2]
    CM --> S
    subgraph S[Session · one device]
      T[Register / coil table] --> WSH[Write sheet]
      T --> I[Inspector / glossary]
    end
    S --> LOG[Activity log]
    CM --> SER[Serial session · v0.2]
```

---

## 4. Screens

### 4.1 Welcome (FR-121)
Icon, one-line promise, recent profiles, **New connection**, **Open documentation**, honest pre-alpha status. No invented app screenshots.

### 4.2 Connection manager (FR-001 – FR-004)
Profile list (name, host:port or device, unit ID, Production tag). TCP fields in v0.1; serial fields in an RTU/ASCII mode in v0.2. Import/export. Connect is primary.

### 4.3 Session table (FR-020 – FR-024)
Toolbar: connection chip, Read, Poll, Write, Log. A range bar (table, start, quantity, interval). Columns: both address notations, raw hex, typed value, quality/stale, last poll time. Preference for which address column is primary. Inspector: type, word order, glossary.

### 4.4 Write sheet (FR-030 – FR-032)
A sheet, not a hidden inspector row. Preview sentence: "Write holding register 40001 (PDU address 0), unit 1, FC 06, value 123." Production: second confirm + alarm banner. Result returns as a banner.

### 4.5 Activity log (FR-090)
Filterable FC / address / result table, hex detail, CSV export.

### 4.6 Slave map editor (FR-050 – FR-052) — v0.2
Map table, listen interface, port (default 1502, 502 refused with an explanation), **Start listening** / **Stop**. Connected-masters list. First-run default bind is localhost, with a warning if the user picks a public interface.

### 4.7 Serial session (FR-040 – FR-041) — v0.2
Device picker (`/dev/cu.*`), mode RTU/ASCII, serial parameters. Once open, the session table is the same as TCP, with a teal or butter protocol chip.

---

## 5. Cross-cutting patterns
Empty states name the next action. Errors use `status.alarm` banners plus the log. Offline keeps the table, marks values stale, and disables writes. Production banner is persistent.

---

## 6. Keyboard map (excerpt)

| Shortcut | Action |
|---|---|
| ⌘N | New profile |
| ⌘O | Connect |
| ⌘R | Read once |
| ⌘P | Toggle poll |
| ⌘E | Write sheet |
| ⌘F | Find |
| ⌘L | Activity log |
| ⌘K | Command palette |
| ⌘, | Settings |
| Esc | Dismiss sheet |

---

## 7. Accessibility checklist
Chips have text + symbol. Addresses are read as "holding four-zero-zero-zero-one, PDU address zero". Write-sheet preview is an accessibility element. Reduce Motion / Increase Contrast respected. Colour is never the only signal for exceptions, poll health or link state.

---

## 8. Localization (en / id)
String Catalogs; English in v0.1, Bahasa Indonesia in v1.0. Do not translate FC numbers, exception identifiers or 0xxxx–4xxxx notation. Glossary (excerpt): *holding register* / *register peyimpan*; *coil* / *coil*; *exception* / *eksepsi*; *word order* / *urutan word*; *unit ID* / *ID unit*.

---

## 9. Reference
Nara Pastel PALETTE.md v1.0.0; Kujang Brand Guide v1.0; SRS §3 and §4.4; Apple HIG (macOS, accessibility).
