# Run log

One file for each ticket: `~/.factory/<KEY>.md`. The Engineering Manager writes it at every handoff. It is the source of truth for resuming. Keep it short.

## Format

```markdown
# <KEY>: <ticket summary>

- Ticket: <link>
- Repo: <repo root>
- Worktree: <path>
- Branch: <branch>
- PR: <url or none>
- Cycle: <n> of 3 (one cycle is one return to Build; resets after the human allows more)
- Current station: <station>
- Last completed station: <station>
- Status: running | waiting for the human | stopped | finished

## Decisions

- <date> <station>: <decision> — <why>

## Dismissed findings

- <file:line> — <finding> — <date>

## Evidence

- Before: <paths, platforms, variants>
- After: <paths, platforms, variants>

## Station log

### <date> <station> (cycle <n>)

- Did: ...
- Result: pass | back to Build | stopped
- Open: ...

## Handover

<only when stopped>
```

## Rules

- Append to the station log. Do not rewrite old entries.
- Update the header fields at every handoff.
- Keep evidence files in `~/.factory/<KEY>/evidence/`, not in the repo.
