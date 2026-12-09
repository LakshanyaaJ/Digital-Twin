# ⚡ Digital Twin Substation

An AI/ML-driven Digital Twin platform for Extra High Voltage (EHV) electrical substations. The platform combines real-time SCADA/telemetry monitoring, interactive 3D visualization, intelligent fault detection, predictive maintenance, and physics-informed simulations to support smarter and more reliable power grid operations.

---

## 🌟 Key Features

### 1. Interactive 3D Substation Visualization
- WebGL and Three.js-powered rendering of substation layouts and electrical assets.
- Interactive visualization of transformers, circuit breakers, isolators, busbars, and bay lines.
- Component-level exploration and monitoring.

### 2. Real-Time Telemetry & Monitoring
- Live sensor parameter streaming through Firebase Realtime Database.
- Monitoring of temperature, voltage, current, pressure, vibration, and load factor.
- Real-time dashboards with interactive charts and trend analysis.

### 3. AI/ML Fault Detection & Predictive Maintenance
- Multi-component anomaly detection and fault diagnosis.
- ML models including Isolation Forest, XGBoost, and LSTM.
- Equipment health-index scoring.
- Remaining Useful Life (RUL) estimation.
- Anomaly classification across transformers, busbars, circuit breakers, and isolators.

### 4. Physics-Based Scenario Simulation
- What-if scenario testing under extreme load and varying ambient conditions.
- Phase-fault and overload scenario analysis.
- Thermal runaway and overload consequence forecasting.

### 5. GIS Substation Mapping
- Interactive geospatial visualization using React Leaflet.
- Substation location mapping and topology overviews.

### 6. Alerting & Notification Engine
- Automated email notifications for critical threshold violations.
- Alerts for detected anomalies and predicted equipment failures.
- SMTP-based notification integration.

---

## 🏗️ System Architecture

The platform follows a decoupled, microservices-oriented architecture, separating frontend visualization, backend business logic, data management, and machine learning inference.

```text
                   ┌──────────────────────────────────┐
                   │          Next.js Frontend        │
                   │                                  │
                   │  Three.js | Leaflet | Recharts   │
                   └─────────────────┬────────────────┘
                                     │
                                REST / SSE
                                     │
                   ┌─────────────────▼────────────────┐
                   │       Node.js / Express API      │
                   │                                  │
                   │ Asset Management | Auth | Alerts │
                   │       Firebase Synchronization   │
                   └──────────┬──────────────┬────────┘
                              │              │
                         MongoDB            REST
                              │              │
                 ┌────────────▼───┐  ┌───────▼──────────┐
                 │    MongoDB     │  │  FastAPI ML      │
                 │    Database    │  │     Engine       │
                 │                │  │                  │
                 │ Assets & Logs  │  │ XGBoost | LSTM   │
                 └────────────────┘  │ Anomaly Detection│
                                     └──────────────────┘

                       Firebase Realtime Database
                         (Live Telemetry Sync)
```

---

## 🛠️ Technology Stack

| Component | Technologies | Responsibilities |
|---|---|---|
| Frontend | Next.js, React, Three.js, Tailwind CSS, Recharts, Lucide Icons | 3D visualization, dashboards, GIS maps, and simulation interfaces |
| Backend | Node.js, Express.js, TypeScript, Mongoose, Firebase Admin, Nodemailer | REST APIs, asset management, authentication, database operations, and alerts |
| ML Engine | Python, FastAPI, Scikit-learn, XGBoost, PyTorch, Pandas | Anomaly detection, fault diagnosis, predictive analytics, and simulations |
| Database | MongoDB, Firebase Realtime Database | Persistent asset data, logs, and real-time telemetry synchronization |
| Visualization | WebGL, Three.js, React Leaflet, Recharts | Interactive 3D models, geospatial mapping, and parameter visualization |
| Deployment | Docker, Docker Compose | Containerization and multi-service orchestration |

---

## 📂 Project Structure

