# Summit Intelligence

A multi-stack outdoor adventure intelligence platform built three ways — in Python, TypeScript, and Go — to explore how different languages, frameworks, and architectures solve the same problems differently.

## Why Three Stacks?

This project implements the same application across 3 tech stacks. The goal isn't just to build a weather app — it's to deeply understand the tradeoffs between languages, frameworks, databases, and messaging systems by building the same thing three different ways and comparing the results.

Each stack uses different tools intentionally: different ORMs on the same database, different messaging paradigms, different frontend philosophies, different deployment targets. The comparisons — documented in detail — are as much a deliverable as the code itself.

## What the App Does

An outdoor adventure intelligence platform that aggregates weather, avalanche, trail conditions, and other data from multiple sources to help hikers and outdoor enthusiasts find safe weather windows, compare conditions across locations, and get smart recommendations on where and when to go.

- **Multi-location weather comparison** — see conditions across multiple peaks/trailheads side by side
- **Time-window optimization** — find the best weather window this week, not just current conditions
- **Risk-aware recommendations** — "go here, not there" or "go Tuesday, not Wednesday" with reasoning
- **Training-aware planning** — bridge weather data with training apps (Strava, Garmin) to optimize outdoor efforts around weather windows
- **Adaptive personalization** — adapts to each user's flexibility, lifestyle, and interaction style over time
- **AI-native interface** — conversational interaction, agentic workflows, MCP integration
- **Rich visualization** — interactive maps, 3D terrain, GPX route overlays, weather timelines
- **Social features** — peak logging, trip reports, photos, community conditions reports
- **Offline capability** — pre-trip briefings and cached data for areas without cell service

Starting Colorado-focused (13ers, 14ers, alpine hiking), architected for extensibility to other regions, activities (climbing, skiing, trail running), and data sources. See [Vision](docs/vision.md) for the full long-term picture.

## The Three Stacks

| | Stack 1 (Flagship) | Stack 2 | Stack 3 (Stretch) |
|---|---|---|---|
| **Language** | Python | TypeScript | Go |
| **Backend** | FastAPI | Next.js | Go stdlib + gRPC |
| **Frontend** | React | Next.js (server components) | HTMX |
| **Database** | PostgreSQL + pgvector | PostgreSQL + Prisma | PostgreSQL |
| **Messaging** | Redis Streams | AWS SQS/SNS | Kafka |
| **Auth** | Auth0 / Supabase (OAuth 2.0) | Hand-rolled JWT | TBD |
| **Deploy** | GCP (Cloud Run) | AWS (ECS/Lambda) | Local K8s |
| **IaC** | Terraform | Terraform | Helm |

## Project Structure

```
good-weather-app/
├── README.md
├── data/
│   └── colorado-peaks.json       # 861 peaks with coordinates, elevation, range
├── docs/
│   ├── ARCHITECTURE.md           # Technical plan and stack details
│   ├── DECISIONS.md              # Quick-reference decision log
│   ├── research/                 # Data source reference docs (13 files)
│   ├── adr/                      # Architecture Decision Records (detailed, teach-oriented)
│   ├── devlog/                   # Development narrative (written by Kiro)
│   └── comparisons/             # Deep-dive stack comparisons per feature
├── shared/
│   ├── api-contract/             # Shared OpenAPI specification
│   ├── data-model/               # Shared data model definitions
│   └── ai-service/               # Shared RAG/AI service (Python)
├── stack-python/                 # Stack 1: Python + FastAPI + React → GCP
├── stack-typescript/             # Stack 2: TypeScript + Next.js → AWS
└── stack-go/                     # Stack 3: Go + HTMX + Kafka + gRPC → Local K8s
```

## Data Sources

Extensively researched — 13 reference docs in `docs/research/` with live API test results. API keys in `.env` (gitignored).

**Weather & Forecasts:**
- [Open-Meteo](https://open-meteo.com/) — primary forecast source. HRRR 3km, elevation override, historical (ERA5 back to 1940), air quality, no auth
- [NWS API](https://api.weather.gov) — point forecasts, zone forecasts, alerts. No auth
- [meteoblue](https://www.meteoblue.com/) — commercial multi-model forecasts, 5,000 calls/year free tier

**Snowpack & Mountain Observations:**
- [SNOTEL/AWDB](https://wcc.sc.egov.usda.gov/awdbRestApi) — snowpack depth, SWE, temperature at mountain stations. No auth
- [Synoptic Data](https://synopticdata.com/) — 170K+ stations, aggregates SNOTEL + wind + other networks. Token required

**Avalanche:**
- [CAIC](https://avalanche.state.co.us/) — Colorado avalanche forecasts by zone. Undocumented API, no auth

**Road Conditions:**
- [COtrip/CDOT](https://www.cotrip.org/) — RWIS stations, road surface conditions, closures. API key required

**Air Quality:**
- [AirNow](https://docs.airnowapi.org/) — EPA ground monitor AQI, Action Day alerts. API key required

**Climate Normals:**
- [NCEI](https://www.ncei.noaa.gov/) — official 30-year normals (1991-2020). No auth

**Terrain:**
- [AWS Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) — DEM for slope/aspect analysis. No auth

**Peak Database:**
- `data/colorado-peaks.json` — 861 peaks (73 fourteeners, 788 thirteeners) from 14ers.com with coordinates, elevation, range

## Getting Started

Each stack has its own README with setup instructions. Start with Stack 1 (Python) — it's the flagship implementation.

- [Stack 1: Python/FastAPI/React](stack-python/README.md)
- [Stack 2: TypeScript/Next.js](stack-typescript/README.md)
- [Stack 3: Go/HTMX](stack-go/README.md)

## Documentation

- [Vision & Long-Term Direction](docs/vision.md)
- [Architecture & Technical Plan](docs/ARCHITECTURE.md)
- [Decision Log](docs/DECISIONS.md)
- [Architecture Decision Records](docs/adr/)
- [Development Log](docs/devlog/)
- [Stack Comparisons](docs/comparisons/)
- [Learning Goals](docs/learning-goals.md)
- [AI Experiments Backlog](docs/ai-experiments-backlog.md)

## Status

🚧 **Early development** — project structure and planning phase.
