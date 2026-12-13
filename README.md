<div align="center">

# DRISHTI (दृष्टि)

### AI-Powered Infrastructure Intelligence

**Smart India Hackathon · Problem SIH26103 · MoSPI PAIMANA · Team KAALNETRA**

[**Live demo**](https://drishti-nu-one.vercel.app) · [**Demo video**](./drishti_final_demo.mp4) · [**Data quality report**](./paimana_data_quality_report.md)

<img src="docs/screenshots/01-hero.jpg" alt="DRISHTI title screen" width="900">

</div>

---

DRISHTI turns the Ministry of Statistics & Programme Implementation's monthly **Flash Reports**, covering central-sector infrastructure projects of ₹150 crore and above, into one place where an official can see **what's delayed, what's at risk, and where to look first**.

It brings together an executive dashboard, a 3D globe of every geocoded construction site, an AI assistant that answers questions grounded in the data, and forecasts of where each project is heading.

## At a glance

| | |
|---|---|
| **Projects monitored** | 2,100 central-sector projects |
| **Monthly snapshots** | 11,011, from 9 Flash Reports (July 2025 – March 2026) |
| **Sectors** | Roads & highways, railways, oil & gas, power, urban transport and more |
| **AI** | FastAPI + Google Gemini, with a rule-based fallback when no key is set |

## Screenshots

### Executive overview
Portfolio health in one screen: delayed and high-risk projects, cost drawdown, capital by sector, and the projects needing immediate attention, ranked by schedule overrun.

<img src="docs/screenshots/02-executive-overview.jpg" alt="Executive overview dashboard" width="900">

### God's Eye 3D globe
Every geocoded construction site as a marker on a 3D globe, coloured by risk. Click one to open its details, progress history and forecast.

<img src="docs/screenshots/03-gods-eye-globe.jpg" alt="3D globe of project sites" width="900">

### Project dossier
Sanctioned vs revised cost, timelines, cost overrun and the month-by-month reporting history for any project.

<img src="docs/screenshots/04-project-dossier.jpg" alt="Project dossier" width="900">

### AI assistant
Ask about any project in plain language. Answers are grounded in the PAIMANA data and the backend's risk and forecast models.

<img src="docs/screenshots/05-ai-assistant.jpg" alt="AI assistant" width="900">

### Predictive analytics
Progress-trajectory forecasts with prediction intervals, plus a composite schedule-delay risk score.

<img src="docs/screenshots/06-predictive-analytics.jpg" alt="Predictive analytics" width="900">

### Executive project brief
A one-page brief per project: overall health, key findings, cost and schedule variance, ready to print or export.

<img src="docs/screenshots/07-executive-brief.jpg" alt="Executive project brief" width="900">

## How it works

```
MoSPI Flash Report PDFs ──► extraction + reconciliation ──► paimana_projects.csv / paimana_history.csv
                                                                   │
                                   ┌───────────────────────────────┴───────────────────────┐
                                   ▼                                                       ▼
                     React + Vite frontend                                  FastAPI backend (AI-Backend/)
            dashboard · 3D globe · dossiers · briefs              analytics · delay risk · forecasts · Gemini assistant
```

## Tech stack

| Area | Tools |
|---|---|
| Frontend | React, TypeScript, Vite, Tailwind CSS, Framer Motion, three.js |
| 3D / geospatial | CesiumJS |
| AI backend | Python, FastAPI, Pydantic, pandas, Google Gemini (`google-genai`) |
| Testing | pytest (backend), end-to-end checks in `tests/` |
| Hosting | Vercel (static site + Python serverless function) |

## Repository structure

| Path | What's inside |
|---|---|
| `src/` | React frontend |
| `AI-Backend/` | FastAPI + Gemini backend, datasets and tests ([backend README](./AI-Backend/README.md)) |
| `api/` | Vercel serverless entry point for the backend |
| `data/paimana_reports/` | The 9 source Flash Report PDFs |
| `public/` | Static assets and the data the frontend loads |
| `docs/screenshots/` | Images used in this README |

## Run locally

```bash
npm install
npm run dev          # website on http://localhost:5173
```

For the AI backend, see [AI-Backend/README.md](./AI-Backend/README.md). Copy `.env.example` to `.env` and add your own keys; deployment is covered in [DEPLOYMENT.md](./DEPLOYMENT.md).