```text
Digital-Twin-Substation/
│
├── backend/
│   ├── src/
│   │   ├── config/                # Environment and database configuration
│   │   ├── controllers/            # API request handlers
│   │   ├── middleware/             # Validation and error handling
│   │   ├── routes/                 # Express API routes
│   │   └── app.ts                  # Backend entry point
│   └── package.json
│
├── frontend/
│   ├── public/                     # 3D models, textures, and static assets
│   ├── src/
│   │   ├── app/                    # Next.js application routes
│   │   │   ├── asset-details/      # Equipment details
│   │   │   ├── create-substation/  # Substation registration
│   │   │   ├── diagnosis/          # Fault diagnosis interface
│   │   │   ├── live-trend/         # Real-time telemetry charts
│   │   │   ├── simulation/         # Scenario simulation
│   │   │   └── view-substations/   # 3D and GIS visualization
│   │   ├── components/             # Reusable UI components
│   │   └── lib/                    # API clients and utilities
│   └── package.json
│
├── ml/
│   ├── data/                       # Training and sample datasets
│   ├── model_files/                # Serialized ML models
│   ├── notebooks/                  # Training and EDA notebooks
│   ├── src/
│   │   ├── endpoints/              # FastAPI routers
│   │   ├── inference/              # Model inference pipelines
│   │   ├── preprocessing/          # Data preprocessing
│   │   └── main.py                 # ML service entry point
│   └── requirements.txt
│
├── docker-compose.yml              # Multi-container orchestration
├── .env.example                    # Environment variable template
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

Ensure the following tools are installed:

- [Node.js](https://nodejs.org/) (v18 or later)
- [Python](https://www.python.org/) (v3.10–3.12 recommended)
- [Docker](https://www.docker.com/) and Docker Compose (optional)
- MongoDB (local installation or MongoDB Atlas)

### Option 1: Run Using Docker Compose

If Docker Compose is configured for all services, start the application with:

```bash
docker compose up --build
```

The services are expected to be accessible at:

| Service | URL |
|---|---|
| Frontend | http://localhost:3000 |
| Backend API | http://localhost:5000 |
| ML Service | http://localhost:8000 |
| ML API Documentation | http://localhost:8000/docs |

### Option 2: Run Services Locally

#### 1. Start the ML Service

```bash
cd ml

python -m venv .venv
```

Activate the virtual environment:

**Windows**
```bash
.venv\Scripts\activate
```

**Linux/macOS**
```bash
source .venv/bin/activate
```

Install dependencies and start the service:

```bash
pip install -r requirements.txt
python src/main.py
```

ML service: `http://localhost:8000`

#### 2. Start the Backend

Open a new terminal:

```bash
cd backend
npm install
npm run dev
```

Backend API: `http://localhost:5000`

#### 3. Start the Frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Frontend: `http://localhost:3000`

---

## ⚙️ Environment Configuration

Configure the required environment variables before starting the application.

### Backend Environment

Create a `backend/.env` file:

```env
PORT=5000

MONGODB_URI=mongodb://127.0.0.1:27017/oceanberg-digital-twin

ML_SERVICE_URL=http://localhost:8000

ALLOWED_ORIGINS=*

# Firebase Configuration
FIREBASE_USER_EMAIL=admin@example.com
FIREBASE_USER_PASSWORD=your_password
FIREBASE_SERVICE_ACCOUNT_PATH=path/to/serviceAccountKey.json

# SMTP Configuration
SMTP_HOST=smtp.mailtrap.io
SMTP_PORT=2525
SMTP_USER=your_smtp_user
SMTP_PASS=your_smtp_password
```

### Frontend Environment

Create a `frontend/.env.local` file:

```env
NEXT_PUBLIC_BACKEND_URL=http://localhost:5000

NEXT_PUBLIC_FIREBASE_DATABASE_URL=https://<your-project>-default-rtdb.firebaseio.com
```

**Important:** Replace placeholder values with your actual credentials. Never commit real passwords, API keys, service-account files, or secrets to version control.

---

## 🧠 ML Inference & Equipment Monitoring

The ML engine supports equipment-specific analysis and monitoring.

| Equipment | Parameters & Failure Indicators |
|---|---|
| Power Transformer | Dissolved Gas Analysis (DGA), top-oil temperature, winding temperature, dielectric breakdown voltage, and vibration anomalies |
| Circuit Breaker | Contact wear, SF6 gas pressure, trip-coil current anomalies, and operating-time deviations |
| Disconnect Switch / Isolator | Contact misalignment, temperature differences, and mechanical binding |
| Busbar & Bay Lines | Overload current spikes, thermal imbalances, and phase-voltage asymmetry |

The ML service processes equipment parameters to support anomaly detection, fault analysis, and predictive maintenance workflows.

---

## 📚 Documentation

Additional technical documentation:

- [Parameter Visualization Improvements](https://github.com/ajaiselvaraj/DIGITAL_TWIN_SUBSTATION/blob/main/PARAMETER_VISUALIZATION_IMPROVEMENTS.md) – SCADA parameter mapping and dashboard charting enhancements.
- [Simulation Enhancements](https://github.com/ajaiselvaraj/DIGITAL_TWIN_SUBSTATION/blob/main/SIMULATION_ENHANCEMENTS.md) – Scenario simulation and load-flow model documentation.
- [Video Animation Fixes](https://github.com/ajaiselvaraj/DIGITAL_TWIN_SUBSTATION/blob/main/VIDEO_ANIMATION_FIXES.md) – 3D camera animations and video-stream integration notes.

---

## 📄 License

This project is proprietary and confidential. All rights reserved.

---

**Digital Twin Substation** – Bringing intelligent monitoring, predictive insights, and interactive visualization to electrical power infrastructure.
