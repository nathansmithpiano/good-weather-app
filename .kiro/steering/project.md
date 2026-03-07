# Project

An outdoor adventure intelligence platform built three ways — in Python, TypeScript, and Go — for learning, comparison, and career growth.

## Background

The creator is a software engineer with deep Java/Spring Boot and AWS experience, and a former music teacher of 14 years. This project serves two purposes: building a genuinely useful app for Colorado hikers, and growing from "strong backend Java engineer" to "polyglot full-stack engineer who can operate across the stack and articulate tradeoffs."

The multi-stack approach is intentional — like playing the same piece in three keys. The notes change, the fingering changes, but the musical structure stays the same. That's how you internalize the structure rather than memorize the notes.

## Learning Philosophy

This is a learning-first project. Every technical choice is an opportunity to explore, compare, and understand tradeoffs — not just ship features.

- **Depth over completion.** Deeply understanding one stack is more valuable than superficially finishing all three.
- **Design before building.** Study APIs, discuss approaches, compare to Java mental models before writing code.
- **Embrace productive struggle.** When something is hard, that's where the growth happens. Don't rush past it.
- **Teach to learn.** Periodically explain concepts back to Kiro. If you can teach it, you own it.
- **Document decisions and reasoning.** When we pick a technology or pattern, note why — and what alternatives we considered.
- **Question defaults.** Each stack has conventions. Understand the convention, then decide if it's right for this problem.
- **Compare constantly.** Every feature built in one stack is an opportunity to understand how the others would handle it differently, and why.

## What the App Does

Aggregates weather, avalanche, trail conditions, and other data from multiple sources (Open-Meteo, NWS, CAIC, SNOTEL, and 9 others — see `docs/research/`) to help hikers find safe weather windows, compare conditions across locations, and get smart recommendations. Includes social features, personal peak tracking, and a conversational AI interface. Colorado-focused initially (861 peaks in `data/colorado-peaks.json`), architected for extensibility.

## The Three Stacks

### Stack 1: Python + FastAPI + React → GCP (Flagship, Priority 1)
- Database: PostgreSQL + pgvector + SQLAlchemy
- Messaging: Redis Streams
- Auth: Auth0 / Supabase (OAuth 2.0 / OIDC)
- IaC: Terraform

### Stack 2: TypeScript + Next.js → AWS (Priority 3)
- Database: PostgreSQL + Prisma
- Messaging: AWS SQS / SNS
- Auth: Hand-rolled JWT
- IaC: Terraform

### Stack 3: Go + HTMX + gRPC → Local K8s (Priority 2)
- Database: PostgreSQL + database/sql
- Messaging: Kafka
- Auth: TBD
- Deploy: Docker + minikube/kind + Helm

## Technical Direction — Confidence Levels

**Committed (high confidence):**
- 3 parallel full-stack implementations for learning/comparison
- PostgreSQL across all stacks (different ORMs for comparison)
- Python stack as flagship with most polish
- React frontend in Stack 1 as a co-equal deliverable
- TDD from day one, BDD with shared Gherkin specs
- OpenTelemetry across all stacks
- Docker Compose for local dev

**Current plan (moderate confidence, open to alternatives):**
- Redis Streams / SQS-SNS / Kafka as the messaging spread
- GCP for Stack 1, AWS for Stack 2, local K8s for Stack 3
- Shared Python-based AI/RAG service called by all stacks
- Ollama for local LLM, Vertex AI/Gemini for deployed
- GitHub Actions for CI/CD

**Exploratory (researched but not yet validated):**
- Custom MCP server for live weather queries from AI assistants
- RAG over project documentation (devlog, ADRs, comparisons)
- SMS/conversational AI via Twilio
- Specific BDD tools per stack (behave, godog, cucumber.js)
- Property-based, contract, and mutation testing

## External Dependencies

This app relies on external APIs (Open-Meteo, NWS, CAIC, SNOTEL/AWDB, Synoptic Data, COtrip, AirNow, NCEI, meteoblue) that may change without notice. Design for flexibility — don't hardcode assumptions about response formats, rate limits, or availability. See `docs/research/` for per-source documentation.

## Continuous Improvement

- Flag gaps, stale info, or contradictions in steering files and docs
- When a decision changes, write a new ADR rather than silently updating old docs
- Periodically restate goals and check alignment in long sessions

## Career Target

Optimizing for: **Senior/Staff IC who can also lead.**

- Primary: deep technical work, system design, documented tradeoffs (IC portfolio)
- Secondary: teaching/communication artifacts demonstrate leadership potential
- Google as aspirational target — fundamentals and system thinking matter more than specific frameworks
- Platform Engineer deprioritized — Stack 3's deployment layer is nice-to-have
- IC vs. people leader decision deferred — tracks converge through Senior/L5
