# TODO

## Open points to validate with the maintainer

- [ ] **Repository name and licence** — `gladys-meteomedia`, Apache-2.0 (the
      template's) for now.
- [x] **Name and store publication** (decided 2026-10-10) — personal use
      only, the name "MétéoMédia" is kept with "unofficial connector,
      personal use" in the catalog description, the configuration intro, the
      cover and the docs. The Pelmorex terms of use forbid robots, scraping,
      caching and software built on their content without written consent.
      Updated 2026-10-12: the maintainer keeps the
      `gladys-assistant-integration` topic, so the connector stays public
      in the store, still labelled unofficial and for personal use.
- [x] **ECCC alert endpoint** — `api.weather.gc.ca/collections/weather-alerts`
      (verified 2026-10-10: polygons, `risk_colour_en`, `alert_type`,
      `status_en`).
- [x] **ECCC radar** — GeoMet WMS `RADAR_1KM_RRAI` + `RADAR_1KM_RSNO`
      (one layer per request), NRCan `CBMT` base map.
- [ ] **Snow conversion** — 10:1 snow-to-liquid ratio (1 cm of snow = 1 mm
      of water), documented; to confirm.
- [ ] **Synthetic alert severities** — great discomfort / high cold →
      moderate, dangerous / very high & severe cold → severe, heat stroke /
      extreme cold → extreme; to confirm.

## Before the first release

- [ ] Check the CI (Docker build, Node 22 and 24).
- [ ] Turn on "Private vulnerability reporting" (SECURITY.md points there).
- [ ] Run the store validator once the image is published.
- [ ] Test on a real Gladys 5.3+: widget rendering, scene trigger in the
      editor, radar in the weather widget, alert nudges.

## Ideas

- [ ] Persist the last snapshot in `/data` so a restart during an outage
      still serves the weather.
- [ ] Monitor the Pelmorex API shape (a scheduled CI job comparing the live
      answer with the fixtures' keys).
- [ ] Air quality (ECCC AQHI collections) and its own widget.
- [ ] Nowcast-like "rain in the next hour" trigger from the radar.
- [ ] Map MétéoMédia `pressure.trendKey` once its values are understood
      (1, 2, 3 observed; not used today).
- 2026-12-08 — Logo: forbidden; https://www.theweathernetwork.com/terms-of-use grants no right to use trademarks or logos without the written consent of Pelmorex; the notice was already there, completed with 'and its logo'; holder kept as written before (Pelmorex Weather Networks (Television) Inc.), the terms page itself names Pelmorex Corp.: TO REVIEW. No THIRD_PARTY_NOTICES.md.
