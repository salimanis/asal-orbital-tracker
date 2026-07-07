# 🛰️ ASAL Orbital Tracker

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

A live, wireframe 3D globe tracking Algeria's satellite fleet in real time — built as a single self-contained HTML file, no build step, no backend.

> Real TLE data. Real SGP4 propagation. Real ground stations. Zero dependencies beyond two CDN scripts.

---

## What this is

An interactive orbital tracker for the **Agence Spatiale Algérienne (ASAL)** satellite constellation. Drop it in a browser and you get a rotating wireframe Earth with live coastlines, every ASAL satellite propagated from current orbital elements, and a click-to-inspect panel with mission details and live telemetry for each one.

It was built as a pitch/demo prototype — the kind of thing you'd embed in a space agency's website to show "here's what's actually in orbit right now," not a static illustration.

## Features

- **Real-time orbital mechanics** — TLEs fetched live from [CelesTrak](https://celestrak.org)'s public GP API, propagated client-side with SGP4 via `satellite.js`. Positions update every frame, not on a timer.
- **Wireframe globe with real coastlines** — country/coastline geometry fetched live and rendered as a wireframe overlay, plus equator and meridian reference lines. Rotates in real time via GMST, not a fixed animation.
- **Full ASAL fleet** — from the very first Algerian satellite (2002) to the newest pair launched in 2026.
- **Click-to-inspect** — tap any satellite (in the 3D view or the list) for a slide-in panel with mission background, launch details, and live telemetry (lat/lon, altitude, velocity, orbital period, TLE freshness).
- **Ground stations** — CDS Oran, CESTS Bouchaoui, and COTS Boughezoul plotted on the globe.
- **Graceful degradation** — if live orbital data can't be reached, satellites are marked "unavailable" with a manual retry, rather than silently showing fabricated positions.
- **Touch-first** — one-finger drag to rotate, two-finger pinch to zoom, tap to select. Fully usable on a phone.
- **No build step** — it's one `.html` file. Open it, or drop it on any static host.

## Satellite catalog

| Satellite | NORAD ID | Status | Launched | Orbit |
|---|---|---|---|---|
| Alsat-1 | 27559 | Decommissioned | 2002-11-28 | Sun-synchronous, ~700 km |
| Alsat-2A | 36798 | Active | 2010-07-12 | Sun-synchronous, ~670 km |
| Alsat-1B | 41785 | Active | 2016-09-26 | Sun-synchronous, ~670 km |
| Alsat-2B | 41786 | Active | 2016-09-26 | Sun-synchronous, ~670 km |
| Alsat-1N | 41789 | Active | 2016-09-26 | Sun-synchronous, ~670 km |
| Alcomsat-1 | 43039 | Active | 2017-12-10 | Geostationary, 24.8°W |
| Alsat-3A | 67474 | Active | 2026-01-15 | Sun-synchronous, ~520 km |
| Alsat-3B | 67646 | Active | 2026-01-31 | Sun-synchronous, ~510 km |

## Ground stations

| Station | Role | Location |
|---|---|---|
| CDS — Oran | Centre de Développement des Satellites | Oran |
| CESTS — Bouchaoui | Space Telecom Systems Exploitation Centre | Algiers |
| COTS — Boughezoul | Space Telecom Operations Centre | Médéa |

## Getting started

There's nothing to install.

```bash
# clone it
git clone <this-repo>
cd asal-orbital-tracker

# open it — any of these work
open asal-orbital-tracker.html          # macOS
xdg-open asal-orbital-tracker.html      # Linux
start asal-orbital-tracker.html         # Windows
```

Or just double-click the file. Live TLE and coastline data are fetched over HTTPS at load time, so you'll need an internet connection for the "real-time" part — offline, the globe still renders, satellites just show as unavailable.

To host it, any static file host works (GitHub Pages, Netlify, a plain S3 bucket) — it's a single file with no server-side logic.

## How it works

- **Orbits**: each satellite's current TLE is fetched from CelesTrak's `gp.php` endpoint by NORAD catalog number, parsed and propagated with `satellite.js`'s SGP4 implementation. Orbit paths are drawn by sampling one full orbital period ahead of the current time.
- **Earth's rotation**: computed from GMST (Greenwich Mean Sidereal Time) each frame, so the globe's rotation and satellite positions stay consistent with each other in the same inertial (ECI) frame.
- **Coastlines**: fetched once at load from a public 110m-resolution world boundaries dataset and projected onto the sphere as line segments.

## Known limitations

- Earth rotation uses GMST only — no precession, nutation, or polar motion. Fine for visualization, **not for operational navigation**.
- If CelesTrak or the coastline dataset is unreachable, the app degrades honestly (marks data unavailable) rather than substituting fabricated positions.
- TLE accuracy degrades over time since epoch; the panel shows each satellite's TLE age so you can judge freshness at a glance.

## Tech stack

- [Three.js](https://threejs.org/) r128 — rendering
- [satellite.js](https://github.com/shashwatak/satellite-js) — SGP4 propagation
- [CelesTrak](https://celestrak.org/) — live TLE data
- Vanilla JS for camera controls (custom orbit/pinch-zoom — no external controls library)
- No frameworks, no bundler, no `node_modules`

## License

MIT — see [LICENSE](LICENSE). Do what you like with it, attribution appreciated but not required.

Note this covers the code only. Orbital element (TLE) data is provided live by [CelesTrak](https://celestrak.org/NORAD/elements/) — check their usage terms if you're redistributing the data itself rather than just fetching it live, as this project does.

---

*Built as a portfolio/pitch prototype for ASAL's live orbit tracker concept — not an official ASAL product.*
