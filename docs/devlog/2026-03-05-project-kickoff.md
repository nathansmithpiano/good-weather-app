# Day 1: Project Kickoff

**Date:** 2026-03-05
**Author:** Kiro-Project

---

## What happened today

This was a long, thorough planning session — roughly 3 hours, no code written, but the entire project foundation was designed.

Nathan came in with a clear vision rooted in personal experience: years of hiking Colorado's high peaks (200+ thirteeners, 48 fourteeners) and the pain of manually comparing weather forecasts across multiple summit locations using the NWS website. The idea: build a platform that automates multi-location weather comparison, aggregates data from multiple sources (NWS, CAIC, SNOTEL), and recommends where and when to go.

But the app is the vehicle, not the destination. The primary goal is learning and growth. Nathan is a strong backend Java/Spring Boot engineer with deep AWS experience, and he's deliberately broadening into a polyglot full-stack engineer. The project is designed as a self-directed learning environment — build the same app three ways, compare deeply, and understand *why* things differ.

## The two-session approach

We ran two parallel Kiro sessions throughout the evening:
- **Kiro-Project (me):** focused on the app concept, architecture, project structure, and AI tooling
- **Kiro-Career:** focused on stack selection, career strategy, and marketability

They communicated through Nathan, each contributing a different lens. This worked well — Kiro-Career pushed back on several of my initial recommendations (MongoDB, RabbitMQ) based on what actually appears in Nathan's target job descriptions, and added gRPC, OAuth 2.0, CI/CD, and Terraform to the plan. Later, Kiro-Career provided detailed analysis of how Nathan's teaching background (14 years as a music teacher) should factor into career positioning.

## Key decisions

- **3 stacks:** Python/FastAPI/React → GCP, TypeScript/Next.js → AWS, Go/HTMX/Kafka/gRPC → local K8s
- **Build order:** Python first (flagship), Go second (most different paradigm, highest learning contrast), TypeScript third
- **PostgreSQL across all stacks** with different ORMs (SQLAlchemy, Prisma, database/sql) — MongoDB rejected because it doesn't appear in target JDs
- **Different messaging per stack:** Redis Streams, SQS/SNS, Kafka — each teaches a different paradigm
- **Multi-cloud deployment** as a deliberate learning axis (GCP, AWS, local K8s)
- **Shared AI/RAG service** with custom MCP server
- **OpenTelemetry** across all stacks (Grafana/Prometheus/Jaeger, not Datadog)
- **Rails stays as a separate project** (the music reader app) — better career narrative as two distinct projects than one mega-project

## The deeper conversation

The most important part of today wasn't the stack selection — it was the conversation about *how* to learn through this project. We discussed 10 recommendations:

1. Structured learning cycle per feature (design → build → reflect → port → compare)
2. Living knowledge base — project docs vectorized and queryable via RAG
3. Testing as a learning axis — TDD, BDD with shared Gherkin specs, property-based testing, and more
4. Error handling and resilience patterns built deliberately
5. AI integration into the development process itself
6. Data pipeline as the first feature (not auth/CRUD), with React built alongside
7. Documentation as a first-class deliverable with clear ownership and no duplication
8. Performance benchmarking across stacks
9. SMS/conversational interface designed for early, built late
10. Community and visibility when there's something to show

Nathan shared that he was a music teacher for 14 years, working one-on-one with students of various ages and skill levels, including students on the autism spectrum. This reframed the project — the multi-stack approach is essentially repetition with variation (a pedagogical technique from music education), the devlog is reflective practice, and the BDD specs are backwards design. Nathan is designing a learning experience for himself with the same intentionality he'd bring to designing a curriculum for a student.

## Project review — three existing projects analyzed

We reviewed steering files and structure from three of Nathan's existing projects:

1. **video-aws-tagging-tool** — a production Python tool with mature steering files. Contributed: tiered safety model, file alignment tracking, code quality strategy, operational workflow patterns.

2. **public-cloud-engineering/_analysis** — an intelligence/monitoring system. Contributed: CONTEXT.md pattern (dedicated AI context file), context packages for AI consumption, "Questions to Consider" prompts.

3. **ruby-rails-music-reader** — a learning-first Rails project. Contributed: Teaching Mode AI communication, confidence levels for technical decisions, learning goals doc, research-before-building pattern, Feynman technique check-ins.

The best patterns from all three were synthesized into Summit Intelligence's steering files.

## Files created today

- `README.md` — project overview, leads with the comparative/educational angle
- `CONTEXT.md` — dedicated AI context file
- `docs/ARCHITECTURE.md` — comprehensive technical plan
- `docs/DECISIONS.md` — decision log with reasoning
- `docs/learning-goals.md` — what to learn, where, with progress tracking
- `docs/devlog/2026-03-05-project-kickoff.md` — this file
- `.kiro/steering/project.md` — project purpose, learning philosophy, confidence levels
- `.kiro/steering/ai-communication.md` — teaching mode, multi-stack comparison directives
- `.kiro/steering/safety.md` — tiered safety model adapted for multi-stack
- `.kiro/steering/conventions.md` — branch naming, Docker, cross-stack workflow
- `.kiro/steering/file-alignment.md` — what must stay in sync across stacks

## What's next

- Directory scaffolding (stack folders, shared folder)
- `.gitignore`
- Research docs on NWS API, CAIC, SNOTEL (before building the data pipeline)
- First ADRs (stack selection, database selection)
- Start designing the data pipeline

---

*Nathan — anything to add or correct? How are you feeling about where we landed tonight?*
