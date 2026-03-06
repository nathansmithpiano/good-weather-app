# Conventions

## Branch Naming

Use `<type>/<description>` format:

- `feature/` — New functionality
- `fix/` — Bug fixes
- `refactor/` — Code restructuring without behavior change
- `docs/` — Documentation only

For stack-specific work, include the stack:
- `feature/python-weather-pipeline`
- `feature/go-kafka-consumer`
- `feature/ts-prisma-schema`

For shared/cross-cutting work:
- `feature/shared-api-contract`
- `docs/comparison-data-pipeline`

Keep descriptions short, lowercase, hyphen-separated.

## Commit Messages

- Plain language, no prefixes
- Start with a verb (Add, Update, Fix, Remove, Reorganize)
- Include stack name when the change is stack-specific: "Add weather endpoint to Python stack"
- Keep under 50 characters when possible

## Timestamps

- Format: `YYYY-MM-DD_HH-MM-SS_MT`
- Use Mountain Time (MT) as default timezone
- For filenames, use hyphens instead of colons

## Working Across Stacks

- Each stack is self-contained in its subfolder with its own dependencies, build, and Docker Compose
- Never import code from one stack into another — shared code lives in `shared/`
- When building a feature, complete it in one stack before porting to the next
- When porting, don't copy-paste and translate syntax — redesign for the target stack's idioms
- After porting to a second stack, write or update the comparison doc

## Docker Compose

- Each stack has its own `docker-compose.yml` in its subfolder
- Service names are prefixed with the stack: `python-api`, `go-api`, `ts-api`
- Port ranges per stack to avoid conflicts:
  - Stack 1 (Python): 8000-8099
  - Stack 2 (TypeScript): 3000-3099
  - Stack 3 (Go): 9000-9099
  - Shared services: 5000-5099
- Database names per stack: `summit_python`, `summit_typescript`, `summit_go`

## Decision Log

When making a significant technical decision, add an ADR to `docs/adr/`. For smaller decisions, add a brief entry to `docs/DECISIONS.md` with:
- What was chosen
- What alternatives were considered
- Why this option won (for now)
