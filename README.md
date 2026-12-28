# TrainFlow Dashboard

**TrainFlow** is an end-to-end railway vibration monitoring, real-time telemetry, signal processing, and AI-assisted train detection platform. It combines field-deployed accelerometer hardware (**ADXL335**, **ADS1115**, **ESP32** over Wi-Fi / **SIM7670C 4G LTE**, and **dsPIC33CK256MP502** real-time FFT DSP), an **MQTT** ingestion pipeline, a **Node.js / Express + MongoDB** backend, and a **React + TypeScript + Vite** monitoring dashboard.

---

## Key Capabilities

- **Live Telemetry & Sensor Streaming**: Real-time ingestion from MQTT topics (`makumbura/*`, `trainflow/*`, `sensorlab/*`) streamed to the browser via Server-Sent Events (SSE), alongside a built-in local sensor simulator when hardware is offline.
- **Train Direction & Event Analysis**: Dual-rail (left/right sensor) vibration analysis using combined Y+Z RMS onset, rolling RMS, and energy scoring (`server/services/directionDetector.js`) to classify train events (`approaching` / `stopped`), estimate direction (`left_to_right` / `right_to_left`), and inspect zoom-scoped waveform peaks and timestamps.
- **Noise Calibration & DSP Filtering**: Baseline steady-state noise profiling (`NoiseProfile`) and interactive signal filtering (`Mean Subtraction`, `Threshold Gate`, `Moving Average`, `Spectral Subtraction`, and `Bandpass` FFT filtering) with AC-coupled SNR and energy-reduction metrics.
- **AI / ML Detection Workflow**: Automated dataset generation from spectral bandpass energy envelopes (1.8–3.5 Hz), logistic model training, live inference simulation, and interactive research pipeline visualizations.
- **Database Explorer & External Alerts API**: Inspect and export MongoDB collections (`trainevents`, `mqttrecords`, `noiseprofiles`, `mldatasets`, `filteredrecords`, `users`) and expose public `/api/v1/alerts` endpoints with SSE streaming.
- **Embedded Firmware (`esp32/` & `dspic33/`)**:
  - **ESP32 sketches** (`MakumburaStation`, `MakumburaStation_4G`, `SingleSensorNoSD`, `A7670C_EC2_MQTT`, `TrainFlowSensorSimulator`) for dual/single ADXL335 + ADS1115 sampling, SD card logging, and MQTT publishing via Wi-Fi TLS or 4G LTE.
  - **dsPIC33CK256MP502 firmware** (`dspic33/TrainFlow_FFT_DSP.X`) performing 500 Hz ADC sampling, 256-point Radix-2 FFT, and hardware direction detection streamed over UART JSON to ESP32.

---

## Architecture

```
ADXL335 Accelerometers (Left & Right Rails)
   ├──► ADS1115 16-bit ADC ──► ESP32 (Wi-Fi / SIM7670C 4G + SD Logger)
   └──► dsPIC33CK256MP502 (500 Hz ADC + 256-pt FFT + Direction DSP) ──UART──► ESP32
                                                                               │
                                                                          MQTT Broker
                                                                               │
                                                                               ▼
React + Vite Frontend (Port 3000) ◄── REST + SSE ── Express.js Backend (Port 5000) ◄──► MongoDB
```

---

## Tech Stack

- **Frontend**: React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, Recharts, TanStack React Query, React Router v6
- **Backend**: Node.js, Express.js, Mongoose (MongoDB), MQTT.js, JWT (`bcryptjs` + `jsonwebtoken`), Server-Sent Events (SSE)
- **Embedded / Hardware**: ESP32 (Arduino C++), dsPIC33CK256MP502 (MPLAB X / XC16 C), ADXL335 accelerometers, ADS1115 ADC, SIM7670C / A7670C 4G LTE modules

---

## Project Structure

```
trainflow-dashboard/
├── src/                        # React + TypeScript frontend
│   ├── pages/                  # Dashboard, Live Sensors, Makumbura Raw, Data Analysis,
│   │                           # Noise Calibration, Noise Filter, AI Activities/Workflow,
│   │                           # Research Methodology, Database Explorer, API Endpoints
│   ├── components/             # UI components (shadcn/ui + dashboard widgets)
│   ├── context/                # AuthContext
│   └── types/                  # TypeScript definitions
├── server/                     # Express.js backend
│   ├── config/db.js            # MongoDB connection with auto-reconnect
│   ├── controllers/            # Auth controller
│   ├── middleware/             # JWT auth middleware
│   ├── models/                 # Mongoose schemas (TrainEvent, MqttRecord, NoiseProfile,
│   │                           # FilteredRecord, MLDataset, Station, TrainApproach, Log, User)
│   ├── routes/                 # REST & SSE API routes
│   ├── services/               # mqttService, directionDetector, sensorSimulator
│   ├── seeds/                  # Admin & sample dataset seeding scripts
│   ├── db_dump/                # BSON/JSON collection dumps for local restoration
│   └── server.js               # Express entry point
├── esp32/                      # ESP32 Arduino sketches & setup guide
├── dspic33/                    # dsPIC33CK256MP502 MPLAB X FFT/DSP project
├── docs/                       # Hosting guides, dataset notes, and sample vibration CSVs
├── start.bat                   # Windows helper to check MongoDB & launch backend + frontend
├── vite.config.ts              # Vite configuration (port 3000 + /api proxy to port 5000)
└── render.yaml                 # Render static site deployment blueprint
```

