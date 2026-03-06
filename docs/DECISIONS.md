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
