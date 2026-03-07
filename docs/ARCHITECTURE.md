# Architecture & Technical Plan

## Overview

Summit Intelligence is built as 3 parallel full-stack implementations of the same application. Each stack uses different languages, frameworks, databases, messaging systems, and deployment targets — intentionally chosen to maximize learning, contrast, and career leverage.

A shared AI/RAG service and API contract ensure the stacks are comparable while each explores different technical approaches.

The primary goal is learning and growth. The app is the vehicle, the stacks are the curriculum, and the comparisons are the deliverable. Depth matters more than completion — deeply understanding one stack is more valuable than superficially finishing all three.

The app aggregates weather and conditions data to help Colorado hikers find safe weather windows, compare conditions across peaks, and get smart recommendations. The long-term vision extends to training-aware adventure planning, adaptive personalization, AI-native interfaces, rich visualization, and offline capability — see `docs/vision.md` for the full picture and foundation implications that inform early design decisions.

## Tech Stacks

### Stack 1: Python (Flagship — Priority 1) → GCP

| Layer | Technology |
|-------|-----------|
| Backend | Python + FastAPI |
| Frontend | React (co-equal deliverable, not an afterthought) |
| Database | PostgreSQL + pgvector + SQLAlchemy |
| Messaging | Redis Streams |
| Auth | Auth0 or Supabase Auth (managed OAuth 2.0 / OIDC) |
| Deployment | GCP Cloud Run + Cloud SQL + Vertex AI / Gemini |
| IaC | Terraform |

**Why this stack:** Python is the lingua franca for AI/ML. FastAPI is the modern Python API standard. React fills the biggest frontend gap and appears in nearly every target role. pgvector enables vector search for RAG natively in Postgres. GCP's Gemini free tier makes AI experimentation cost-effective.

**Done state:** Full feature set including RAG, end-to-end demo with polished React frontend, deployed to GCP.

### Stack 2: TypeScript (Priority 3) → AWS

| Layer | Technology |
|-------|-----------|
| Backend + Frontend | TypeScript + Next.js (server components) |
| Database | PostgreSQL + Prisma |
| Messaging | AWS SQS / SNS |
| Auth | Hand-rolled JWT flow |
| Deployment | AWS (ECS or Lambda) |
| IaC | Terraform |

**Why this stack:** Full-stack TypeScript, one language top to bottom. Next.js is the dominant React meta-framework. Prisma vs SQLAlchemy gives a different ORM philosophy on the same database. AWS SQS/SNS aligns with target job descriptions and leverages existing AWS depth.

**Done state:** Core features (data aggregation, user accounts, basic UI), deployed to AWS.

### Stack 3: Go (Priority 2) → Local K8s

| Layer | Technology |
|-------|-----------|
| Backend | Go stdlib |
| Frontend | HTMX |
| Database | PostgreSQL (database/sql or sqlx) |
| Messaging | Kafka |
| Communication | gRPC (at least one service boundary) + REST |
| Auth | TBD |
| Deployment | Docker + minikube/kind + Helm |

**Why this stack:** Go aligns with Platform Engineer / SRE / Staff+ targets. HTMX is a radically different frontend philosophy (server-rendered HTML, minimal JS). Kafka is the industry standard for event streaming. Go's concurrency model (goroutines) is ideal for parallel data aggregation from multiple APIs. gRPC is a staff/principal-level differentiator. Local K8s deployment reinforces the "I can run infrastructure anywhere" narrative.

**Done state:** Data pipeline running with Kafka + gRPC, deployed on local K8s.

## Shared Layer

### AI / RAG Service
- Python-based service with a clean API that all 3 stacks call
- pgvector for vector search / embeddings storage
- Ollama for local LLM inference during development
- Vertex AI / Gemini for deployed version
- Handles: natural language queries ("where's a good 13er with low wind this Saturday?"), recommendation generation, conversational AI
- Also indexes project documentation (devlog, ADRs, comparisons) as a living knowledge base — queryable via MCP

### Custom MCP Server
- Sits at the AI layer
- Enables Kiro / AI assistants to query live mountain weather and conditions data
- Also serves project knowledge base queries ("why did we choose Kafka for the Go stack?")

### Observability (OpenTelemetry)
- Structured logging, metrics, and distributed tracing across all stacks
- Grafana + Prometheus + Jaeger (free, self-hosted — not Datadog)
- Each stack instruments with OpenTelemetry SDKs

## Cross-Cutting Concerns

