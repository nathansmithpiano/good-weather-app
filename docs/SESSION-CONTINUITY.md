# Session Continuity Notes

How to pick up where we left off between sessions. This file is updated at the end of each session.

## Multi-Session Workflow

This project benefits from using multiple parallel AI chat sessions with different focuses:
- **Kiro-Project** — app architecture, project structure, AI tooling, building features, teaching
- **Other sessions** — career strategy, research, or other specialized contexts as needed

When relaying between sessions, prefix messages with identifiers (e.g., `=== MESSAGE FROM KIRO-PROJECT ===`) for clarity. This pattern of using multiple AI contexts with different specializations is itself an experiment worth evolving.

## Starting a New Kiro-Project Session

Point the new session at these files for context:
1. `CONTEXT.md` — AI-facing project overview
2. `.kiro/steering/` — all steering files (Kiro should auto-read these)
3. `docs/ARCHITECTURE.md` — current technical plan
4. `docs/vision.md` — long-term direction and foundation implications
5. `docs/devlog/` — latest entry for where we left off
6. This file — for session workflow notes

The steering files should give Kiro enough context to continue without re-explaining the project. If something feels off, check the devlog for recent decisions.

## Key Context Not in Other Files

### Nathan's Background (for Kiro-Project's awareness)
- 14 years as a music teacher (piano, various ages, autism spectrum students)
- Teaching instincts directly inform how he wants to learn: repetition with variation, reflective practice, backwards design, differentiated instruction
- Strong Java/Spring Boot backend engineer broadening into polyglot full-stack
- The teaching background shapes how AI should interact on this project — teach, don't just generate

### The Rails Music Reader (Separate Project)
- Located at: `~/Documents/Personal/github-personal/ruby-rails-music-reader/`
- Ruby on Rails learning project, sheet music reader app
- Decided to keep separate from Summit Intelligence — two distinct projects with different purposes

## Last Session: 2026-03-06

**What was done:** Directional discussion and vision work. Stack confirmation (3 stacks, Rails considered and deferred), career target (Senior/Staff IC, Google aspirational), foundation-first philosophy, hybrid build approach (Python then Go port per feature), React always in the conversation, NWS API as sole initial data source, AI/RAG reframed as first-class learning goal. Researched Anthropic/Google AI trends (MCP, MCP Apps, agentic workflows). Created vision doc with training-aware planning, adaptive personalization, rich visualization, offline capability, and foundation implications. Created AI experiments backlog. No code written.

**What's next:**
- Directory scaffolding (stack folders, shared folder)
- NWS API research (before writing code)
- Start building Phase 1 of the Python stack
- Docker Compose setup
