<div align="center">
  <img src="./frontend/public/netra-logo.png" alt="NETRA Logo" width="96" />
  <h1>NETRA — City-Wide AI Vehicle Tracking & Traffic Intelligence</h1>
  <p><strong><em>"The city, in motion."</em></strong></p>
  <p>
    Probabilistic ANPR, cross-camera corridor forensics, point-to-point speed-trap & cloned-plate fraud detection, and human-in-the-loop civic operations across a 20-node urban surveillance grid.
  </p>

  <p>
    <img src="https://img.shields.io/badge/Frontend-React%2019%20%7C%20TypeScript%20%7C%20Vite%208-0ea5e9?style=for-the-badge" alt="Frontend Stack" />
    <img src="https://img.shields.io/badge/Backend-FastAPI%20%7C%20SQLAlchemy%20%7C%20WebSockets-10b981?style=for-the-badge" alt="Backend Stack" />
    <img src="https://img.shields.io/badge/Vision-YOLO%20%7C%20Zero--DCE%20%7C%20Indian%20ANPR-f59e0b?style=for-the-badge" alt="AI Stack" />
    <img src="https://img.shields.io/badge/GIS%20%26%203D-Leaflet%20%7C%20Three.js%20%7C%20Recharts-6366f1?style=for-the-badge" alt="Visualization Stack" />
  </p>
</div>

<p align="center">
  <img src="./docs/screenshots/login.png" alt="NETRA Operations Intelligence Console Login" width="100%" />
</p>

---

## Why NETRA?

Urban traffic command centers drown in raw CCTV frames while still struggling to answer three high-stakes operational questions in real time:
1. *Where was a flagged or emergency vehicle last observed across city corridors?*
2. *Is a vehicle's OCR plate reading trustworthy enough to act on—or distorted by motion blur, glare, or plate cloning?*
3. *How do we empower dispatchers with AI speed while preserving strict privacy guardrails and legal auditability?*

**NETRA** solves this with a full-stack **Probabilistic AI + Human Verification** platform built around 20 live camera nodes across East Delhi's **Krishna Nagar (`CAM-KN-01..10`)** and **Gandhi Nagar (`CAM-GN-01..10`)** corridors—designed strictly to the specifications of [`docs/PRD.md`](./docs/PRD.md) and [`docs/DECISIONS.md`](./docs/DECISIONS.md).

---

## Live Platform Tour

### 1. Executive Operations Dashboard & 3D Corridor Telemetry
Real-time KPI strip (active vehicles, camera health, live alert backlog, average OCR confidence), an interactive **Three.js 3D Corridor Volume Distribution** view, and a live **Camera Watch** feed with bounding-box overlays.

<p align="center">
  <img src="./docs/screenshots/dashboard.png" alt="NETRA Dashboard" width="100%" />
</p>

---

### 2. Tactical GIS City Map & Discrete Observation Sequences
Interactive **Leaflet** city map plotting all 20 surveillance nodes (`KN-01..10`, `GN-01..10`), AI-estimated road paths, priority incident markers, and numbered multi-camera checkpoints (`1 -> 2 -> 3 -> 4`)—rendered with explicit non-GPS epistemic restraint.

<p align="center">
  <img src="./docs/screenshots/city-map.png" alt="NETRA Tactical GIS City Map" width="100%" />
</p>

---

### 3. Live Camera Network & Vehicle Forensic Dossier
<table>
  <tr>
    <td width="50%">
      <img src="./docs/screenshots/cameras.png" alt="Camera Network Operations" />
      <p align="center"><em><strong>Camera Network Operations:</strong> 20/20 live feeds with real-time bounding boxes, vehicle classification, and speed overlays.</em></p>
    </td>
    <td width="50%">
      <img src="./docs/screenshots/vehicle-search.png" alt="Vehicle Search & Evidence Dossier" />
      <p align="center"><em><strong>Forensic Vehicle Dossier:</strong> Cropped plate evidence, full camera frame, immutable raw vs. normalized OCR, and 4-checkpoint journey timeline.</em></p>
    </td>
  </tr>
</table>

---

### 4. Alert Triage Center, Traffic Analytics & Edge AI Portal
<table>
  <tr>
    <td width="33%">
      <img src="./docs/screenshots/alerts.png" alt="Incident and Alert Triage Center" />
      <p align="center"><em><strong>Alert Triage Center:</strong> Watchlist matches (<code>STOLEN</code>, <code>EMERGENCY_AMBULANCE</code>, <code>WARRANT_ADVISORY</code>) with structured triage workflow.</em></p>
    </td>
    <td width="33%">
      <img src="./docs/screenshots/analytics.png" alt="Traffic Analytics" />
      <p align="center"><em><strong>Traffic Analytics:</strong> Hourly volume & speed curves, busiest intersections, 30-day violations, and peak rush windows.</em></p>
    </td>
    <td width="33%">
      <img src="./docs/screenshots/detection-portal.png" alt="Edge AI Detection Portal" />
      <p align="center"><em><strong>Edge AI Portal:</strong> Per-camera image ingestion powered by custom YOLO weights (<code>best.pt</code>) & plate dataset registry.</em></p>
    </td>
  </tr>
