# Performance Dashboard

A personal vehicle performance analytics platform that combines real-world GPS timing data from Dragy with engine telemetry from ECU/OBD2 logs to create a unified, queryable history of vehicle performance over time.

---

## Project Vision

Every performance run tells two stories: what the car did on the road, and what the engine was doing to make it happen. These two data streams — GPS timing from a Dragy device and ECU log data from a tuning suite — are typically siloed in separate apps with no way to correlate them.

Performance Dashboard bridges that gap. The goal is to match every Dragy run (0-60, quarter mile, trap speed, 60-130, etc.) with the engine telemetry recorded during that same run — boost pressure, air/fuel ratio, ignition timing, knock counts, intake temps — so that the full picture of each run is preserved in one place.

The practical use case: tracking how tuning changes and hardware modifications affect real-world performance results over time. Did the new TMIC drop IATs enough to make a measurable difference at the trap? Did that fueling adjustment clean up the AFR without hurting response? This dashboard makes those questions answerable.

Initial implementation targets **BMW N54 engines** using **MHD Flasher** log files, with the architecture built from the start to support additional platforms and log formats.

---

## Data Sources

### Dragy GPS Performance Meter

Dragy is a GPS-based performance meter that records acceleration runs and computes standardized metrics with high accuracy.

**Data contributed:**
- 0-60 mph, 0-100 mph, 60-130 mph trap times
- Quarter mile (1/4 mile) elapsed time and trap speed
- Eighth mile (1/8 mile) elapsed time and trap speed
- Full speed/time trace for each run
- Run timestamp, weather conditions (where available)
- Run location metadata

Dragy exposes run data via a mobile app; API access is pending approval. The integration will pull historical and new runs from the Dragy platform.

### MHD Flasher ECU Logs (BMW N54 — Initial Target)

MHD Flasher is a BMW ECU tuning application with a built-in data logging capability that records engine parameters at high frequency during a pull.

**Data contributed:**
- Boost pressure (requested vs. actual)
- Air/fuel ratio (AFR) and lambda
- Ignition timing and knock activity (per cylinder)
- Intake air temperature (IAT)
- Engine RPM and throttle position
- Wastegate duty cycle
- Mass air flow
- Oil temperature and coolant temperature

Log files are exported in CSV format from the MHD app and will be ingested into the dashboard for correlation with Dragy runs.

---

## Insights the Dashboard Will Surface

- **Run timeline** — chronological history of all Dragy runs with associated ECU metrics overlaid
- **Performance trends** — 0-60 and quarter mile times plotted over time, with tune version and modification notes attached to each run
- **Modification impact analysis** — before/after comparisons when a hardware or tune change is logged
- **Engine health per run** — knock events, AFR excursions, and boost deviations flagged on a per-run basis
- **Condition correlation** — IAT vs. trap speed, ambient temperature vs. ET, identifying environmental sensitivity
- **Best run breakdown** — drill into any run to see the full ECU trace alongside the GPS speed trace
- **Tune version tracking** — tag runs with tune version and map set so performance changes can be attributed to specific calibration changes

---

## Architecture Overview

The system is designed around a clean separation between data ingestion, storage, and presentation:

```
Data Sources
  ├── Dragy API          →  Run metadata + GPS traces
  └── MHD Log Files      →  ECU telemetry (CSV ingestion)

Ingestion Layer
  ├── Run matching / timestamp correlation
  └── Data normalization + validation

Storage Layer
  ├── Run records (Dragy)
  ├── ECU log records (MHD)
  └── Linked run ↔ log associations

API / Query Layer
  └── Filtered views, aggregations, export

Frontend Dashboard
  ├── Timeline view
  ├── Run detail view (GPS + ECU overlay)
  └── Trend charts
```

**Extensibility:** The ingestion layer is designed to accept additional log formats (e.g., Cobb Accessport, BM3, EcuTek) and additional Dragy-compatible timing devices in future phases. Vehicle profiles will allow the same dashboard to serve multiple platforms.

**Tech stack:** TBD pending Dragy API access approval. Architecture will be finalized once the API response shape and authentication model are confirmed.

---

## Roadmap

### Phase 1 — Data Integration (Current Focus)
- [ ] Obtain and document Dragy API access (pending approval)
- [ ] Define data models for runs, ECU logs, and linked records
- [ ] Build MHD CSV ingestion pipeline (parse, normalize, store)
- [ ] Implement Dragy API client (fetch historical runs, poll for new)
- [ ] Timestamp-based run ↔ log matching algorithm
- [ ] Local development environment with seed data from real runs

### Phase 2 — Core Dashboard
- [ ] REST or GraphQL API layer over the data store
- [ ] Timeline view: all runs sorted chronologically with key metrics
- [ ] Run detail view: Dragy GPS trace + ECU channels on a shared time axis
- [ ] Filtering by date range, tune version, modification tag
- [ ] Basic export (CSV, JSON) for individual runs and aggregates

### Phase 3 — Visualization and Analysis
- [ ] Performance trend charts (ET, trap speed, 0-60 over time)
- [ ] Modification log: record hardware and tune changes, link to surrounding runs
- [ ] Before/after comparison views keyed to modification events
- [ ] Condition-aware analysis (IAT buckets, temperature normalization)
- [ ] Knock and AFR health summary per run

### Phase 4 — Automation and Integrations
- [ ] Automatic polling of Dragy API for new runs
- [ ] Watched folder / upload endpoint for MHD log files
- [ ] Push notifications or digest emails on new run imports
- [ ] Support for additional log formats (Cobb, BM3, EcuTek, HP Tuners)
- [ ] Multi-vehicle support with per-vehicle profiles and separate run histories

---

## Target Platform (Initial)

| Component | Details |
|-----------|---------|
| Vehicle | BMW 135i / 335i (E8x / E9x chassis) |
| Engine | N54B30 (twin-turbo inline-6) |
| Tune platform | MHD Flasher |
| Performance meter | Dragy GPS Performance Meter |

Support for additional platforms (N55, S55, B58, non-BMW) is a Phase 4+ consideration and will follow once the core architecture is validated.

---

## Status

**Pre-development.** Waiting on Dragy API access approval before finalizing the tech stack and beginning implementation. Data models and ingestion architecture are being designed in parallel.

Contributions, architectural feedback, and questions are welcome via issues.
