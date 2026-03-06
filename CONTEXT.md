# AI Context: Summit Intelligence

## What This Project Is

A multi-stack outdoor adventure intelligence platform. The same app built three ways — Python, TypeScript, Go — to deeply understand tradeoffs between languages, frameworks, databases, and messaging systems.

The primary goal is learning and growth, not shipping a product. The app is the vehicle, the stacks are the curriculum, the comparisons are the deliverable.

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

## Where to Find Things

| What | Where |
|------|-------|
| Technical plan and stack details | `docs/ARCHITECTURE.md` |
| Why we chose what | `docs/DECISIONS.md` and `docs/adr/` |
| Development narrative | `docs/devlog/` |
| Stack comparisons per feature | `docs/comparisons/` |
| Learning goals and progress | `docs/learning-goals.md` |
| Steering files (AI behavior) | `.kiro/steering/` |
| Shared API spec | `shared/api-contract/` |
| Shared data model | `shared/data-model/` |

## The Developer's Background

- Strong in Java 17+, Spring Boot, Spring Cloud, microservices, REST APIs
- Deep AWS experience (EKS, Lambda, S3, Step Functions, EventBridge, IAM)
- Working knowledge of Python (scripting level), minimal TypeScript/React, no Go
- Former music teacher (14 years) — brings teaching instincts to technical leadership
- Targeting Staff/Principal SWE, Platform Engineer, or Engineering Manager roles

## How to Help

- **Teach, don't just generate.** Explain why things work the way they do.
- **Compare across stacks.** When working in one stack, reference how the others handle the same problem.
- **Connect to Java.** The developer's mental models are Java-shaped. Bridge from known to unknown.
- **Flag idiom violations.** If code looks like "Python written in Java style" or "Go written in Python style," say so.
- **Drive reflection.** After building a feature, ask what surprised the developer, what was hard, what they'd do differently.
- **Prioritize depth over speed.** Taking time to understand is more valuable than shipping quickly.

## Questions to Ask This Project

- "How does the data pipeline work in Python vs Go vs TypeScript?"
- "What did we decide about messaging systems and why?"
- "What's the current state of each stack?"
- "What are the key differences between SQLAlchemy and Prisma for this data model?"
- "What surprised us when porting feature X from Python to Go?"

## Data Sources

The app aggregates data from external APIs:
- **NWS API** (api.weather.gov) — point forecasts, hourly weather, thunderstorm probability
- **CAIC** (avalanche.state.co.us) — Colorado avalanche forecasts by zone
- **SNOTEL** — snowpack, temperature, precipitation at mountain stations
- Additional sources TBD

These APIs change without notice. Design for flexibility.