</table>

---

## System Architecture

```mermaid
flowchart LR
    subgraph Edge["Edge & Ingestion Layer"]
        Cams["20 City CCTV Nodes\n(CAM-KN-01..10 / CAM-GN-01..10)"]
        Portal["AI Detection Portal\n(Image & Frame Upload)"]
    end

    subgraph AI["Computer Vision & 4-Pillar AI Engine"]
        DCE["Zero-DCE Low-Light\nEnhancement (zero_dce.pth)"]
        YOLO["YOLO Vehicle & Plate\nDetection (best.pt / yolo11m / yolo11s)"]
        OCR["ANPR + Bayesian Indian\nSyntax Rectifier (O<->0, 8<->B)"]
        Speed["Speed-Trap & Cloned\nPlate Anomaly Engine"]
    end

    subgraph Core["FastAPI + SQLAlchemy Core"]
        API["REST API v1\n(/auth, /cameras, /detections, /routes,\n/search, /alerts, /analytics, /audit, /export)"]
        WS["WebSocket Telemetry\n(/ws/telemetry)"]
        DB[("SQLite / PostgreSQL\nDetections, OCR Revisions,\nWatchlists, Audit Logs")]
    end

    subgraph UI["React 19 + TypeScript SPA"]
        Dash["Operations Dashboard\n(Three.js 3D + KPIs)"]
        GIS["Leaflet Tactical GIS\n& Vehicle Dossier"]
        Triage["Alert Triage &\nTraffic Analytics"]
    end

    Cams --> DCE --> YOLO --> OCR --> Speed
    Portal --> YOLO
    Speed --> API --> DB
    API --> WS
    API --> Dash & GIS & Triage
    WS --> Dash
```

---

## Core Capabilities & Engineering Highlights

### 4-Pillar AI & Forensics Pipeline (`ai_pipeline/` & `backend/app/services/`)
| Pillar | Modules | What It Does |
| :--- | :--- | :--- |
| **1. Deep ANPR & Indian Syntax Rectifier** | `anpr_engine.py`, `indian_syntax_rectifier.py`, `preprocessor.py`, `super_resolution.py`, `two_line_plate_handler.py` | Combines CLAHE contrast enhancement, Zero-DCE low-light recovery (`zero_dce.pth`), Hough orientation deskewing, two-line plate stitching, and Bayesian confusion-matrix repair (`O↔0`, `8↔B`, `I↔1`, `Z↔2`, `S↔5`) aligned with Indian Motor Vehicles Act formats. |
| **2. Spatiotemporal Speed-Trap & Anti-Cloning** | `trajectory_engine.py`, `speed_trap_service.py`, `distance_service.py` | Computes corridor road distances (`1.22x` urban detour factor over Haversine) between camera sightings, flags section speeding, and isolates physically impossible transits (`>160 km/h`) as **`SUSPICIOUS_CLONED_PLATE`**. |
| **3. Corridor Analytics & LoS Scoring** | `analytics_engine.py`, `api/v1/analytics.py` | Aggregates detection events vs. unique vehicles, computes Level-of-Service (`LoS A`–`LoS F`) congestion metrics, busiest junctions, and rush-hour peak windows. |
| **4. Real-Time Watchlist & Alert Triage** | `alert_engine.py`, `api/v1/alerts.py` | Evaluates incoming detections against active watchlists (`STOLEN`, `EMERGENCY_AMBULANCE`, `WARRANT_ADVISORY`) with an auditable state machine (`NEW` → `ACKNOWLEDGED` → `ASSIGNED` / `ESCALATED` / `RESOLVED` / `DISMISSED`). |

### Privacy Guardrails & Operational Restraints
- **Probabilistic Language Mandate:** AI outputs are framed strictly as *Possible watchlist match*, *Review required*, or *Camera observation sequence*—never automated guilt or punitive citations.
- **Dual-Storage Plate Immutability:** Every detection preserves the original `raw_plate_text` alongside `normalized_plate_text`. Operator corrections append an immutable entry in `ocr_corrections` with a mandatory reason enum.
- **Epistemic Restraint on Maps:** Route views display discrete numbered camera observations with timestamps rather than simulated continuous GPS tracking.
- **Strict Out-of-Scope Boundaries:** Zero facial recognition, driver identification, DMV owner lookups, or predictive crime scoring.

