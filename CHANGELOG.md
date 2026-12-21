# Changelog

All notable changes to **Passable Safety Card** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.5.3] - 2026-12-21

### Changed
- **Single-Line Footer Strip**: Updated `.safety-footer-strip` to stay on a single horizontal row with horizontally scrollable chips and a compact `Details ›` link so the Command Center link no longer wraps onto a second line.

## [2.5.2] - 2026-12-17

### Fixed
- **X-Sense Independent Cloud Smoke & CO Discovery**: Merged X-Sense `*_smoke_co_smoke` and `*_smoke_co_carbon_monoxide` binary sensors (including area-prefixed entity IDs) into their matching X-Sense detector cards instead of spawning duplicate generic detector tiles.
- **Independent Cloud Smoke/CO Fallback**: Uses the dedicated cloud smoke and CO channels (`Wheemer/ha-xsense` v1.7.3+) alongside `alarm_status` so cloud fallback distinguishes smoke vs. CO alarms accurately without false cross-triggering.

## [2.5.1] - 2026-12-07

### Fixed
- **UTF-8 Character Encoding**: Restored clean UTF-8 symbols (degree signs, bullets, dashes, arrows, and icons) after a double-encoding regression in the previous release.

## [2.5.0] - 2026-12-07

### Changed
- **detail_mode-Aware Alert Chips (`alert_layout`)**: Added `alert_layout` (`auto` | `strip` | `compact` | `badge`) and `container-type: inline-size` across Nest Protect, X-Sense, and individual detector summary tiles, eliminating mid-column chip wrapping and locking tile height in `popup` mode.

## [2.4.0] - 2026-12-07

### Added
- **Hybrid X-Sense Local MQTT + Cloud Auto-Discovery**: Automatically merges `*_smoke_co_local_*` and `base_station_local_*` MQTT entities into the matching X-Sense detector and SBS50 Base Station tiles with zero dashboard YAML changes.
- **Local-First Priority with Cloud Fallback**: Uses local MQTT first for smoke/CO alarms (OR'd fail-safe with cloud), CO ppm, online status, faults, end-of-life, Mute, and Self-Test, while falling back to cloud entities if local goes offline and preserving cloud-only battery %, RF signal, LED, and audio controls.
- **SBS50 Local Fire Drill Controls & Diagnostics**: Added local Fire Drill duration selector and Sound/Stop Fire Drill button under Controls & Audio (with M3 confirmation dialog), plus Connection, Local Sensor Link, Smoke Sensor, CO Sensor, and Self-Test Status rows in Diagnostics and `Local` / `Cloud` transport pills.

## [2.1.0] - 2026-12-01

### Changed
- **Material 3 Expressive (M3E) Design Overhaul**:
  - Added full `--m3-*` Material 3 Expressive surface, accent, shape, spring motion, state-layer, and focus-ring token system in `:host` with Home Assistant theme fallbacks.
  - Upgraded `ha-card`, summary strip, detector cards, telemetry cards, and section cards to M3 surface container hierarchy (`--m3-surface-low` / `--m3-surface` / `--m3-surface-high` / `--m3-surface-highest`) and harmonized Nest Protect & X-Sense semantic tones via `color-mix()`.
  - Moved the Command Center modal `.close-button` (`40×40px` circle) to the leading left side of `.popup-header`, unified the dialog/sheet surface (`--m3-surface-high`, `28px` radius, `--md-sys-elevation-level3`, no border), replaced hardcoded scrim blur, and added missing `@keyframes ha-popup-*` and `.closing` rules for desktop dialogs and mobile bottom sheets (`28px 28px 0 0` with `32×4px` drag handle).
  - Upgraded `.confirm-card` drill confirmation to an M3 Basic Dialog (`28px` radius, `--m3-surface-high`, pill Cancel / Sound Drill buttons, no hardcoded blur).
  - Added expressive `:active` corner-radius morphing (`9999px` → `8px`/`12px`) across buttons, pills, chips, tabs, and switches, upgraded `28px` circle buttons to `34px`, added `getGridOptions()`, `:focus-visible` focus rings, `@media (prefers-reduced-motion: reduce)`, and M3 token styling in the Visual Editor.

## [2.0.1] - 2026-11-26

### Changed
- **Passable Dropdown Controls**: Replaced pill rows for Base Station & Detector Alarm Tone, SBS50 LED Brightness, and Nest Protect Night Light Brightness with clean `.passable-select-row` dropdown selectors aligned with `passable-appliance-card` and `passable-vacuum-card`.

## [2.0.0] - 2026-11-26

### Added
- **Summary & Full Display Modes**: Added `display_mode: "summary"` (with `layout: "hero" | "rings"`, `summary_grouping: "grouped" | "devices"`, summary strip, expandable telemetry trays, footer strip, and responsive swipe-down Command Center popup) while preserving `display_mode: "full"` as default.
- **3-Tab Safety Command Center**: Reorganized the full interface into **Overview**, **Controls & Audio**, and **Diagnostics** tabs aligned with `passable-hvac-card` and `passable-vehicle-card`.
- **X-Sense SBS50 Base Station Discovery & Controls**: Automatically discovers `base_station` connectivity, Wi-Fi RSSI, IP/SSID, alarm/voice volume sliders, alarm tone selector, and LED brightness selector.
- **Model-Accurate SVGs**: Added custom SVG illustrations for **Google Nest Protect (2nd Gen Wired)** (dynamic green/amber/red/pathlight ring), **X-Sense XP0A-MR**, and **X-Sense SBS50 Base Station**.
- **Expanded Nest Protect & X-Sense Coverage**: Added wired `line_power` AC vs. battery backup status, `removed_from_base` tamper detection, `heads_up` vs. `emergency` alarm states, `alarm_hushed` sync, 8-point hardware self-test matrix (`smoke`, `co`, `buzzer`, `speaker`, `wifi`, `led`, `pir`, `humidity`), Night Light `brightness` selector, X-Sense alarm volume/tone controls, `replace_by` expiration warnings (`<= 180d`), and HVAC cutoff automation status (`automation.smoke_or_co_detected_turn_off_hvac`).

### Changed
- **Performance & Theme Safety**: Added `shouldUpdate` entity filtering, haptic/toast feedback, scroll-locked modal overlay, and theme-adaptive CSS variables for full Light and Dark theme compatibility.
- **Visual Editor**: Upgraded to collapsible Passable accordion sections.

## [1.0.2] - 2026-10-02

### Changed
- **Local LitElement Extraction**: Replaced external unpkg CDN imports with local Home Assistant prototype extraction (`hui-entities-card`), removing all external network dependencies.
- **Design System Alignment**: Added `<ha-icon icon="mdi:shield-check">` to header title and wrapped in `.header-left`.
- **Divider & Layout**: Added standard header bottom divider line (`border-bottom: 1px solid var(--divider-color)`), elevated title size to 24px, and set border radius to 12px.
- **Light Theme Safety**: Replaced hardcoded dark background and white text with light/dark theme adaptive CSS variables.
- **Visual UI Editor**: Cleaned up and wired static `getConfigElement()`.
- **Registry Metadata**: Standardized `window.customCards` configuration with `documentationURL`.

## [1.0.1] - 2026-09-17

### Fixed
- Detector grouping and live test action service calls.

## [1.0.0] - 2026-09-16

### Added
- Initial release of Passable Safety Card.
