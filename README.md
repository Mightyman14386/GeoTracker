# GeoTracker

**An education-first network observability and security visualization platform.**

GeoTracker turns network connections and geospatial security incidents into an interactive globe, helping users understand which processes communicate with remote endpoints, why connections are flagged, and how network security controls work.

Originally developed as a collaborative project at **MadHacks 2026**.

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-backend-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Databricks](https://img.shields.io/badge/Databricks-SQL-FF3621?logo=databricks&logoColor=white)](https://www.databricks.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## Overview

Network activity is often presented as raw IP addresses and process lists that are difficult to interpret. GeoTracker combines process-level connection monitoring, IP geolocation, incident analytics, and explainable security rules in a single interface.

The application has two operating modes: a read-only hosted experience for exploring security incidents and educational scenarios, and a local Windows agent for observing device traffic and experimenting with security controls.

## Features

- **Interactive network globe:** Visualize source and destination coordinates, explore severity-coded routes, and filter incidents by IP address, description, and severity.
- **Local network monitoring:** Associate outbound connections with processes, process ancestry, remote IP addresses, geographic locations, and autonomous system information.
- **Explainable security insights:** Classify connections using rule-based heuristics and show the reasons behind flagged activity.
- **Geofencing and quarantine:** Preview and manage local Windows firewall rules and supported quarantine/restore workflows, with a dry-run mode and protected-process safeguards.
- **Cloud incident analytics:** Retrieve geospatial incident records from Databricks SQL using a cached, asynchronous query workflow. An optional background export worker reconciles local observations with the warehouse.
- **Activity and persistence:** Maintain a local SQLite audit history and stream operation updates through Server-Sent Events (SSE).
- **Educational scenarios:** Explore simulated threats and security concepts without requiring live device monitoring.

## Architecture

```mermaid
flowchart LR
    subgraph Local[Local Windows mode]
        OS[Network connections and processes] --> Collector[Python collection and classification]
        Collector --> API[FastAPI local API]
        API --> DB[(SQLite audit and state)]
        API --> Controls[Windows security controls]
        Collector --> Export[Optional background export]
    end
    Export -.-> Warehouse[(Databricks SQL)]
    Warehouse --> Feed[Cached incident feed]
    Feed --> API
    Feed --> Hosted[Read-only hosted API]
    API --> UI[React and D3 globe]
    Hosted --> UI
```

The frontend consumes REST endpoints and, in local mode, operation events. Security decisions remain in the backend. The hosted application deliberately uses a separate API entry point that does not expose local administrative actions.

### Engineering highlights

| Component | Implementation |
| --- | --- |
| Incident retrieval | Asynchronous Databricks SQL queries, cached snapshots, result chunking, and stale-data recovery |
| Visualization | React, D3 geographic projections, route geometry, and incident filtering |
| Local monitoring | Python, psutil, MaxMind GeoIP, and process ancestry inspection |
| Persistence | SQLite, parameterized queries, audit events, and geofence state replay |
| Event delivery | Thread-safe bounded event buffer, SSE, and reconnect support |
| Cloud export | Optional background synchronization, batched SQL MERGE operations, and deduplication |
| Deployment | FastAPI/Uvicorn serving built Vite assets and same-origin API requests |

## Getting started

### Prerequisites

- Python 3.11 or newer
- Node.js 22 and npm
- Windows 10/11 for local device monitoring and Windows security controls
- Optional: a Databricks workspace and SQL warehouse for the incident feed
- Optional: MaxMind GeoLite2 City and ASN databases for local IP geolocation

Clone the standalone repository:

```bash
git clone https://github.com/Mightyman14386/GeoTracker.git
cd GeoTracker
```

### Option A — Read-only application

Run the following from the repository root (use `python3` instead of `python` if necessary):

```bash
python manage.py install
python manage.py build
python manage.py start
```

Open **http://localhost:8000**. The `PORT` environment variable can override the default port.

This starts the hosted application locally. Educational scenarios are available without a live monitoring agent; a configured Databricks connection is required for warehouse-backed incident records. This mode does not inspect your device's network connections or modify its firewall.

### Option B — Local Windows monitoring

From the repository root in PowerShell:

```powershell
python manage.py install
Copy-Item backend/.env.example backend/.env
```

Before starting the agent, edit `backend/.env` and explicitly set the following for a safe initial run:

```dotenv
DEMO_MODE=true
ENFORCE_FIREWALL=false
DATABRICKS_EXPORT_ENABLED=false
```

The example environment file may enable firewall enforcement; explicitly disable it for initial exploration. Keep the local backend bound to loopback and run without administrator elevation for dry-run exploration.

Start the backend in one PowerShell terminal:

```powershell
cd backend
.\venv\Scripts\python.exe run.py --no-elevate --host 127.0.0.1
```

In another terminal, from the repository root:

```powershell
cd frontend
npm run dev
```

Open **http://localhost:5173**. The backend API is available at `http://127.0.0.1:8000`.

For actual geolocation, obtain the GeoLite2 City and ASN `.mmdb` files from [MaxMind](https://www.maxmind.com/en/geolite2/signup) and place them in `backend/data/`. Without these files, the application uses a fallback mode; fallback coordinates are not verified geographic locations. Do not commit the database files unless their license permits redistribution.

## Databricks configuration

Configure server-side environment variables in `backend/.env` for local use or through the hosting provider for deployment:

```dotenv
DATABRICKS_HOST=https://your-workspace.cloud.databricks.com
DATABRICKS_CLIENT_ID=your-service-principal-id
DATABRICKS_CLIENT_SECRET=your-service-principal-secret
DATABRICKS_WAREHOUSE_ID=your-warehouse-id
```

The service principal needs SQL warehouse access and read permissions for `workspace.default.geospatial_incidents`. Optional export requires appropriate write permissions. The default feed refresh interval is 30 seconds, with browser polling every 3 seconds; the cached design avoids executing a warehouse query for every browser request.

Never commit credentials or expose them through frontend environment variables. See [Databricks setup](backend/DATABRICKS.md) for authentication alternatives and query behavior.

## API overview

| Method | Endpoint | Purpose | Mode |
| --- | --- | --- | --- |
| GET | `/api/health` | Service health | Both |
| GET | `/api/capabilities` | Available features | Both |
| GET | `/api/incidents` | Cached incident snapshot | Both |
| GET | `/api/connections` | Live device connection snapshot | Local |
| GET | `/api/audit` | Audit history | Local |
| GET | `/api/events/stream` | Live operation events | Local |
| GET | `/api/geofence/state` | Active geofence state | Local |
| GET | `/api/quarantine/list` | Quarantine records | Local |

The hosted API returns empty or unavailable responses for device-specific features. See the [API contract](backend/API_CONTRACT.md) for local control endpoints, response formats, and error handling.

## Repository structure

```text
GeoTracker/
├── backend/
│   ├── server.py              # Local API
│   ├── hosted.py              # Read-only hosted API
│   ├── connections.py         # Network connection collection
│   ├── geo.py                 # IP geolocation
│   ├── threats.py             # Rule-based classification
│   ├── incidents.py           # Databricks incident feed
│   ├── databricks_export.py   # Background export and reconciliation
│   ├── db.py                  # SQLite persistence
│   ├── events.py              # Event bus and SSE
│   ├── geofence.py            # Geofence orchestration
│   ├── firewall.py            # Windows firewall integration
│   ├── quarantine.py          # Local quarantine workflows
│   └── test_*.py              # Backend test suites
├── frontend/
│   ├── src/                   # React components and API client
│   └── tests/                 # Unit and browser tests
├── manage.py                  # Install, build, and start commands
├── render.yaml                # Render blueprint
└── DEPLOYMENT.md              # Deployment instructions
```

## Development and verification

Run the incident backend tests from `backend/` after installing dependencies:

```powershell
.\venv\Scripts\python.exe -m unittest test_incidents -v
```

From `frontend/`:

```bash
npm test
npm run build
npx playwright install chromium
```

With the development application running, execute `npm run test:browser` for the browser integration suites. The repository also includes tests for persistence, geofencing, export, event delivery, threat rules, and quarantine safeguards. See [testing notes](TESTING.md) and [failure checks](FAILURE_CHECKS.md); some older setup notes predate the current frontend and hosted architecture.

## Deployment

The read-only application can be deployed as a Python web service on Render. Use the repository root as the service root, Node.js 22, and `/api/health` as the health-check path.

**Build command**

```bash
pip install -r backend/requirements.txt && npm ci --prefix frontend --include=dev && python manage.py build
```

**Start command**

```bash
python -m uvicorn hosted:app --app-dir backend --host 0.0.0.0 --port $PORT
```

The original hackathon `render.yaml` and deployment guide may still reference the former `GeoTracker/` subdirectory. For the standalone repository, remove `rootDir: GeoTracker` from the blueprint and select the repository root in Render.

Restrict access at the hosting layer if incident records are private: the hosted incident feed is not an authenticated multi-tenant service.

## Limitations and responsible use

GeoTracker is a hackathon prototype for education and network awareness, not an enterprise endpoint detection or prevention product. IP geolocation is approximate; shared hosting, CDNs, VPNs and anycast can make attribution misleading. Rule-based classifications are not proof of malicious activity. Local enforcement and quarantine can disrupt applications or files; keep dry-run enabled during exploration and use only on devices you own or are authorized to manage. Do not expose the local administrative API publicly.

## Contributors and license

Built collaboratively at MadHacks 2026. This standalone repository originates from the [original team repository](https://github.com/Mightyman14386/Madhacks2026). See the [commit history](https://github.com/Mightyman14386/GeoTracker/commits/main/) for individual contributions.

Released under the [MIT License](LICENSE). Third-party software and geolocation data remain subject to their respective licenses.
