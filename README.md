# SepsisShield AI — Frontend

React 18 + Vite web application for the **SepsisShield AI** clinical sepsis surveillance and early warning platform. Provides role-based ICU dashboards, vital-sign and lab visualization, sepsis risk trend tracking, and real-time alert workflows powered by the [SepsisShield AI Backend](https://github.com/Ravindra4158/sepsis-backend).

- **Live Deployment:** [https://sepsis-forentend.vercel.app](https://sepsis-forentend.vercel.app)
- **Backend Repository:** [Ravindra4158/sepsis-backend](https://github.com/Ravindra4158/sepsis-backend)

---

## Features

- **Role-Based Dashboards & RBAC (`src/utils/rbac.js`, `src/routes/ProtectedRoute.jsx`)**
  - **Doctor (`/dashboard/doctor`):** Command view, patient registry & admission (`/patients/add`), clinical risk scores, prediction history, and alert acknowledgment/resolution.
  - **Nurse (`/dashboard/nurse`):** Shift view, bedside vital-sign entry (`/vitals/add/:patientId`), patient monitoring, and alert management.
  - **Admin (`/admin`):** Operations console, user management (`/users`, `/users/add`), audit log (`/admin/audit-log`), system settings (`/settings`), and service health monitoring.
- **Patient & Vitals Monitoring (`src/pages/patients/PatientDetails.jsx`, `src/hooks/useVitals.js`)**
  - Tracks heart rate, systolic/diastolic blood pressure, temperature, respiratory rate, SpO₂, and lab markers (WBC, lactate, creatinine).
  - Polls latest vitals every 5 seconds when active on patient details (`vitalsPollingInterval: 5000`).
- **Interactive Clinical Charts (`src/components/charts/`)**
  - Recharts-powered visualizations for `HeartRateChart`, `BloodPressureChart`, `TemperatureChart`, `RespirationChart`, and `SepsisRiskChart`.
  - Risk categorization across `CRITICAL` (≥ 65), `HIGH` (≥ 40), `MODERATE` (≥ 20), and `LOW`.
- **Alert Stream & Notifications (`src/context/AlertContext.jsx`, `src/pages/alerts/Alerts.jsx`)**
  - WebSocket listener (`${VITE_WS_URL}/alerts?token=...`) for `new_alert`, `alert_updated`, and `patient_updated` events, paired with toast notifications via `react-hot-toast`.
  - Supports acknowledging, resolving (with clinical notes), and escalating alerts.

---

## Tech Stack

- **UI & Build:** React 18 (`^18.3.1`), Vite (`^5.3.0`), `@vitejs/plugin-react`
- **Routing:** `react-router-dom` (`^6.23.0`) with lazy-loaded protected routes and `vercel.json` SPA rewrites
- **Data Fetching & Auth:** `axios` (`^1.7.2`) with JWT Bearer token interceptor and `401` session reset
- **Charts & Formatting:** `recharts` (`^2.12.7`), `date-fns` (`^3.6.0`), `react-hot-toast` (`^2.4.1`)
- **Styling:** Custom CSS design tokens and global stylesheets (`src/assets/styles/`)

---

## Role-Based Access Control

| Capability | Doctor | Nurse | Admin |
| :--- | :---: | :---: | :---: |
| View patients (`view_patients`) | ✅ | ✅ | ✅ |
| View risk score & vitals (`view_risk_score`, `view_vitals`) | ✅ | ✅ | ❌ |
| View & acknowledge alerts (`view_alerts`, `acknowledge_alert`) | ✅ | ✅ | ❌ |
| Add / update patient (`add_patient`, `update_patient`) | ✅ | ❌ | ❌ |
| Update vitals (`update_vitals`) | ❌ | ✅ | ❌ |
| Delete patient (`delete_patient`) | ❌ | ❌ | ✅ |
| Manage users & configure system (`manage_users`, `configure_system`) | ❌ | ❌ | ✅ |
| View analytics & export data (`view_analytics`, `export_data`) | ✅ | ❌ | ✅ |

---

## Project Structure

```text
├── index.html
├── package.json
├── vercel.json                 # SPA fallback routing for Vercel
├── vite.config.js              # Dev server (port 3000), '@' alias, '/api' proxy
└── src/
    ├── App.jsx
    ├── main.jsx
    ├── assets/styles/          # CSS variables and global styles
    ├── components/
    │   ├── alerts/             # AlertCard, AlertList, AlertNotification
    │   ├── charts/             # BloodPressure, HeartRate, Respiration, SepsisRisk, Temperature
    │   ├── common/             # Button, Loader, Modal, NotificationToast, StatusBadge
    │   ├── dashboard/          # ICUStatus, PatientStats, RecentAlerts, RiskSummaryCards
    │   ├── forms/              # AddVitalsForm, LoginForm, UserForm
    │   ├── layout/             # Footer, Navbar, PageContainer, Sidebar
    │   └── patient/            # AddPatientForm, PatientCard, PatientSearch, PatientTable, PatientVitals
    ├── config/config.js        # Env-backed API/WS URLs, polling interval, thresholds, SLA
    ├── context/                # AuthContext, AlertContext, PatientContext
    ├── hooks/                  # useAlerts, useAuth, usePatients, usePermission, useVitals
    ├── pages/
    │   ├── Unauthorized.jsx
    │   ├── admin/              # AuditLog
    │   ├── alerts/             # Alerts
    │   ├── auth/               # Login, ForgotPassword
    │   ├── dashboard/          # DoctorDashboard, NurseDashboard, AdminPanel
    │   ├── patients/           # Patients, AddPatient, PatientDetails
    │   ├── settings/           # Settings
    │   ├── users/              # Users, AddUser
    │   └── vitals/             # AddVitals
    ├── routes/                 # AppRoutes, ProtectedRoute
    ├── services/               # api, adminService, alertService, authService, labService, patientService, socketService, userService, vitalsService
    ├── store/store.jsx         # Global UI state (sidebar toggle)
    └── utils/                  # constants, formatDate, rbac, riskColor, validators
```

---

## Getting Started

### Prerequisites

- Node.js (18+ recommended) and npm
- A running instance of [`sepsis-backend`](https://github.com/Ravindra4158/sepsis-backend) (or the hosted backend configured via environment variables)

### Installation & Local Development

```bash
git clone https://github.com/Ravindra4158/sepsis-forentend.git
cd sepsis-forentend
npm install
npm run dev
```

Vite starts the development server on `http://localhost:3000` (`vite.config.js` also proxies `/api` requests to `http://localhost:8000`).

### Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start Vite development server on port `3000` |
| `npm run build` | Build production bundle into `dist/` |
| `npm run preview` | Locally preview the production build |

---

## Environment Variables

Create a `.env` file in the project root to override the defaults defined in `src/config/config.js`:

| Variable | Description | Default Fallback |
| :--- | :--- | :--- |
| `VITE_API_URL` | Base REST API URL (v1) | `https://sepsis-backend.vercel.app/api/v1` |
| `VITE_WS_URL` | Base WebSocket URL for live alert stream | `wss://sepsis-backend.vercel.app/ws` |
| `VITE_APP_NAME` | Application display title | `SepsisShield AI` |
| `VITE_ENV` | Environment identifier | `development` |

Example `.env` for local backend development:

```env
VITE_API_URL=http://localhost:8000/api/v1
VITE_WS_URL=ws://localhost:8000/ws
VITE_APP_NAME=SepsisShield AI
VITE_ENV=development
```

---

## Backend API Integration

The frontend communicates with the FastAPI backend via `src/services/`:

- **Auth (`/auth/*`):** `login`, `register`, `logout`, `me`, `refresh`, `forgot-password`, `reset-password`
- **Patients & Predictions (`/patients/*`):** CRUD, search (`/patients/search`), dashboard stats (`/patients/stats/dashboard`), risk prediction & history (`/patients/:id/predictions/`)
- **Vitals & Labs:** `/patients/:id/vitals/latest`, `/patients/:id/vitals/history`, `/patients/:id/vitals/`, and `/patients/:id/labs/`
- **Alerts (`/alerts/*`):** list/filter, patient alerts, `acknowledge`, `resolve`, `escalate`, and stats
- **Users & Admin (`/users/*`, `/admin/*`):** user management, profile/password updates, system stats, audit log, settings, and health checks
- **WebSockets:** `AlertContext` connects to `${VITE_WS_URL}/alerts?token=<jwt>`

---

## Notes & Limitations

- **Clinical Disclaimer:** Intended for clinical decision support demonstration only; treatment decisions must be confirmed at bedside.
- **Demo Accounts:** `src/pages/auth/Login.jsx` includes preset demo login buttons (`doctor@sepsis.ai`, `nurse@sepsis.ai`, `admin@sepsis.ai`) for testing against a seeded backend.
- **WebSocket Reconnection:** `AlertContext` opens a WebSocket connection on sign-in without automatic backoff/reconnect; environments without persistent WebSocket support rely on REST polling (`useVitals`) and manual refresh.
- **Automated Tests:** No unit or E2E test suite is currently configured in `package.json`.
