# Summit Intelligence

A multi-stack outdoor adventure intelligence platform built three ways — in Python, TypeScript, and Go — to explore how different languages, frameworks, and architectures solve the same problems differently.

## Why Three Stacks?

This project implements the same application across 3 tech stacks. The goal isn't just to build a weather app — it's to deeply understand the tradeoffs between languages, frameworks, databases, and messaging systems by building the same thing three different ways and comparing the results.

Each stack uses different tools intentionally: different ORMs on the same database, different messaging paradigms, different frontend philosophies, different deployment targets. The comparisons — documented in detail — are as much a deliverable as the code itself.

## What the App Does

An outdoor adventure intelligence platform that aggregates weather, avalanche, trail conditions, and other data from multiple sources to help hikers and outdoor enthusiasts find safe weather windows, compare conditions across locations, and get smart recommendations on where and when to go.

- **Multi-location weather comparison** — see conditions across multiple peaks/trailheads side by side
- **Multi-source data aggregation** — NWS, CAIC, SNOTEL, and more, unified into a single view
- **Time-window optimization** — find the best weather window this week, not just current conditions
- **Risk-aware recommendations** — "go here, not there" or "go Tuesday, not Wednesday" with reasoning
- **Social features** — peak logging, trip reports, photos, community conditions reports
- **Multi-channel access** — web app, mobile, SMS/conversational AI

Starting Colorado-focused (13ers, 14ers, alpine hiking), architected for extensibility to other regions, activities (climbing, skiing, water sports), and data sources.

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
├── docs/
│   ├── ARCHITECTURE.md           # Technical plan and stack details
│   ├── DECISIONS.md              # Quick-reference decision log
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

- [NWS API](https://www.weather.gov/documentation/services-web-api) — point forecasts, hourly weather, thunderstorm probability
- [CAIC](https://avalanche.state.co.us/) — Colorado avalanche forecasts by zone
- [SNOTEL](https://www.nrcs.usda.gov/wps/portal/wcc/home/snowClimateMonitoring/snowpack/) — snowpack, temperature, precipitation at mountain stations
- Additional sources TBD (trail conditions, GPS/GPX data, peak databases)

## Getting Started

Each stack has its own README with setup instructions. Start with Stack 1 (Python) — it's the flagship implementation.

- [Stack 1: Python/FastAPI/React](stack-python/README.md)
- [Stack 2: TypeScript/Next.js](stack-typescript/README.md)
- [Stack 3: Go/HTMX](stack-go/README.md)

## Documentation

- [Architecture & Technical Plan](docs/ARCHITECTURE.md)
- [Decision Log](docs/DECISIONS.md)
- [Architecture Decision Records](docs/adr/)
- [Development Log](docs/devlog/)
- [Stack Comparisons](docs/comparisons/)

## Status

🚧 **Early development** — project structure and planning phase.
