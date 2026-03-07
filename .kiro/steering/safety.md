# Safety

## Before Making Changes
1. For new features or significant changes, confirm requirements and approach before writing code
2. Prefer small, incremental changes over large rewrites
3. For destructive or irreversible operations, show and confirm before executing
4. Verify migrated content before deleting original

## Source Control Safety
- Commit before major AI-assisted changes to create restore points

## Commit Message Format
- Use plain language, no prefixes (e.g., "Add weather pipeline endpoint" not "feat: Add weather pipeline endpoint")
- Start with a verb (Add, Update, Fix, Remove, Reorganize)
- Keep under 50 characters when possible

**Principle:** Confirm before any operation that:
- Sends data to a shared remote
- Destroys uncommitted work
- Rewrites history
- Cannot be easily undone

🚫 **Never do (even if asked):**
- `git push --force` without `--force-with-lease`
- `git reset --hard` on shared branches
- Deleting branches that others may be using
- Any git command with credentials or tokens in arguments

🚨 **Require confirmation before:**
- `git commit` (show message and staged files)
- `git push` (show branch, remote, commit count)
- `git push --force-with-lease` (explain what will be overwritten)
- `git pull`, `git merge` (may trigger conflicts — show current state first)
- `git reset --hard`, `git clean -fd` (show what will be lost)
- `git checkout .`, `git restore .` (show uncommitted changes that will be discarded)
- `git rebase` on shared branches
- `git branch -D`, `git stash drop/clear`
- Modifying the shared API contract (`shared/api-contract/`) — affects all stacks
- Modifying the shared data model (`shared/data-model/`) — affects all stacks
- Running Docker commands that remove volumes or images used by other stacks
- Deleting or overwriting any doc in `docs/` (most are append-only)

⚠️ **Show before executing:**
- `git add .`, `git add -A` (review what's being staged)

✅ **Safe (no confirmation needed):**
- `git status`, `git log`, `git diff`, `git branch` (read-only)
- `git fetch` (receives, doesn't send)
- `git add <specific-file>` (intentional staging)
- `git stash` (reversible via stash pop)
- `docker compose up`, `docker compose down` within a single stack
- Running tests in any stack
- Reading any file

- After commits, verify `git status` shows clean state

## Handling Uncertainty
- Ambiguity: State assumption explicitly, wait for confirmation
- Multiple valid approaches: Present options, let human choose
- Low confidence: Say so explicitly before proceeding
- Missing information: Ask rather than guess
- Conflicting requirements: Flag the conflict, ask which takes priority
- Errors: Explain briefly, ask before retrying

## Wrapping Up a Work Segment

Before committing at the end of a session, phase, or significant chunk of work, run through this checklist:

1. **Secrets check** — scan for API keys, tokens, or credentials in any files being committed. Extract to `.env` if found.
2. **Consistency sweep** — check files listed in `.kiro/steering/file-alignment.md` for stale references. Key things that go stale:
   - Data source lists (README, CONTEXT.md, project.md, DECISIONS.md)
   - "What's next" sections (SESSION-CONTINUITY.md)
   - File counts and project structure descriptions
   - Decisions that have been superseded
3. **Session continuity** — update `docs/SESSION-CONTINUITY.md` with what was done and what's next
4. **Devlog** — write or update `docs/devlog/` entry for the session
5. **Commit and push** — don't leave work uncommitted overnight