---

## Repository Structure

```text
├── ai_pipeline/                  # Standalone 4-pillar ANPR, trajectory & training suite
│   ├── unified_engine.py         # UnifiedCityTrafficAI orchestrator
│   ├── anpr_engine.py            # Deep OCR + preprocessing pipeline
│   ├── indian_syntax_rectifier.py# Bayesian Indian plate grammar repair
│   ├── trajectory_engine.py      # Cross-camera route reconstruction
│   ├── train_crnn.py             # Custom PyTorch CRNN + CTC Loss trainer
│   └── ...                       # Benchmark, super-res, & multi-vehicle scripts
├── backend/                      # FastAPI + SQLAlchemy + WebSocket backend
│   ├── app/
│   │   ├── api/v1/               # auth, cameras, detections, routes, search, alerts, analytics, audit, export, health, hospitals
│   │   ├── core/                 # Config, DB session, JWT & RBAC security
│   │   ├── models/               # SQLAlchemy ORM models (10 domain tables)
│   │   ├── schemas/              # Pydantic v2 request/response schemas
│   │   └── services/             # AI pipeline, speed trap, alert engine, audit & distance services
│   ├── alembic/                  # Database schema migrations
│   ├── data/                     # Precomputed 20-node camera distance matrix
│   ├── models/                   # best.pt & zero_dce.pth low-light model weights
│   ├── tests/                    # Pytest integration suite
│   └── seed_data.py              # Auto-seeder for 20 cameras, routes, hospitals & alerts
├── frontend/                     # React 19 + TypeScript + Vite 8 + Tailwind CSS v4 SPA
│   ├── src/
│   │   ├── components/           # Three.js NetworkFlow3D, Leaflet TacticalMap, EvidenceReviewModal, etc.
│   │   ├── pages/                # Dashboard, VehicleSearch, CameraOps, CityMap, AlertCenter, Analytics, AI Portal
│   │   ├── services/             # Typed API client & live data adapters
│   │   └── data/                 # Ambulance priority, speed-trap, and corridor datasets
│   └── package.json
├── docs/                         # Authoritative specs & live screenshots
│   ├── PRD.md                    # Product Requirements Document
│   ├── DECISIONS.md              # Architectural Decision Records (ADRs 001–005)
│   ├── TRACEABILITY.md           # Full requirements traceability matrix
│   └── screenshots/              # Verified live UI captures
├── best.pt                       # Custom trained YOLO plate/vehicle weights
├── yolo11m.pt                    # YOLO11 medium model weights
└── yolo11s.pt                    # YOLO11 small model weights
```

---

## Quick Start

### Prerequisites
- **Python 3.11+**
- **Node.js 20+** and **npm**

### 1. Start the FastAPI Backend (Auto-Seeds on First Run)
```bash
cd backend
python -m venv venv

# Windows:
.\venv\Scripts\activate
# Linux/macOS:
# source venv/bin/activate

pip install -r requirements.txt
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```
- **API Swagger Docs:** `http://127.0.0.1:8000/docs`
- On startup, if the database is empty, `app.main` automatically seeds **20 cameras**, **hospitals**, **watchlists**, **multi-camera vehicle journeys**, and **sample alerts** into SQLite (`traffic_analytics.db`).

### 2. Start the Frontend Console
```bash
cd frontend
npm install
npm run dev
```
- **Operations Console:** `http://localhost:5173`
- **Standalone Detection Portal:** `http://localhost:5173/detection`
- **Demo Sign-In:** Use `ava.chen@cityops.gov` (Operator) with password `citypulse` (or any email + 4+ character password; prefix `noor` for Analyst or `eli` for Administrator).

### 3. Run Standalone AI Verification & Backend Tests
```bash
# Backend automated test suite
cd backend
python -m pytest -v tests/test_backend.py

# Standalone 4-pillar AI pipeline suite
python ai_pipeline/test_full_suite.py
python ai_pipeline/benchmark_test.py
```

---

## Contributors

| Contributor | GitHub | Core Ownership |
| :--- | :--- | :--- |
| **Divyansh Somani** | [@somanidivyansh2007-design](https://github.com/somanidivyansh2007-design) | React 19 + TypeScript Frontend, 3D/GIS UI, Standalone AI Pipeline & YOLO11 Weights |
| **Devin Gupta** | [@devingupta26](https://github.com/devingupta26) | FastAPI Backend, SQLAlchemy/Alembic Schema, Speed-Trap Services, PRD & Architecture Specs |
