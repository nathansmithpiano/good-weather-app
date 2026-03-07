# Decision Log

Tracking architectural and technology decisions with reasoning, for future reference and interview prep.

## 2026-03-05: Initial Stack Selection

**Decision:** 3 parallel stacks — Python/FastAPI/React, TypeScript/Next.js, Go/HTMX

**Context:** Learning project to grow from "strong backend Java engineer" to "polyglot full-stack engineer." Stacks chosen to maximize contrast, career leverage, and learning.

**Reasoning:**
- Python: #1 on TIOBE, required for AI/ML roles, FastAPI + React matches AI-native full-stack JDs
- TypeScript/Next.js: Biggest resume gap, broadest job market applicability
- Go: Stretch stack, aligns with Platform Engineer / SRE / Staff+ targets, less competition among candidates

**Alternatives considered:**
- Java/Spring Boot as a 4th "reference" stack — deferred, already strong here
- Rust — interesting but too niche for target roles right now

## 2026-03-05: Database Selection

**Decision:** PostgreSQL for all 3 stacks (with pgvector in Stack 1, Prisma ORM in Stack 2)

**Context:** Initially considered MongoDB for Stack 2.

**Reasoning:** MongoDB barely appears in target JDs. PostgreSQL dominates (Cloudflare, Articulate, Bestow, Zapier, MakeMusic). Learning the same DB through different ORMs (SQLAlchemy vs Prisma vs Go's database/sql) is more valuable than learning a DB that won't appear in interviews. Prisma's schema-first approach vs SQLAlchemy's flexibility provides the "different philosophy" contrast without wasting effort on an unmarketable technology.

## 2026-03-05: Messaging Systems

**Decision:** Redis Streams (Stack 1), AWS SQS/SNS (Stack 2), Kafka (Stack 3)

**Reasoning:** Each teaches a different messaging paradigm — simple in-memory streaming, managed serverless eventing, and distributed durable event log. Redis and Kafka appear frequently in target JDs. SQS/SNS leverages existing AWS depth and appears in nearly every target JD.

**Alternative considered:** RabbitMQ for Stack 2 — swapped for SQS/SNS because RabbitMQ is niche in target JDs and AWS messaging primitives are more marketable.

## 2026-03-05: Multi-Cloud Deployment

**Decision:** GCP (Stack 1), AWS (Stack 2), Local K8s (Stack 3)

**Reasoning:** Multi-cloud experience is a Staff+/Platform Engineer differentiator. GCP chosen for Stack 1 because Vertex AI/Gemini free tier supports AI experimentation at zero cost. AWS chosen for Stack 2 to leverage existing expertise. Local K8s for Stack 3 demonstrates infrastructure independence. Cloud deployment deferred until local dev is solid.

## 2026-03-05: Observability

**Decision:** OpenTelemetry → Grafana + Prometheus + Jaeger (not Datadog)

**Reasoning:** Datadog is expensive. The open-source stack is free, teaches the same concepts, and OpenTelemetry is vendor-neutral — the instrumentation code works with any backend. Nearly every target JD mentions observability.

## 2026-03-06: Keep 3 Stacks (Ruby/Rails Considered)

**Decision:** Keep the current 3-stack plan. Do not replace Stack 2 with Ruby/Rails.

**Context:** One target company uses Ruby/Rails. Considered swapping Stack 2 (TypeScript/Next.js) for Rails.

**Reasoning:** TypeScript covers a broader job market. Stack 2 is Priority 3, so it can be swapped later if the Rails opportunity becomes urgent. The current plan preserves optionality. Java retained as a conversational reference point for learning, not a built stack.

## 2026-03-06: Career Target

**Decision:** Optimize for Senior/Staff IC who can also lead. Google as aspirational target.

**Context:** Three candidate roles — Staff SWE, Platform Engineer, Engineering Manager. Platform Engineer deprioritized. IC vs. people leader tracks converge through Senior/L5, so no need to choose yet.

**Reasoning:** Primary lens is deep technical work with documented reasoning (IC portfolio). Teaching artifacts (devlog, ADRs, comparisons) naturally demonstrate leadership potential as a secondary benefit. Google cares about fundamentals and system thinking over specific frameworks.

## 2026-03-06: Hybrid Build Approach

**Decision:** Build first feature in Python, immediately port to Go, then assess before continuing.

**Context:** Discussed feature-level repetition (port each feature across stacks immediately) vs. stack-level depth (go deep in one stack first). Developer learns best through repetition with variation.

**Reasoning:** Hybrid approach — port the first feature to test the context-switching cost, then decide whether to continue feature-by-feature or go deeper in Python. TypeScript stays parked as Priority 3 regardless.

## 2026-03-06: NWS API as Sole Initial Data Source (SUPERSEDED)

**Decision:** ~~Start with NWS API only.~~ Superseded by data source research phase — see below.

**Reasoning:** NWS is free, public, well-documented, and directly serves the core use case. Building one clean pipeline well is more valuable than integrating three sources poorly. Architecture should accommodate additional sources later.

## 2026-03-06: Data Source Research Complete

**Decision:** 13 data sources researched with live API testing. No primary/fallback assignments yet — more hands-on testing before drawing conclusions.

**Sources documented in `docs/research/`:** Open-Meteo, NWS, meteoblue, SNOTEL/AWDB, Synoptic Data, CAIC, COtrip/CDOT, AirNow, NCEI, AWS Terrain Tiles, MADIS, plus practitioner perspectives and prior art analysis.

**Key finding:** Open-Meteo is the strongest single source (free, no auth, HRRR 3km, elevation override to summit level, historical back to 1940, air quality). But multi-source comparison is essential — sources disagree by 3-4°C at summit elevation.

**Peak database:** 861 Colorado peaks (73 fourteeners, 788 thirteeners) consolidated from 14ers.com into `data/colorado-peaks.json`.

## 2026-03-06: AI/RAG as Learning Module

**Decision:** AI/RAG is a first-class learning goal, explored through the weather app as a concrete sandbox.

**Reasoning:** The goal is to understand RAG, embeddings, agentic workflows, tool use, and MCP through hands-on experimentation. How tightly AI integrates with the core app is an open question — the architecture should support both standalone weather features and AI-powered features without forcing a decision now. pgvector in the database from the start so infrastructure is ready when curiosity strikes.
