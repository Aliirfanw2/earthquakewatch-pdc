# EarthquakeWatch

EarthquakeWatch is a real-time earthquake monitoring pipeline and dashboard built with Flask, pandas, and PySpark. It combines historical and near-live processing workflows for data collection, analysis, hotspot detection, and alert generation.

## Overview

- Collect earthquake data from the USGS feed.
- Process and classify records for global and Pakistan-focused views.
- Interactive dashboard: summaries, charts, map layers, and tables.
- Spark batch analytics for trends and hotspot summaries.
- Socket-based feed and Spark streaming for simulated real-time alerts.
- Amdahl benchmark comparing theoretical and measured speedup.

## Repository layout

| Path | Role |
|------|------|
| `app.py` | Flask application and API routes |
| `requirements.txt` | Runtime dependencies for the dashboard and download script |
| `requirements-pipeline.txt` | Adds PySpark and matplotlib for local pipeline jobs |
| `data/` | Dataset directory (`earthquakes.csv` is gitignored by default) |
| `output/` | Generated assets (for example `speedup_chart.png`) |
| `scripts/` | Numbered pipeline scripts |
| `templates/index.html` | Dashboard template |
| `docs/` | Optional assets such as screenshots |

## Prerequisites

- Python 3.10+ (see `.python-version`)
- Java (for PySpark)
- Apache Spark on `PATH` for Spark scripts
- Hadoop (optional, for HDFS workflow in `scripts/02_upload_hdfs.sh`)

## Setup

### Clone

```bash
git clone https://github.com/YOUR_ORG/YOUR_REPO.git
cd YOUR_REPO
```

### Virtual environment

**Windows**

```powershell
python -m venv .venv
.\.venv\Scripts\activate
python -m pip install --upgrade pip
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

### Install dependencies

```bash
pip install -r requirements.txt
```

For Spark and benchmark scripts locally:

```bash
pip install -r requirements-pipeline.txt
```

### Data and run

```bash
python scripts/01_download_data.py
python app.py
```

Open `http://localhost:5001` in a browser.

### Optional: GitHub link in the dashboard

Set the environment variable `GITHUB_REPOSITORY_URL` to your team’s public repository URL (for example `https://github.com/your-org/your-repo`). If unset, in-app GitHub buttons default to `https://github.com`.

On Vercel, `VERCEL` is set automatically; `/api/refresh-run` returns HTTP 501 there—run refresh scripts on your own machine when needed.

## Pipeline scripts

1. `scripts/01_download_data.py` — USGS download and CSV preparation  
2. `scripts/02_upload_hdfs.sh` — Upload CSV to HDFS  
3. `scripts/03_batch_analysis.py` — Spark batch analysis  
4. `scripts/04_hotspot.py` — Hotspot grid detection  
5. `scripts/05_stream_feed.py` — Stream CSV over TCP  
6. `scripts/06_stream_alert.py` — Spark streaming alerts  
7. `scripts/07_amdahl.py` — Amdahl benchmark chart  

## API endpoints

- `GET /` — Dashboard  
- `GET /api/summary` — Aggregated statistics  
- `GET /api/earthquakes` — Full dataset with alert levels  
- `GET /api/hotspots` — Top hotspot cells  
- `GET /api/pakistan` — Pakistan-only records  
- `GET /api/recent` — Most recent records  
- `GET /api/speedup` — Benchmark chart image  
- `POST /api/refresh-run` — Local refresh (disabled on Vercel)  

## Vercel

The repository includes `vercel.json` for deployment with `@vercel/python`. Use `requirements.txt` for the serverless runtime; use `requirements-pipeline.txt` for full local Spark workflows.

## License

Specify a license for your team’s fork (for example MIT) when you publish the repository.