| Concern | Approach |
|---------|----------|
| Local dev | Docker Compose per stack |
| CI/CD | GitHub Actions per stack (lint, test, build, deploy) |
| API contract | Shared OpenAPI spec in `shared/api-contract/` |
| Data model | Shared definitions in `shared/data-model/` |
| Auth | OAuth 2.0 / OIDC (managed in Stack 1, hand-rolled JWT in Stack 2, TBD in Stack 3) |
| Testing | TDD from day one, BDD with shared Gherkin specs, property-based / contract / mutation testing layered in over time |
| Error handling | Circuit breakers, retries with backoff, timeouts, fallback to cached data, graceful degradation — built deliberately into each stack |
| Documentation | See [Documentation Framework](#documentation-framework) below |
| SMS / Conversational AI | Built last phase; API designed early to support both rich (web) and terse (SMS) responses |

## Multi-Cloud Strategy

| Stack | Cloud | Rationale |
|-------|-------|-----------|
| Stack 1 (Python) | GCP | Cloud Run for containers, Vertex AI / Gemini free tier for AI, Cloud SQL for Postgres |
| Stack 2 (TypeScript) | AWS | Leverages existing deep AWS knowledge, SQS/SNS already in stack, free tier |
| Stack 3 (Go) | Local | Docker + K8s only — demonstrates platform engineering without cloud dependency |

## Cost Strategy

| Item | Cost | Notes |
|------|------|-------|
| Local development | $0 | Docker Compose, LocalStack for AWS, Ollama for LLM |
| GCP (Stack 1) | Free tier | Cloud Run 2M req/month, Gemini API free tier |
| AWS (Stack 2) | Free tier | SQS 1M req, SNS 1M publishes, RDS 750 hrs/month |
| LLM API (if needed) | ~$20/month | Only if Gemini free tier is insufficient |
| SMS (Twilio) | Minimal | ~$0.0079/SMS, test credentials during dev |
| Observability | $0 | Grafana + Prometheus + Jaeger, self-hosted |

## Learning Approach

### Design Before Building
For each major feature:
1. Study the relevant APIs and domain together
2. Discuss how you'd approach it in Java (existing mental model) to make comparisons explicit
3. Design the approach in the target stack — Kiro explains where and why it differs
4. Write BDD specs (shared Gherkin) before code
5. Build with TDD
6. Reflect — what was easy, hard, surprising
7. Port to next stack — Kiro highlights where the new stack forces different thinking
8. Write comparison doc

### Embrace Productive Struggle
When something is hard, Kiro asks "do you want me to explain this, or do you want to wrestle with it?" rather than immediately providing answers. The struggle is where the growth happens.

### Teach to Learn
Periodically explain concepts back to Kiro. "I think I understand Go's error handling now — let me try to explain it." Teaching is the deepest form of learning.

### Depth Over Completion
Deeply understanding one stack is more valuable than superficially finishing all three. If Stack 1 takes 6 months and the others are in progress, that's a success.

## Testing Strategy

Layered in over time, each adding a new dimension:

| Phase | Testing Approach | Tools |
|-------|-----------------|-------|
| Day 1 | TDD — tests first for every feature | pytest, Go testing, Vitest |
| Early | BDD — shared Gherkin specs across stacks | behave/pytest-bdd, godog, cucumber.js |
| When 2+ stacks share an endpoint | Contract testing | Pact |
| Data transformation layer | Property-based testing | Hypothesis, rapid, fast-check |
| Periodic quality check | Mutation testing | mutmut, go-mutesting, Stryker |
| External API integrations built | Chaos / resilience testing | Deliberate failure injection |
| 2+ stacks comparable | Load / performance testing | k6 or Locust |
| AI/RAG service | Prompt snapshot testing, RAG evaluation | syrupy, custom evaluation framework |

## Error Handling & Resilience

Built deliberately into each stack, not reactively:

- Circuit breakers — stop calling a failing service
- Retries with exponential backoff and jitter
- Timeouts and cancellation
- Fallback to cached data
- Graceful degradation — show partial results, flag what's missing
- Each stack implements the same resilience patterns differently, providing a rich comparison axis

## Documentation Framework

| Doc | Purpose | Owner | Update Pattern |
|-----|---------|-------|---------------|
| `README.md` | First impression, navigation | Kiro | Major milestones only |
| `docs/vision.md` | Long-term direction, foundation implications | Kiro | When vision evolves |
| `docs/ARCHITECTURE.md` | Source of truth for current plan | Kiro | When plan changes |
| `docs/DECISIONS.md` | Quick-reference decision log | Kiro | Append-only |
| `docs/adr/` | Detailed ADRs that teach the reader | Kiro | Write once, never update (immutable) |
| `docs/devlog/` | Narrative development story | Kiro (reviewed by Nathan) | One entry per session |
| `docs/comparisons/` | Deep-dive stack comparisons per feature | Kiro (reviewed by Nathan) | After feature built in 2+ stacks |
| `docs/learning-goals.md` | Skills to develop, progress tracking | Kiro | As skills are gained |
| `docs/ai-experiments-backlog.md` | AI concepts to explore | Kiro | As ideas emerge |
| Stack READMEs | How to run, what's in it, architectural decisions | Kiro | As features are added |

Principles: information lives in one place. No duplication — docs link to each other. Most docs are append-only so they can't go stale.

## AI Integration in Development Process

- **Steering files per stack** — AI context files in each subfolder so Kiro knows the stack's conventions and patterns
- **AI-assisted code review** — after porting a feature, review for idiomatic code vs "writing Python in Go syntax"
- **Git hooks with AI** — pre-commit checks, auto-generated commit messages
- **Prompt engineering documentation** — track which prompts work well per stack
- **AI pair programming comparison** — observe where AI helps most/least across stacks
- **Living knowledge base** — project docs vectorized and queryable via RAG/MCP

## Build Order

1. **Project foundation** — repo structure, shared API contract, data model, Docker Compose templates, steering files, CI/CD scaffolding
2. **Data pipeline (Stack 1)** — NWS API integration, multi-location fetch, data normalization. React UI built alongside, not after.
3. **Data pipeline (Stack 3)** — port to Go, highlight concurrency differences, add Kafka
4. **Data pipeline (Stack 2)** — port to TypeScript, compare async patterns
5. **Comparison doc** — deep-dive on how the three stacks handle the data pipeline differently
6. **Continue feature-by-feature** — recommendation engine, user accounts, social features, each following the same design → build → reflect → port → compare cycle
7. **Shared AI service** — extract and formalize as stacks mature
8. **SMS / conversational AI** — last phase, capstone feature
9. **Cloud deployments + Terraform** — after local dev is solid
10. **Benchmarking** — once 2+ stacks have comparable features

## Future Deliverables

- Blog post series: "I Built the Same App in Python, Go, and TypeScript"
- Architecture walkthrough video (5-10 minutes)
- Potential lightning talks at Denver/Boulder meetups
