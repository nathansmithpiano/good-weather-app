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
4. `docs/devlog/` — latest entry for where we left off
5. This file — for session workflow notes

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

## Last Session: 2026-03-05

**What was done:** Full project planning — app concept, stack selection, architecture, steering files, learning goals, documentation framework. No code written.

**What's next:**
- Directory scaffolding (stack folders, shared folder)
- `.gitignore`
- Research docs on NWS API, CAIC, SNOTEL
- First ADRs
- Start designing the data pipeline
