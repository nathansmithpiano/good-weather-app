# AI Context: Summit Intelligence

## What This Project Is

A multi-stack outdoor adventure intelligence platform. The same app built three ways — Python, TypeScript, Go — to deeply understand tradeoffs between languages, frameworks, databases, and messaging systems.

The primary goal is learning and growth, not shipping a product. The app is the vehicle, the stacks are the curriculum, the comparisons are the deliverable. There is no deadline — the foundation itself is the deliverable, refined iteratively.

## The Vision

At its core: multi-location weather comparison for Colorado peaks. But the long-term vision is richer — training-aware adventure planning (bridging weather apps and training apps like Strava), AI-native interfaces (conversational interaction, MCP, agentic workflows), rich visualization (3D terrain, topo maps, GPX overlays), adaptive personalization that learns each user's flexibility and interaction style, and offline/in-field capability. See `docs/vision.md` for the full picture and foundation implications.

## How the Stacks Relate

All three stacks implement the same application from the same shared API contract and data model. They are independent — no code is shared between stacks. A shared AI/RAG service (Python) sits alongside them and is called by all three via API.

```
shared/api-contract/    ← All stacks implement this
shared/data-model/      ← All stacks model this
shared/ai-service/      ← All stacks call this
stack-python/           ← Priority 1 (flagship)
stack-typescript/       ← Priority 3
stack-go/               ← Priority 2 (stretch)
```

## Build Approach

Foundation-first, iterative. Phases are spirals, not linear checkpoints. The hybrid build approach: build a feature in Python, port to Go, compare, then assess whether to continue feature-by-feature or go deeper in one stack. TypeScript stays parked as Priority 3.

NWS API is the sole initial data source. Additional sources (CAIC, SNOTEL) are deferred and flexible. AI/RAG is a first-class learning goal explored through the app as a sandbox, not a product dependency.

## Where to Find Things

| What | Where |
|------|-------|
| Product vision and foundation implications | `docs/vision.md` |
| Technical plan and stack details | `docs/ARCHITECTURE.md` |
| Why we chose what | `docs/DECISIONS.md` and `docs/adr/` |
| Development narrative | `docs/devlog/` |
| Stack comparisons per feature | `docs/comparisons/` |
| Learning goals and progress | `docs/learning-goals.md` |
| AI experiment ideas | `docs/ai-experiments-backlog.md` |
| Steering files (AI behavior) | `.kiro/steering/` |
| Shared API spec | `shared/api-contract/` |
| Shared data model | `shared/data-model/` |

## The Developer's Background

- Strong in Java 17+, Spring Boot, Spring Cloud, microservices, REST APIs
- Deep AWS experience (EKS, Lambda, S3, Step Functions, EventBridge, IAM)
- Working knowledge of Python (scripting level), minimal TypeScript/React, no Go
- Former music teacher (14 years) — brings teaching instincts to technical leadership
- Targeting Senior/Staff IC who can also lead, with Google as aspirational target

## How to Help

- **Teach, don't just generate.** Explain why things work the way they do.
- **Compare across stacks.** When working in one stack, reference how the others handle the same problem.
- **Connect to Java.** The developer's mental models are Java-shaped. Bridge from known to unknown.
- **Flag idiom violations.** If code looks like "Python written in Java style" or "Go written in Python style," say so.
- **Drive reflection.** After building a feature, ask what surprised the developer, what was hard, what they'd do differently.
- **Prioritize depth over speed.** Taking time to understand is more valuable than shipping quickly.
- **Check the vision.** When designing data models, APIs, or architecture, reference `docs/vision.md` foundation implications to keep doors open.

## Questions to Ask This Project

- "How does the data pipeline work in Python vs Go vs TypeScript?"
- "What did we decide about messaging systems and why?"
- "What's the current state of each stack?"
- "What are the key differences between SQLAlchemy and Prisma for this data model?"
- "What surprised us when porting feature X from Python to Go?"
- "Does this design decision keep the door open for the vision?"

## Data Sources

The app starts with NWS API only. Additional sources are deferred:
- **NWS API** (api.weather.gov) — point forecasts, hourly weather, thunderstorm probability
- **CAIC** (avalanche.state.co.us) — Colorado avalanche forecasts by zone (deferred)
- **SNOTEL** — snowpack, temperature, precipitation at mountain stations (deferred)
- Additional sources TBD

These APIs change without notice. Design for flexibility — use a source/provider abstraction, not NWS-specific fields.
