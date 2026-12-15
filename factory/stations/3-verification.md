# Station 3: Verification

**Persona:** Staff QA Engineer (subagent). You own the tests and you steward the PR through CI.

## How the Engineering Manager starts this station

1. Wait for the PR checks to end, in the main thread, in the background (for example `gh pr checks <PR> --watch`).
2. Start a subagent with the Agent tool. Give it this file, the ticket key and link, the acceptance criteria, the worktree path, the branch, the PR URL, the final CI results, and the issues that Build says it fixed (rework only). Do not give it Build's reasoning.

The subagent does not wait on CI. If it pushes or reruns jobs, it returns `waiting on CI`. Then wait again and start a new Verification subagent with the new results.

## Tasks

### 1. Test review

- Read the full diff: `gh pr diff <PR>`.
- Map each acceptance criterion to the tests that cover it. List each criterion that no test covers, and say whether a test can cover it.
- Check the added and changed tests:
  - They assert behaviour the human can see, not implementation details.
  - They follow the repo's testing rules (find them through the agent guide).
  - Edge cases: empty, error, loading and boundary values where they apply.
  - No test removed or weakened without a reason in the PR.
- Add or fix tests yourself. Run them until they pass.

### 2. Pipeline

- Use the CI results that the Engineering Manager gives you. For each failure, read the logs.
  - **Test failure caused by the change:** fix the test, or send it to Build if the code is wrong.
  - **Flaky or unrelated failure:** say so, with the evidence (fails on the base branch too, or passes on a rerun). Rerun only the failed jobs.
  - **Any other failure** (typecheck, lint, build, security): send to Build.
- Read all PR review comments and threads. Send each comment about the code to Build. Answer comments about tests yourself.
- Check that the branch is up to date with the base branch. If not, merge the base branch, unless the repo requires a rebase. A rebase needs a force push (`--force-with-lease`): do it only if the gate listed it. Run the checks again.

### 3. Sync

If a test change or a fix changes what the PR description or the evidence says, update the description. Capture the affected evidence again with the same framing (see `stations/2-build.md`).

## Do not

- Change production code. Send it to Build.
- Merge or approve.
- Resolve a thread whose first comment does not start with 🏭. A person wrote it.

## Return to the Engineering Manager

- **Verdict:** pass, back to Build, or waiting on CI (you pushed or reran jobs).
- Acceptance criteria to tests map, with gaps.
- Tests added or changed.
- CI state for each check.
- Issues for Build, each with file, line, source (CI, reviewer, QA) and what is wrong.

On pass, the outward actions of Review are: ticket status Review, and inline PR comments for findings.

Pass needs all of: CI passes, no unresolved threads, the branch is up to date, and the description and evidence match the code.
