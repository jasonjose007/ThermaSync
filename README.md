<div align="center">

# ThermaSync

### Your building is the battery.

**AI-powered Predictive Thermal Banking for Smart Buildings**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-thermasync.vercel.app-00d68f?style=for-the-badge&logo=vercel&logoColor=white)](https://thermasync.vercel.app)
[![Hackathon](https://img.shields.io/badge/Schneider%20Electric-Hackathon%202026-3dbd87?style=for-the-badge&logo=schneider-electric&logoColor=white)](https://thermasync.vercel.app)
[![Challenge](https://img.shields.io/badge/Challenge%2002-Smart%20Buildings-0a3d2a?style=for-the-badge)](https://thermasync.vercel.app)

<br/>

<img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" />
<img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white" />
<img src="https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chart.js&logoColor=white" />
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" />
<img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" />

---

</div>

## The Problem

Buildings consume **33% of India's total electricity**, yet the vast majority operate with **zero real-time visibility** into energy use, occupancy, or equipment health. HVAC systems are oversized, schedule-driven, and reactive — cooling empty rooms while failing to pre-condition spaces before occupants arrive.

## The Innovation: Predictive Thermal Banking

ThermaSync flips the script. Instead of reacting to discomfort *after* it happens, we use the building's own **structural thermal mass** (concrete walls, floors, ceilings) as a **free energy storage medium**.

```
 OFF-PEAK (cheap electricity)          PEAK (expensive electricity)
 ┌─────────────────────────┐          ┌─────────────────────────┐
 │                         │          │                         │
 │  HVAC pre-cools the     │    →     │  HVAC runs at minimum   │
 │  building aggressively  │          │  Thermal mass releases  │
 │                         │          │  stored coolness         │
 │  Thermal mass absorbs   │          │                         │
 │  and stores coolness    │          │  Comfort maintained     │
 │                         │          │  Energy bill slashed    │
 └─────────────────────────┘          └─────────────────────────┘
       ₹4/kWh                               ₹9/kWh
```

**One mechanism. Four outcomes.**

| Goal | How ThermaSync Delivers |
|------|------------------------|
| **Cut Energy Waste** | 25-35% reduction by eliminating reactive over-cooling |
| **Occupant Comfort** | Pre-conditioning means comfort is ready *before* people arrive |
| **Data-Driven Management** | Real-time dashboard with zone-level analytics & ECBC scoring |
| **Grid Integration** | Peak loads shifted off-peak — automatic DISCOM DR participation |

## Dashboard Features

| Page | Description |
|------|-------------|
| **Dashboard** | KPIs, energy consumption chart, occupancy donut, live zone status grid, real-time alerts |
| **Zone Map** | Per-zone detailed view — temperature, humidity, CO2, occupancy with live sensor updates |
| **Thermal Banking** | Pre-cool vs coast visualization, thermal mass charge level, daily strategy timeline |
| **Grid & DR** | DISCOM demand-response status, ToD tariff breakdown, DR event log, grid load profile |
| **ECBC Compliance** | Radar chart scoring, A+ rating breakdown, parameter-by-parameter compliance checklist |

## Architecture

```
┌──────────────────────────────────────────────────────────────┐
│  EDGE LAYER                                                  │
│  ESP32+BME680 Sensors → PIR/mmWave → Smart Meter → MQTT GW  │
└────────────────────────────┬─────────────────────────────────┘
                             │ MQTT / TLS
┌────────────────────────────▼─────────────────────────────────┐
│  CLOUD LAYER                                                 │
│  InfluxDB (Time-Series) → Kafka (Stream) → FastAPI → Weather │
└────────────────────────────┬─────────────────────────────────┘
                             │ Data Pipeline
┌────────────────────────────▼─────────────────────────────────┐
│  ML ENGINE                                                   │
│  Thermal Fingerprint (LSTM) → Occupancy Predictor →          │
│  Pre-Conditioning Scheduler → Anomaly Detection              │
└────────────────────────────┬─────────────────────────────────┘
                             │ Insights & Control
┌────────────────────────────▼─────────────────────────────────┐
│  APPLICATION                                                 │
│  Facility Dashboard → Occupant App → DISCOM DR API → BMS     │
└──────────────────────────────────────────────────────────────┘
```

## Impact

| Metric | Value |
|--------|-------|
| Energy reduction | **25-35%** building energy intensity (kWh/m²) |
| Cost savings | **₹3-7L/year** per 50,000 sq ft commercial building |
| Payback period | **< 18 months** |
| Peak demand cut | **30%** enabling DISCOM demand-response |
| Sensor cost | **₹400/node** (ESP32 + BME680) |

## Quick Start

```bash
# Clone the repo
git clone https://github.com/jasonjose007/ThermaSync.git

# Open in browser
open public/index.html

# Or serve locally
npx serve public -l 3000
```

## Tech Stack

- **Frontend** — HTML5, Tailwind CSS, Chart.js, Vanilla JS
- **Real-time Simulation** — Live updating sensor data with 3-second refresh
- **Deployment** — Vercel (static site)
- **Proposed Backend** — FastAPI, InfluxDB, Apache Kafka, MQTT
- **Proposed ML** — LSTM for thermal fingerprinting, Autoencoders for anomaly detection

## Team

| | Name | Role |
|---|------|------|
| **J** | Jason J | Full-Stack Developer & System Architect |
| **I** | Iniya S | ML Engineer & Data Analyst |

**St Joseph's College of Engineering** — B.E CSE, 2nd Year

---

<div align="center">

**Built for Schneider Electric Hackathon 2026 — Challenge 02: Smart Buildings**

*Making every square metre smarter, greener, and more comfortable.*

</div>
