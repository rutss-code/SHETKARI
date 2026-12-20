# SHETKARI — IoT & Multi-Model AI Smart Irrigation Platform

An end-to-end **smart irrigation, soil nutrient management, and crop monitoring system** combining **ESP32 sensor ingestion**, a **physics-based hardware-in-the-loop (HIL) simulator**, a **FastAPI multi-model ML inference service**, a **multilingual React dashboard** (English, Hindi, Marathi), and a **Twilio WhatsApp alert bot**.

Built as an applied **Physical / Embedded AI** prototype with graceful degradation: when edge hardware or specific ML models are offline, the backend automatically switches to deterministic physics simulation and rule-based safety fallbacks.

---

## Table of Contents

- [Key Capabilities](#key-capabilities)
- [System Architecture](#system-architecture)
- [Repository Structure](#repository-structure)
- [ML Models & Inference Service](#ml-models--inference-service)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Quick Start (Local Development)](#quick-start-local-development)
- [Environment Variables](#environment-variables)
- [API Reference](#api-reference)
- [Deployment](#deployment)
- [Known Limitations & Embedded AI Roadmap](#known-limitations--embedded-ai-roadmap)
- [License](#license)

---

## Key Capabilities

- **ESP32 Telemetry & Live/Simulated Dual Mode**: Ingests soil moisture (raw ADC `0–1023`), temperature, and humidity from an ESP32 node over HTTP (`/api/iot/live`, `/api/iot/sync`) with seamless fallback to a real-time environmental simulator.
- **Closed-Loop Physics Simulator**: Models soil moisture evaporation, rainfall absorption, heat stress, and independent **NPK (Nitrogen, Phosphorus, Potassium)** decay/leaching in real time, plus bulk synthetic CSV dataset export (`1 month` to `1 year`) for ML training.
- **Multi-Model ML Orchestration**: Serves tree-based soil moisture predictors, linear lag forecasting, fertilizer classification, LSTM sequence prediction, and CNN-based crop growth-stage classification via FastAPI.
- **Safety-First Rule Engine & Advisory**: Combines ML forecasts with deterministic threshold rules to control irrigation pump recommendations and deliver actionable advisories.
- **Computer Vision Growth-Stage Analysis**: Upload crop imagery to classify 5 growth stages (`Young Bud`, `Mature Bud`, `Early Bloom`, `Full Bloom`, `Wilted`) with confidence scores and care guidance.
- **Precision Farming & Satellite Heatmap Overlay**: Interactive Leaflet + Turf.js field boundary mapping, NDMI moisture stress heatmap overlay, grid-level resource estimation, and simulated drone mission telemetry (`/precision-farming`, `/precision-farming-satellite`).
- **Multilingual UI & Accessibility**: React dashboard localized in **English (`en`)**, **Hindi (`hi`)**, and **Marathi (`mr`)**.
- **WhatsApp Farmer Assistant**: Standalone Node.js + Twilio webhook bot (`whatsapp-bot/`) exposing live telemetry and alerts over SMS/WhatsApp.

---

## System Architecture

```mermaid
flowchart LR
    subgraph Edge["Edge / Field Layer"]
        ESP["ESP32 Sensor Node\n(Soil Moisture, Temp, Humidity)"]
        SIM["HIL Physics Simulator\n(in-memory state + decay model)"]
    end

    subgraph Backend["Backend Layer (Node.js / Express 5 — :5007)"]
        API["API Server\n(@workspace/api-server)"]
        RULES["Rule-Based Safety & Advisory Engine"]
        API <--> RULES
    end

    subgraph ML["ML Inference Service (Python / FastAPI — :8000)"]
        FAST["FastAPI Router"]
        SKL["Scikit-Learn Models\n(RF, DT, LinearReg, Fertilizer)"]
        TF["TensorFlow / Keras\n(Growth Stage CNN, LSTM)"]
        FAST --> SKL
        FAST --> TF
    end

    subgraph Clients["User & Alert Interfaces"]
        WEB["React + Vite Dashboard\n(EN / HI / MR — :5173)"]
        WA["Twilio WhatsApp Bot\n(whatsapp-bot/ — :3000)"]
    end

    ESP -- "HTTP JSON" --> API
    SIM <--> API
    API -- "REST / Multipart" --> FAST
    WEB -- "REST / Polling" --> API
    WA -- "Twilio Webhook / REST" --> API
```

---

## Repository Structure

```text
SHETKARI/
├── api/
│   └── index.ts                 # Serverless Express entry point (Vercel)
├── artifacts/
│   ├── api-server/              # Express 5 backend (@workspace/api-server)
│   │   └── src/
│   │       ├── index.ts         # Server bootstrap & env loader
│   │       ├── app.ts           # Express app & middleware setup
│   │       ├── lib/             # shared-state.ts (HIL physics + ML orchestration)
│   │       ├── routes/          # health, sensor, weather, recommendation,
│   │       │                    # simulator, predict, growth-stage, iot, precision-farming
│   │       └── services/        # satellite-service.ts, weather-service.ts
│   ├── smart-farm/              # React 19 + Vite frontend (@workspace/smart-farm)
│   │   └── src/
│   │       ├── components/      # FarmMapSelector, FieldHeatmap, layout & UI primitives
│   │       ├── pages/           # Dashboard, LiveData, Recommendation, Fertilizers,
│   │       │                    # CropAnalysis, PrecisionFarming, Simulator, Support
│   │       └── lib/             # translations.ts (EN/HI/MR), geospatial-utils.ts
│   └── mockup-sandbox/          # UI component preview workspace
├── lib/
│   ├── api-spec/                # OpenAPI 3.1 spec + Orval codegen config
│   ├── api-client-react/        # Generated React Query hooks & fetch client
│   ├── api-zod/                 # Generated Zod validation schemas
│   └── db/                      # Drizzle ORM + PostgreSQL scaffolding
├── ml/
│   ├── predict.py               # Standalone CLI inference script for LSTM
│   └── soil_moisture_lstm.h5    # Trained LSTM soil moisture model (404 KB)
├── ml-service/
│   ├── main.py                  # FastAPI inference server (all 6 models)
│   ├── requirements.txt         # Pinned Python dependencies (scikit-learn==1.6.1)
│   ├── soil_moisture_lstm.h5    # LSTM soil moisture model (404 KB)
│   ├── decision_tree_model.pkl  # DecisionTreeRegressor (moisture)
│   ├── random_forest_model.pkl  # RandomForestRegressor (moisture)
│   ├── time_series_model.pkl    # LinearRegression (3-lag forecast)
│   ├── fertilizer_model.pkl     # DecisionTreeClassifier (fertilizer)
│   ├── growth_stage_model.keras # Keras Functional CNN (~28 MB, 5 stages)
│   └── inspect_models.py        # Utility to inspect pickled model metadata
├── scripts/
│   └── src/verify-ai.ts         # Smoke test script for /api/growth-stage (uses green_test.jpg, pink_test.jpg)
├── whatsapp-bot/                # Standalone Twilio WhatsApp webhook server
├── render.yaml                  # Render blueprint for ml-service
├── vercel.json                  # Vercel static rewrite configuration
└── package.json                 # npm workspaces root config
```

---

## ML Models & Inference Service

All HTTP inference endpoints are served by [`ml-service/main.py`](ml-service/main.py) on port `8000`.

| Model | Artifact | Type | Inputs | Output | Fallback When Unavailable |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Soil Moisture (RF)** | `ml-service/random_forest_model.pkl` | `RandomForestRegressor` | `temperature`, `humidity`, `rain`, `prev_moisture` | Predicted soil moisture (%) | Heuristic decay/rain estimate |
| **Soil Moisture (DT)** | `ml-service/decision_tree_model.pkl` | `DecisionTreeRegressor` | `temperature`, `humidity`, `rain`, `prev_moisture` | Predicted soil moisture (%) | Heuristic decay/rain estimate |
| **Moisture Forecasting** | `ml-service/time_series_model.pkl` | `LinearRegression` | 3 lag values (`[lag_1, lag_2, lag_3]`) | Next-step forecast (%) | Moving average |
| **Fertilizer Advisor** | `ml-service/fertilizer_model.pkl` | `DecisionTreeClassifier` | `N`, `P`, `K`, `temperature`, `humidity`, `soilMoisture` | Fertilizer label + confidence | `503` (backend uses rule-based catalog) |
| **Growth Stage CV** | `ml-service/growth_stage_model.keras` | Keras `Functional` CNN (`224×224` RGB) | Uploaded plant image | Stage label (5 classes), confidence, care tip | Simulated stage response |
| **Soil Moisture LSTM** | `ml-service/soil_moisture_lstm.h5` | Keras LSTM (`1×12×4` sequence) | 12 timesteps of `[soilMoisture, temp, humidity, rain]` | Next-step moisture (%) | Linear decay fallback |

> **Reproducibility note:** The scikit-learn `.pkl` artifacts were serialized with `scikit-learn==1.6.1`, which is pinned in [`ml-service/requirements.txt`](ml-service/requirements.txt). You can inspect loaded model metadata locally with `python ml-service/inspect_models.py`.

---

## Tech Stack

- **Frontend**: React 19, Vite 7, TypeScript 5.9, Tailwind CSS v4, Radix UI, Framer Motion, Recharts, TanStack Query, Wouter
- **Backend API**: Node.js, Express 5, TypeScript, Zod, Axios, Multer, Pino, esbuild
- **ML Service**: Python 3.10/3.11, FastAPI, Uvicorn/Gunicorn, TensorFlow/Keras, scikit-learn, joblib, NumPy
- **Edge / Messaging**: ESP32 (HTTP JSON sensor endpoint), Twilio WhatsApp Webhook (Express 4)
- **Shared Tooling**: npm workspaces, OpenAPI 3.1 + Orval codegen, Drizzle ORM (PostgreSQL schema scaffold)

---

## Prerequisites

- **Node.js** `>= 20` (with **npm** — this repository uses `package-lock.json` and npm workspaces)
- **Python** `3.10` or `3.11` (recommended for `tensorflow-cpu` compatibility)
- *(Optional)* ESP32 board serving JSON (`{ "soil": ..., "temp": ..., "hum": ... }`) on your LAN
- *(Optional)* Twilio sandbox credentials for the WhatsApp bot

---

## Quick Start (Local Development)

Run each service in its own terminal from the repository root.

### 1. Install JavaScript dependencies

```bash
npm install
```

### 2. Start the Python ML Service (`:8000`)

```bash
cd ml-service
python3.11 -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

Verify health: `curl http://localhost:8000/`

### 3. Start the Backend API Server (`:5007`)

```bash
npm run dev -w @workspace/api-server
```

Verify health: `curl http://localhost:5007/api/healthz`

> `PORT` is required by `artifacts/api-server/src/index.ts`; the `dev` script already sets `PORT=5007`.

### 4. Start the Smart Farm Frontend (`:5173`)

```bash
npm run dev -w @workspace/smart-farm
```

Open `http://localhost:5173`.

### 5. *(Optional)* Start the WhatsApp Bot (`:3000`)

```bash
cd whatsapp-bot
cp .env.example .env           # Fill in Twilio credentials
npm install
npm start
```

### Production Build & Typecheck

```bash
npm run typecheck              # Typecheck shared libs and all workspaces
npm run build -w @workspace/api-server
npm run build -w @workspace/smart-farm
```

---

## Environment Variables

### API Server (`artifacts/api-server`)

| Variable | Default | Description |
| :--- | :--- | :--- |
| `PORT` | *(required; `5007` in `dev`)* | HTTP port for the Express API server |
| `ML_SERVICE_URL` | `http://localhost:8000` | Base URL of the FastAPI ML inference service |
| `ESP32_BASE_URL` | *(local LAN default)* | HTTP endpoint of the ESP32 sensor node |

### WhatsApp Bot (`whatsapp-bot/.env`)

See [`whatsapp-bot/.env.example`](whatsapp-bot/.env.example):

| Variable | Description |
| :--- | :--- |
| `PORT` | Webhook server port (default `3000`) |
| `TWILIO_ACCOUNT_SID` | Twilio Account SID |
| `TWILIO_AUTH_TOKEN` | Twilio Auth Token |
| `TWILIO_WHATSAPP_NUMBER` | Twilio WhatsApp sender (e.g., `whatsapp:+14155238886`) |

---

## API Reference

### Express API Server (`/api` on `:5007`)

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` | `/api/healthz` | Service health check |
| `GET` | `/api/iot/live` | Poll ESP32 node directly for live ADC soil moisture, temperature, humidity |
| `GET` | `/api/iot/status` | Report ESP32 connection status |
| `POST` | `/api/iot/sync` | Push live `{ soilRaw, temperature, humidity }` readings into shared state |
| `GET` | `/api/simulator/config` | Read simulator slider values and ML model toggles |
| `POST` | `/api/simulator/config` | Update simulator parameters and trigger immediate inference |
| `GET` | `/api/simulator/latest` | Fetch latest telemetry + ML outputs |
| `POST` | `/api/simulator/bulk` | Generate and download synthetic CSV datasets (`1-month` to `1-year`) |
| `GET` | `/api/predict-moisture` | Request 12-step LSTM soil moisture prediction |
| `GET` | `/api/recommendation` | Combined rule + ML irrigation and fertilizer advisory |
| `POST` | `/api/growth-stage` | Multipart image upload (`image`, max 5 MB) forwarded to CNN classifier |
| `GET` | `/api/precision-farming/data` | Parcel weather, satellite heatmap overlay, grid stress analysis, and resource totals |

### FastAPI ML Service (`:8000`)

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` | `/` | Health check reporting loaded status of all 6 models |
| `POST` | `/predict` | LSTM 12-timestep moisture prediction |
| `POST` | `/predict/soil-moisture` | Single-step Random Forest or Decision Tree prediction (`?model_type=random_forest\|decision_tree`) |
| `POST` | `/predict/forecast` | 3-lag linear moisture forecast |
| `POST` | `/predict/fertilizer` | Fertilizer class prediction + confidence |
| `POST` | `/predict/growth-stage` | Image upload (`file`) growth-stage CNN inference |

Interactive OpenAPI docs for the ML service are auto-generated at `http://localhost:8000/docs`.

---

## Deployment

- **ML Service (Render)**: Configured in [`render.yaml`](render.yaml) (`rootDir: ml-service`, Python `3.10.0`, Gunicorn + `UvicornWorker`).
- **Frontend (Vercel)**: Configured in [`vercel.json`](vercel.json) to serve `artifacts/smart-farm/dist/public`.
- **API Serverless Entry**: [`api/index.ts`](api/index.ts) re-exports the Express app for serverless hosting.

---

## Known Limitations & Embedded AI Roadmap

### Current Engineering Limitations
- **State persistence**: Telemetry and simulator history currently live in memory (`shared-state.ts`); PostgreSQL/Drizzle schemas in `lib/db` are scaffolded but not yet wired to runtime routes.
- **Hardcoded LAN defaults**: `ESP32_BASE_URL` defaults to a local development IP and should always be supplied via environment variable in production or multi-user deployments.
- **Automated test suite**: End-to-end tests and GitHub Actions CI checks are not yet configured (a growth-stage smoke test script is included at `scripts/src/verify-ai.ts`).

### Planned Research & Embedded AI Next Steps
1. **On-device inference & quantization**: Convert the LSTM and growth-stage CNN models to **TensorFlow Lite / INT8 quantized** artifacts and benchmark latency, RAM, and flash footprint for edge/MCU targets (e.g., ESP32-S3 / ARM Cortex-M).
2. **Low-overhead edge transport**: Replace HTTP polling with **MQTT / WebSockets** for deterministic telemetry delivery and actuator feedback.
3. **Closed-loop firmware & hardware safety**: Publish versioned ESP32 firmware alongside hardware watchdog and failsafe pump-cutoff logic.
4. **Satellite data & firmware**: Publish versioned ESP32 firmware with hardware watchdog failsafes, and connect live satellite imagery APIs to the precision-farming grid engine.
5. **CI & reproducibility**: Pin all Python/Node lockfiles, add unit/integration tests, and automate typecheck + build verification via GitHub Actions.

---

## License

This project is licensed under the **MIT License** (see `package.json`).
