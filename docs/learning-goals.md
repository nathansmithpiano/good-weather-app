# Learning Goals

Skills and technologies to develop through this project. Grouped by when they'll come into play.

## Primary — Core of the First Features

| Technology | Use Case | What to Learn |
|---|---|---|
| Python (beyond scripting) | Stack 1 backend | FastAPI, async/await, type hints, project structure, packaging |
| React | Stack 1 frontend | Component architecture, hooks, state management, responsive design |
| PostgreSQL + SQLAlchemy | Stack 1 data layer | ORM patterns, migrations, pgvector for embeddings |
| Go | Stack 3 backend | Goroutines, channels, error handling, stdlib HTTP, project layout |
| HTMX | Stack 3 frontend | Server-rendered HTML, minimal JS, hypermedia-driven apps |
| Docker Compose | All stacks local dev | Multi-service orchestration, networking, volumes |
| TDD in Python/Go/TS | All stacks | pytest, Go testing package, Vitest — how each ecosystem approaches testing |

## Secondary — Natural Extensions During Build

| Technology | Use Case | What to Learn |
|---|---|---|
| TypeScript + Next.js | Stack 2 full-stack | Server components, API routes, SSR vs CSR, one-language top-to-bottom |
| Prisma | Stack 2 data layer | Schema-first ORM, compare to SQLAlchemy's flexibility |
| Redis Streams | Stack 1 messaging | Lightweight event streaming, pub/sub patterns |
| Kafka | Stack 3 messaging | Distributed event log, consumer groups, Go Kafka clients |
| AWS SQS/SNS | Stack 2 messaging | Managed messaging, compare to self-hosted alternatives |
| gRPC | Stack 3 communication | Protocol buffers, service definitions, compare to REST |
| BDD (Gherkin) | All stacks | Shared specs across stacks — behave, godog, cucumber.js |
| OpenTelemetry | All stacks | Structured logging, metrics, distributed tracing |

## Stretch — Later Phases

| Technology | Use Case | What to Learn |
|---|---|---|
| RAG / pgvector | Shared AI service | Embeddings, vector search, retrieval-augmented generation |
| LLM integration | Conversational AI | Prompt engineering, context management, Ollama, Gemini API |
| Custom MCP server | AI tooling | Extending AI assistants with project-specific capabilities |
| Terraform | GCP + AWS deploy | Multi-cloud IaC, state management, modules |
| Kubernetes | Stack 3 deploy | minikube, Helm charts, pod orchestration |
| GCP Cloud Run | Stack 1 deploy | Container-based serverless, Cloud SQL, Vertex AI |
| Property-based testing | Data pipeline | Hypothesis (Python), rapid (Go), fast-check (TS) |
| Contract testing | Cross-stack API | Pact — verify all stacks implement the same contract |
| SMS / Twilio | Conversational interface | Stateful conversations, intent recognition, graceful degradation |
| MCP Apps | AI experiments | Interactive UIs rendered inside AI conversations |
| Agentic workflows | AI experiments | Multi-step task planning, tool orchestration, state management |
| Tool use / function calling | AI experiments | Schema definition, execution loops, error handling patterns |
| AI evaluation and testing | AI experiments | Testing agent outputs, building evaluation frameworks |

## Progress Tracking

_Updated as we build. Check marks indicate hands-on experience gained, not mastery._

- [ ] Python/FastAPI — built a real API endpoint
- [ ] React — built a real component consuming live data
- [ ] Go — built a real HTTP handler
- [ ] HTMX — built a real server-rendered interactive page
- [ ] TypeScript/Next.js — built a real full-stack feature
- [ ] PostgreSQL — designed and migrated a real schema
- [ ] Docker Compose — orchestrated a multi-service stack
- [ ] TDD — wrote tests first for a real feature in all 3 stacks
- [ ] BDD — shared Gherkin spec implemented across 2+ stacks
- [ ] Redis Streams — published and consumed real events
- [ ] Kafka — produced and consumed with Go
- [ ] gRPC — defined a service and called it
- [ ] OpenTelemetry — instrumented a request across services
- [ ] RAG — queried vectorized data with natural language
- [ ] Terraform — provisioned real cloud infrastructure
