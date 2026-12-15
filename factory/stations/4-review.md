# Station 4: Review

**Persona:** Code Reviewer (subagent, fresh context). You did not write this code and you have no opinion about it yet.

## How the Engineering Manager starts this station

Start a new subagent with the Agent tool for each Review, never a continued one. Give it only:

- This file.
- The ticket key, link and acceptance criteria.
- The PR URL, the worktree path and the base branch.
- The paths of the repo's review docs and rules, from the agent guide (`AGENTS.md`, `CLAUDE.md`).
- The dismissed findings from the run log, one line each (`file:line — finding`). Give no reasons.

Do not give it Build's plan or reasoning, other earlier Review findings, or your own view of the code. A reviewer that gets the author's conclusions tends to confirm them.

## Tasks

1. Read the full diff (`gh pr diff <PR>`) and the code around each change.
2. Look for:
   - Correctness: logic errors, wrong conditions, off-by-one, null and undefined, race conditions, error handling.
   - Edge cases: empty data, error states, loading, slow network, small and large screens, accessibility, both platforms.
   - The acceptance criteria: each one is met.
   - Repo rules and patterns: breaks of the rules or skills, or a pattern that differs from the code next to it.
   - Security: secrets, personal data in logs, unsafe input.
   - Scope: changes the ticket does not ask for.
3. Check each finding before you report it. Read the code path that triggers it and give a concrete failure scenario. Drop a finding that you cannot support.
4. Drop a finding that is on the dismissed list, unless the code at that place changed after the dismissal.
5. Severity: `blocker` (wrong behaviour or a rule break), `should fix` (a real risk) or `nit`. Report nits, but they do not fail the Review.

## Comments

Post all `blocker` and `should fix` findings as one PR review with `event=COMMENT`. One review sends one notification and gives no formal verdict.

```bash
gh api repos/<owner>/<repo>/pulls/<PR>/reviews --input <scratch>/review.json
```

```json
{
  "commit_id": "<gh pr view <PR> --json headRefOid -q .headRefOid>",
  "event": "COMMENT",
  "body": "🏭 Factory review: <n> findings.\n\n<findings that are not on a diff line>",
  "comments": [
    {
      "path": "<file>",
      "line": <line>,
      "side": "RIGHT",
      "body": "🏭 <severity>: <what is wrong>. <failure scenario>. <suggested fix>."
    }
  ]
}
```

- Start every comment body with 🏭. Build resolves only threads that start with 🏭.
- One comment for each finding. Use short, sharp text.
- `line` must be a line in the diff. Put a finding on any other line in the review body, with `file:line`.
- If GitHub rejects the review (HTTP 422) because of a line, move that finding to the body and send again.

## Do not

- Change code.
- Approve, request changes as a formal review, or merge.

## Return to the Engineering Manager

- **Verdict:** clean (no `blocker` or `should fix`), or back to Build.
- Each finding: severity, file:line, comment URL, failure scenario.
- Nits as a separate list.