---

## Dashboard Pages

| Route | Page | Purpose |
|---|---|---|
| `/` | Dashboard | Railway network overview, station status, and active train approaches |
| `/sensors` | Live Sensors | Real-time sensor stream (ESP32 MQTT or local simulator) & live FFT |
| `/makumbura` | Makumbura Raw | Raw telemetry stream and status monitoring for Makumbura Station (`MKB01`) |
| `/analysis` | Data Analysis | Event waveform inspection, zoom-scoped statistics, peak timestamps, and direction detection |
| `/noise` | Noise Calibration | Baseline noise profiling, steady-state RMS/voltage stats, and FFT noise profiles |
| `/filter` | Noise Filter | Compare DSP filters (Mean Subtraction, Threshold Gate, Moving Average, Spectral Subtraction, Bandpass) with SNR metrics |
| `/ai-activities` | AI Activities | AI model inference simulation, activity logs, and evaluation |
| `/ai-workflow` | AI Workflow | Interactive step-by-step ML training pipeline and dataset generation |
| `/research-flow` | Research Pipeline | End-to-end hardware-to-cloud research methodology simulation |
| `/database` | Database Explorer | Browse and export MongoDB collections |
| `/api-endpoints` | API Endpoints | Interactive reference for backend & external alert endpoints |

---

## Backend API Overview

Base URL (local): `http://localhost:5000/api`

- **Health**: `GET /api/health`
- **Auth**: `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me`
- **MQTT & Telemetry**: `GET /api/mqtt/status`, `GET /api/mqtt/stream` (SSE), `GET /api/mqtt/records`, `GET /api/mqtt/train-events`, `POST /api/mqtt/direction/analyze/:eventId`
- **Simulation**: `GET /api/simulation/status`, `POST /api/simulation/start`, `POST /api/simulation/stop`, `POST /api/simulation/trigger-train`, `GET /api/simulation/stream` (SSE)
- **Analysis**: `GET /api/analysis/events`, `GET /api/analysis/event-data/:eventId`, `GET /api/analysis/summary`
- **Noise & Filtering**: `POST /api/noise/calibrate`, `GET /api/noise/profiles`, `POST /api/filter/apply`, `GET /api/filter/preview/:eventId`, `POST /api/filter/save`
- **ML Pipeline**: `POST /api/ml/generate`, `POST /api/ml/train`, `GET /api/ml/activities`, `POST /api/ml/simulate-inference`
- **Database Explorer**: `GET /api/database/collections`, `GET /api/database/data`, `GET /api/database/export`
- **External Public Alerts (`/api/v1/alerts`)**: `GET /health`, `GET /latest`, `GET /active-trains`, `GET /speed-violations`, `GET /stream` (SSE)

---

## Getting Started (Local Development)

### Prerequisites

- **Node.js** v18+ (tested on v22) & **npm**
- **MongoDB** running locally on `mongodb://localhost:27017` (or a MongoDB Atlas URI)

### 1. Clone & Install Dependencies

```bash
git clone https://github.com/thusaraka1/trainflow-dashboard.git
cd trainflow-dashboard

# Install frontend dependencies
npm install

# Install backend dependencies
cd server
npm install
cd ..
```

### 2. Configure Environment Variables

Copy `server/.env.example` to `server/.env` and fill in your local values:

```bash
cp server/.env.example server/.env
```

Example `server/.env`:

```env
MONGODB_URI=mongodb://localhost:27017/trainflow
JWT_SECRET=your_jwt_secret
PORT=5000
MQTT_HOST=your_mqtt_broker_host
MQTT_PORT=1883
MQTT_USERNAME=your_mqtt_username
MQTT_PASSWORD=your_mqtt_password
```

*(Optional)* Seed the default admin user or import the bundled sample dataset:

```bash
cd server
node seeds/seedAdmin.js
# Optional: import bundled MongoDB dump
node import_db.cjs
```

### 3. Run Backend & Frontend

Start the backend server (port `5000`):

```bash
cd server
npm run dev
```

In a second terminal, start the frontend dev server (port `3000`):

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser. Vite automatically proxies `/api/*` requests to `http://localhost:5000`.

> **Note (Windows):** You can also inspect `start.bat`, which checks the local MongoDB service and starts both servers in separate command windows.

---

## Hardware & Firmware Documentation

- ESP32 sensor nodes & simulator setup: [esp32/README.md](esp32/README.md)
- dsPIC33 real-time FFT & direction detection firmware: [dspic33/TrainFlow_FFT_DSP.X/README.md](dspic33/TrainFlow_FFT_DSP.X/README.md)
- Hosting & database notes: [docs/hosting_requirements.md](docs/hosting_requirements.md), [docs/free_hosting_guide.md](docs/free_hosting_guide.md)
