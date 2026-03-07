# File Alignment

Files that must stay in sync. When modifying one, check the others and discuss before changing.

## Shared API Contract ↔ Stack Implementations
- `shared/api-contract/` (source of truth)
- `stack-python/` API routes
- `stack-typescript/` API routes
- `stack-go/` API routes

When the API contract changes, all stack implementations need updating. Write an ADR if the change is significant.

## Shared Data Model ↔ Stack Schemas
- `shared/data-model/` (source of truth)
- `stack-python/` SQLAlchemy models
- `stack-typescript/` Prisma schema
- `stack-go/` SQL migrations / structs

## BDD Specs ↔ Stack Test Implementations
- Shared Gherkin feature files (location TBD)
- `stack-python/` behave/pytest-bdd step definitions
- `stack-typescript/` cucumber.js step definitions
- `stack-go/` godog step definitions

## Project Overview Docs
- `README.md` (public-facing overview)
- `CONTEXT.md` (AI-facing context)
- `docs/ARCHITECTURE.md` (technical detail)
- `docs/vision.md` (long-term direction and foundation implications)
- `docs/SESSION-CONTINUITY.md` (session handoff — update at end of each session)

These five describe the same project at different levels of detail for different audiences. If the plan changes, all may need updating.

## Data Sources ↔ Research Docs
- `docs/research/` — 13 per-source reference docs (source of truth for API details)
- `.env` — API keys (gitignored, referenced from research docs)
- `data/colorado-peaks.json` — 861 peaks from 14ers.com (source of truth for peak data)
- README.md Data Sources section (summary)
- CONTEXT.md Data Sources section (summary)
- `.kiro/steering/project.md` External Dependencies section (summary)

When adding or removing a data source, update the research doc and all three summaries.

## Vision ↔ Foundation Decisions
- `docs/vision.md` Foundation Implications section (source of truth for "keep the door open" constraints)
- Data model design in all stacks
- API design in all stacks

When designing data models or APIs, check the vision's foundation implications.

## Learning and Experimentation Docs
- `docs/learning-goals.md` (skills to develop, progress tracking)
- `docs/ai-experiments-backlog.md` (AI concepts to explore)

These two overlap in the AI/stretch area. When adding AI experiment ideas, check if they should also appear as learning goals.

## Steering Files
- `.kiro/steering/*` — primary location
- If using other AI tools (Amazon Q, etc.), mirror to their config directories

## Stack READMEs
- `stack-python/README.md`
- `stack-typescript/README.md`
- `stack-go/README.md`

Each should accurately reflect the current state of that stack. Update when features are added.
