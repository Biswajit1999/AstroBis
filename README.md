![AstroBis astronomy dashboard banner](assets/astrobis-banner.png)

# AstroBis

[![Live Demo](https://img.shields.io/badge/Live-Demo-0A66C2?style=for-the-badge)](https://biswajit1999.github.io/AstroBis/)
[![Astro](https://img.shields.io/badge/Astro-7.x-FF5D01?style=for-the-badge&logo=astro)](https://astro.build/)
[![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react)](https://react.dev/)
[![Three.js](https://img.shields.io/badge/Three.js-WebGL-black?style=for-the-badge&logo=three.js)](https://threejs.org/)
[![NASA/JPL Data](https://img.shields.io/badge/Data-NASA%20%26%20JPL-0B3D91?style=for-the-badge)](https://www.nasa.gov/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

### Independent Research Project In Browser-Based Astronomy Visualisation

AstroBis is a browser-native astronomy platform developed by **Biswajit Jana**. It combines Solar System scale exploration, a Mars 3D map, an EarthOps world map, exoplanet catalogues, ISS orbital tracking, near-Earth object monitoring, interstellar visitor records, stellar visualisation, and NASA astronomy content into one interactive environment.

Live website: [https://biswajit1999.github.io/AstroBis/](https://biswajit1999.github.io/AstroBis/)

Project report: [docs/AstroBis-Project-Report.pdf](docs/AstroBis-Project-Report.pdf)

Technical notes: [docs/AstroBis-Ecosystem-Report.md](docs/AstroBis-Ecosystem-Report.md)

Research methods: [docs/NEO_ENCOUNTER_SENSITIVITY.md](docs/NEO_ENCOUNTER_SENSITIVITY.md) · [reproducibility](docs/REPRODUCIBILITY.md) · [limitations](docs/LIMITATIONS.md)

## Overview

AstroBis currently contains nine major modules:

| Module | Description |
| --- | --- |
| Solar System Atlas | Interactive planets, dwarf planets, Kuiper Belt, heliopause, and Oort Cloud scale exploration |
| Mars 3D Map | Real-texture Mars globe with MOLA-derived 3D terrain, areographic features, landing sites, coordinate picking, and moon context |
| EarthOps World Map | Space-first world map with satellites, debris, launches, natural events, disasters, earthquakes, space news, and public media |
| Exoplanet Explorer | NASA Exoplanet Archive catalogue browsing, filtering, and visual analytics |
| ISS Mission Control | ISS tracking using CelesTrak orbital elements and SGP4 propagation |
| Small-Body Watch | Near-Earth object monitoring and interstellar visitor records |
| 3D Stellar Atlas | Interactive stellar reference field using astronomical coordinates |
| NASA APOD | Astronomy Picture of the Day integration |
| Data Quality Console | Snapshot freshness, row-count, field-coverage, and provenance audit for bundled public datasets |

## Solar System Atlas

The Solar System Atlas provides a navigable representation of the Solar System from the inner planets to Oort Cloud scales.

Features include:

* Eight planets and selected dwarf planets
* Asteroid Belt and Jupiter Trojan populations
* Kuiper Belt and scattered-disc regions
* Heliopause reference zone
* Inner and outer Oort Cloud representations
* AU ruler and light-travel-time references
* Multiple scale presets
* Inclined and eccentric orbit visualisation
* Click-through moon-system details and current moon-count snapshots
* Textured Sun with restrained corona and prominence rendering

The Solar System spans more than five orders of magnitude in distance, so AstroBis uses compressed visual scales and multiple viewing modes rather than a single linear representation.

## Mars 3D Map

The Mars Map page is a dedicated areography console for inspecting Mars as a real textured 3D planet instead of a decorative object.

Features include:

* Same-origin Mars surface texture cached for reliable GitHub Pages deployment
* NASA PDS Mars Global Surveyor MOLA topography converted into a compact heightmap for real 3D terrain displacement
* MOLA hillshade overlay plus a vertical-exaggeration control so planetary-scale relief remains readable
* Named surface features including Olympus Mons, Valles Marineris, Hellas Planitia, Gale Crater, Jezero Crater, Tharsis, Elysium, polar layered deposits, and other major regions
* Landing-site markers for Viking, Pathfinder, Spirit, Opportunity, Phoenix, Curiosity, InSight, Perseverance, and Zhurong
* Coordinate readout and manual coordinate picking
* Layer controls for 3D terrain, relief shading, graticule, labels, missions, Phobos and Deimos, polar caps, and atmospheric haze
* 2D mini-map and landing-site chronology rail
* Source notes from NASA Mars facts, NASA Mars Trek, NASA PDS MOLA MEGDR, IAU/USGS planetary nomenclature, and public Mars texture references

The Mars page is a scientific WebGL atlas. Its terrain is a real global MOLA elevation layer resampled for the browser and vertically exaggerated for whole-planet readability; it is not a rover-scale GIS terrain renderer.

## EarthOps World Map

The World Map page is built as a space-first Earth operations console rather than a generic news or OSINT map.

It combines:

* A realistic 3D Earth with day texture, city lights, cloud layer, atmospheric rim, terminator context, and orbit overlays
* CelesTrak satellite groups including stations, recent launches, GEO objects, Starlink, OneWeb, and selected debris populations
* Launch Library 2 upcoming missions with launch-site mapping for common pads
* NASA EONET natural events
* USGS recent earthquakes
* GDACS current disaster alerts
* Spaceflight News API articles
* Curated official/public media links including NASA Live, ISS live video, NASA Worldview, and NOAA nowCOAST
* Layer toggles, source badges, uncertainty labels, selected-item details, and a mission timeline
* Switchable 3D globe, 2D operations map, and orbital-shell views

The page uses build-time snapshots by default. Browser-side refresh is attempted only for CORS-friendly public feeds and falls back gracefully when a feed is unavailable.

## Exoplanet Explorer

The Exoplanet Explorer uses NASA Exoplanet Archive data and stores a build-time snapshot of confirmed exoplanet rows for reliable static deployment.

Capabilities include:

* Planet and host-star search
* Discovery method filtering
* Radius, mass, temperature, and orbital analysis
* Discovery timeline visualisation
* Scatter-plot analytics
* Mission and observatory statistics
* Habitability-style comparison metrics
* Archive source linking

The platform is designed for exploration and comparison rather than scientific classification.

## ISS Mission Control

ISS Mission Control propagates the International Space Station orbit using publicly available orbital elements from CelesTrak.

Displayed telemetry includes latitude, longitude, altitude, velocity, orbital period, inclination, ground-track projection, day/night context, TLE age, and epoch information.

The Earth model includes cloud layers, night lighting, atmosphere effects, and orbital visualisation.

## Small-Body Watch

Small-Body Watch uses NASA/JPL close-approach records and orbital databases to visualise Earth encounters and known interstellar visitors.

Current features include a row-limited, coverage-explicit JPL close-approach
snapshot, miss-distance visualisation, relative velocity estimates, measured or
H–albedo-derived diameter information, encounter-screen filtering, timeline
analytics, and interstellar visitor records. The query requests dates through
2050, but the committed date-sorted 7,500-row response ends on 15 July 2030; the
interface and research audit expose that truncation rather than implying full
2050 coverage.

Risk indicators are visual prioritisation tools and should not be interpreted as official hazard assessments.

### Reproducible encounter-sensitivity result

The committed JPL CAD response contains 7,500 of 39,427 matching, date-sorted
rows (19.0%) and ends on 15 July 2030. Only 235 rows (3.1%) contain a measured
diameter. Of 586 nominal encounters at or within 0.05 AU, 396 remain inside the
boundary at the reported 3σ maximum distance and 190 cross the boundary within
the interval. Among those 586 nominal-close rows, 61 are robustly at least 140 m,
61 change size class over the declared albedo interval 0.05–0.25, and 464 are
robustly smaller. These are encounter-screen results, not PHA classifications or
impact probabilities. See the [method and claim boundary](docs/NEO_ENCOUNTER_SENSITIVITY.md).

## 3D Stellar Atlas

The Stellar Atlas provides an interactive three-dimensional reference map of bright stars using right ascension, declination, spectral colour, distance shells, constellation guides, luminosity proxies, and temperature proxies.

The atlas is intended as a visual orientation tool rather than a complete astrometric catalogue.

## Data Sources

AstroBis integrates public astronomical and Earth-facing datasets from:

* NASA Exoplanet Archive
* NASA/JPL Small-Body Database
* NASA/JPL Close-Approach Data API
* NASA Astronomy Picture of the Day
* NASA EONET v3
* NASA Live and NASA Earthdata Worldview
* NASA Mars facts, NASA Mars Trek, and NASA PDS MOLA MEGDR
* IAU / USGS planetary nomenclature
* USGS Earthquake GeoJSON feeds
* GDACS current disaster feed
* CelesTrak GP orbital data
* Launch Library 2
* Spaceflight News API
* NOAA nowCOAST
* Public astronomical catalogues and reference datasets

Build-time snapshots are generated automatically to keep the site functional when third-party APIs are unavailable.

## Data Quality Console

The Data Quality Console audits the same local snapshot files that power the deployed AstroBis pages. It reports snapshot age, row counts, field counts, basic completeness metrics, source labels, and load errors for the main public-data products.

The application now follows a snapshot-first data policy:

* Public archive data are cached as transparent JSON snapshots.
* Live API calls are optional and fall back to the bundled public snapshot.
* Synthetic or illustrative visual layers are labelled separately from measured catalogue rows.
* The exoplanet helper no longer silently returns invented demonstration planets when the NASA Archive is unavailable.

## Technology Stack

Frontend:

* Astro 7
* React 18
* Three.js
* @react-three/fiber
* @react-three/drei
* lucide-react
* Tailwind CSS 4

Data and astronomy:

* NASA Exoplanet Archive TAP
* NASA/JPL Small-Body APIs
* CelesTrak GP/TLE
* satellite.js SGP4 propagation
* Public Earth-event and spaceflight APIs

Deployment:

* GitHub Pages
* GitHub Actions
* Automated data-refresh workflows

## Local Installation

```bash
git clone https://github.com/Biswajit1999/AstroBis.git
cd AstroBis
npm install
npm run dev
```

Node.js 22.12 or newer is required. For a locked, CI-equivalent installation use
`npm ci`.

Create a production build from the reviewed, committed snapshots:

```bash
npm run build
```

Run the complete release validation without refreshing remote snapshots:

```bash
npm run validate
npm audit --audit-level=moderate
```

Regenerate or freshness-check the committed NEO sensitivity evidence:

```bash
npm run research:neo
npm run check:research
```

Refresh all remote snapshots only as an intentional evidence-changing action:

```bash
npm run refresh:data
```

Preview production output:

```bash
npm run preview
```

## Scientific Notes

AstroBis intentionally separates archive values, derived quantities, and illustrative visualisations.

Examples:

* Oort Cloud particles are visual representations, not observed objects.
* Mars terrain uses a real NASA PDS MOLA global heightmap, but it is resampled and vertically exaggerated for real-time WebGL rather than rover-scale terrain reconstruction.
* Exoplanet renders are artistic interpretations, not telescope images.
* ISS positions depend on the age of the available orbital elements.
* EarthOps disaster and news layers are public feed snapshots, not official impact assessments.
* Small-body records may change as orbital solutions are refined.

## About The Author

**Biswajit Jana**  
Independent Researcher - Astrophysics, Instrumentation and Scientific Computing

MSc Astrophysics (Advanced Research), University of Hertfordshire

Academic portfolio: [https://biswajit1999.github.io/Biswajit_Jana.github.io/](https://biswajit1999.github.io/Biswajit_Jana.github.io/)

## Banner Prompt

Create a cinematic but scientifically grounded AstroBis banner: a dark space-operations dashboard showing a realistic Solar System from the Sun through Neptune, a faint Kuiper Belt and distant Oort Cloud, a textured Earth with an ISS orbit trace, small near-Earth-object trajectory overlays, exoplanet discovery cards, subtle constellation grid lines, and clean cyan-violet scientific UI panels. Use the word "AstroBis" large and clear, with the tagline "Explore - Discover - Understand". Keep it realistic, high contrast, no cartoon style, no fake agency logos, 16:9 aspect ratio.

## License

Released under the MIT License.

## Research evidence and downloads

- [Download the machine-readable table profiles](evidence/table-profiles.json) for 1 archived tables. Open `table-evidence.html` from the checkout for the coverage chart.
- Start with [Apod](public/data/apod.json), [Bright stars](public/data/bright-stars.json), [Exoplanets](public/data/exoplanets.json).

Run these commands from the repository root to rebuild the published evidence.

```sh
python scripts/evidence_catalog.py
python scripts/render_evidence_page.py
python scripts/profile_evidence_tables.py
python scripts/render_table_profiles.py
```
