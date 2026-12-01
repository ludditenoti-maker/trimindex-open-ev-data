# TrimIndex Open US EV Dataset (`v2026.12.01` · CC BY 4.0)

Open, reproducible US electric vehicle datasets compiled monthly from primary public records — **NHTSA** (ODI complaints, recalls, Park-Outside/Do-Not-Drive advisories, active defect investigations, NCAP crash ratings), **EPA** (`fueleconomy.gov` range and efficiency), **verified individual-car OBD/BMS battery State-of-Health (SoH) scans**, and **single-source KBB / J.D. Power / US dealer asking valuations** across **1,141 US EV trims (2020–2026)** and **80 active US EV models**.

- **Live interactive portal & methodology:** https://trimindex.com
- **Open data catalog:** https://trimindex.com/data/
- **Live statistical studies & charts:** https://trimindex.com/stats/
- **NHTSA recall & defect dossiers:** https://trimindex.com/problems/
- **80-model compatibility matrices (NACS / CarPlay / Heat Pump / V2L):** https://trimindex.com/compatibility/
- **47 shared-platform EV twin teardowns:** https://trimindex.com/platforms/
- **Zero-affiliate editorial independence:** TrimIndex carries no ads, affiliate links, dealer fees, or OEM sponsorships (https://trimindex.com/about/).
- **Machine-readable AI / agent endpoints:** https://trimindex.com/llms.txt · https://trimindex.com/llms-full.txt · https://trimindex.com/.well-known/search

---

## Snapshot Highlights (`2026-12-01` · NHTSA Records Through Nov 22, 2026)

### 1. Used EV Depreciation by Make (Unblended KBB Fair Purchase vs. Original MSRP)
Source: [`stats-datasets/used-ev-depreciation-by-make.csv`](stats-datasets/used-ev-depreciation-by-make.csv) · Live study: https://trimindex.com/stats/used-ev-depreciation-by-make/

![Used EV Depreciation by Make](charts/used-ev-depreciation-by-make.png)

| Make | Tracked Trims | Median Discount Off MSRP | Steepest Discount | Median KBB Price | Steepest Trim |
|---|---:|---:|---:|---:|---|
| Polestar | 4 | 60.7% | 68.8% | $19,025 | 2021 Polestar 2 Base |
| Volvo | 2 | 59.1% | 61.5% | $23,000 | 2022 C40 Recharge Twin |
| Tesla | 20 | 57.7% | 63.0% | $38,950 | 2020 Model S Performance |
| Volkswagen | 3 | 57.3% | 57.6% | $19,350 | 2021 ID.4 1st |
| Mercedes-Benz | 21 | 54.2% | 63.9% | $38,900 | 2023 EQS SUV 450+ |
| Nissan | 15 | 52.6% | 69.6% | $18,600 | 2020 LEAF (40 kWh) |
| Subaru | 2 | 51.7% | 55.1% | $21,750 | 2023 Solterra AWD |
| Honda | 2 | 51.1% | 51.5% | $27,500 | 2024 Prologue AWD Elite |
| Audi | 13 | 48.8% | 61.3% | $30,400 | 2022 RS e-tron GT |
| BMW | 20 | 47.0% | 65.3% | $38,700 | 2020 i3 s |

### 2. Real-World EV Battery Degradation (`86` Strictly Vetted Individual-Car OBD/BMS Scans)
Filtered from 577 raw observations to exclude range guesses, proxies, and fleet estimates. Zero of 86 vetted scans fall below the 70% warranty floor.
Source: [`stats-datasets/ev-battery-degradation-and-soh.csv`](stats-datasets/ev-battery-degradation-and-soh.csv) · Live study: https://trimindex.com/stats/ev-battery-degradation-and-soh/

![EV Battery Degradation & SoH](charts/ev-battery-degradation-and-soh.png)

| Mileage Band | Vetted Scans | Median SoH | Liquid-Cooled Median SoH | Range (Min–Max) |
|---|---:|---:|---:|---:|
| Under 25,000 mi | 41 | 96.5% | 96.7% | 74.0%–100.0% |
| 25,000–49,999 mi | 30 | 91.3% | 91.3% | 75.0%–100.0% |
| 50,000–74,999 mi | 12 | 92.1% | 93.2% | 83.0%–98.5% |
| 75,000–99,999 mi | 2 | 96.4% | 96.4% | 95.8%–97.0% |
| 100,000+ mi | 1 | 88.5% | 88.5% | 88.5%–88.5% |

### 3. NHTSA Park-Outside & Do-Not-Drive Advisory Recalls (`28` Campaigns · `143,015` Units · `18` Models)
Source: [`stats-datasets/ev-park-outside-and-fire-recalls.csv`](stats-datasets/ev-park-outside-and-fire-recalls.csv) & [`problem-datasets/ev-advisory-recalls.csv`](problem-datasets/ev-advisory-recalls.csv) · Live tracker: https://trimindex.com/problems/park-outside-recalls/

![EV Park-Outside & Fire Recalls](charts/ev-park-outside-and-fire-recalls.png)

---

## Repository Contents (`21` CSVs · `10` Charts · `7` Data READMEs)

- **`core-datasets/`** — Full fleet public-record tables (mirror of https://trimindex.com/data/):
  - `trimindex-scores.csv` — Composite & 5-dimension scores across 1,141 US EV trims
  - `recalls.csv` — All NHTSA EV recall campaigns with Park-Outside / Do-Not-Drive flags
  - `complaints-by-component.csv` — NHTSA ODI complaint counts grouped by trim & component
  - `complaint-themes.csv` — Verified owner complaint theme clusters
  - `investigations.csv` — Open & closed NHTSA ODI defect investigations (PE/EA/RQ/AQ/DP)
  - `epa-range-efficiency.csv` — Official EPA range & combined `kWh/100 mi`
  - `crash-test-ratings.csv` — NHTSA NCAP 5-star crash ratings
  - `manifest.json` + per-table `*.README.txt` schemas
- **`stats-datasets/`** — 10 live statistical benchmark tables (mirror of https://trimindex.com/stats/)
- **`problem-datasets/`** — Specialized trackers (`iccu-complaints-by-model-year.csv`, `ev-investigations.csv`, `ev-advisory-recalls.csv`, `ev-reliability-index-2026.csv`)
- **`charts/`** — 10 deterministic `1200×675` PNG charts free to embed with CC BY 4.0 attribution

---

## Citation & License

All datasets and charts in this repository are licensed under **CC BY 4.0** ([LICENSE](LICENSE)). Please cite as:

> TrimIndex (2026). *Open US Electric Vehicle Reliability, Recall, Battery Health & Depreciation Dataset (v2026.12.01)*. https://trimindex.com/data/
