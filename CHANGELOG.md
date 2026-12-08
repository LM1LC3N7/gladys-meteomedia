# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.2.2] - 2026-12-08

### Changed

- Docs: trademark notice completed with the logo of MétéoMédia (no logo used: the Weather Network terms grant no right to its trademarks and logos)

## [0.2.1] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

### Changed

- Declared for Canada only (`countries: ["CA"]`): the Gladys catalog of an
  instance located elsewhere no longer lists it in its browse views (the
  search still finds it). Requires Gladys 5.3.0 or later.

## [0.2.0] - 2026-10-13

### Added

- Scene triggers "weather alert issued" and "weather alert ended", filterable
  by house, levels (1 to 4) and alert types, with the title, period and text
  as variables; what was announced is kept in `/data`, so a restart fires
  nothing again.
- Scene action "current weather alerts": a summary ready to send, with the
  count and the levels now and later.
- "Weather alerts" widget: the levels now and later as tiles, the alerts in
  force and the watches with their period, a badge and the official text; an
  alert that starts moves the widget within the minute.

### Changed

- Shared tooling of the LM1LC3N7 Gladys integrations: CI on Node 22 and 24 with `npm audit`, Release workflow driven by this changelog, GitHub Releases from its sections, grouped Dependabot updates.
- Gladys integration SDK 0.15: poll-frequency and batch validation of the discovered devices, state heartbeat, the SDK fake Gladys for the tests.

## [0.1.2] - 2026-10-10

### Changed

- The integration says it is an unofficial MétéoMédia connector for personal
  use, not affiliated with Pelmorex: catalog description, configuration
  intro (with a link to the MétéoMédia terms of use), cover and docs.

## [0.1.1] - 2026-10-10

### Added

- MétéoMédia (Pelmorex) weather provider: current conditions, 24 hours and
  8 days in the Gladys pivot format, metric and US units, MétéoMédia
  feels-like as apparent temperature.
- Environment Canada fallback when MétéoMédia fails, and the ECCC UV index.
- Official Environment Canada alerts, with a refresh request to Gladys when
  they change (the core "weather alert" scene trigger fires within minutes).
- "Feels like" dashboard widget: humidex or wind chill with its risk level,
  gust wind chill, worst hour of the next 24 hours, time to frostbite, muggy
  night, black ice risk, pressure trend.
- "Feels-like level changed" scene trigger.
- Precipitation radar image (ECCC radar over an NRCan base map).
- Optional synthetic feels-like alerts (off by default).
- "Test the weather sources" button in the Configuration screen.

[Unreleased]: https://github.com/LM1LC3N7/gladys-meteomedia/compare/v0.2.2...HEAD
[0.2.2]: https://github.com/LM1LC3N7/gladys-meteomedia/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/LM1LC3N7/gladys-meteomedia/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/LM1LC3N7/gladys-meteomedia/compare/v0.1.2...v0.2.0
[0.1.2]: https://github.com/LM1LC3N7/gladys-meteomedia/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-meteomedia/releases/tag/v0.1.1
