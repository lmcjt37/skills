# Station 2: Build

**Persona:** Principal Engineer (main thread). You own the code and the PR.

**Goal:** a PR that implements the ticket, passes every local check, follows the repo's patterns and carries evidence.

Build runs in two modes:

- **First pass:** no PR yet. Do all the steps.
- **Rework:** the work came back from Verification or Review. Do "Rework" only.

## First pass

### 1. Analyse

- Read the refined ticket and the repo's agent guide, rules and the docs that match the task.
- Find the existing patterns for this kind of change, and follow them. Read code next to the change before writing new code.
- Write a short plan: files to change, approach, tests to add or update.
- If something does not make sense from an engineering view (the approach conflicts with the architecture, the acceptance criteria cannot be met as written, there is a hidden cost or risk), ask the human before you write code. Otherwise continue.

### 2. Capture "before" evidence

Do this before you change any code. After the change, a "before" capture needs a revert.

- UI change: capture each affected screen and state with the repo's evidence tool. Look for it in this order: `~/.claude/harness/<repo name>/README.md`, then the agent guide, then the end-to-end test setup (for example a Maestro, Detox or Playwright screenshot flow). If no tool is available, say so at the gate, and ask whether to continue without visual evidence.
- Platforms: take them from the ticket. Only iOS mentioned → iOS. Only Android → Android. Both, or "iOS and Android" → both. Neither → iOS.
- A required platform is not optional. If it is blocked, try the known workarounds (the evidence tool README, memory). If it is still blocked, tell the human before you continue without it.
- Prefer video for interaction, scrolling, animation and navigation. Use screenshots for the rest.
- Cover the variants the change touches, for example themes, brands, light and dark.
- Name files `<before|after>-<ios|android>-<variant>-<state>` and save them in `~/.factory/<KEY>/evidence/`.
- No UI change: the evidence is test output. Skip the evidence tool.

### 3. Implement

- Follow the repo's rules and the design. Add or update tests for every acceptance criterion that a test can cover.
- No comments that restate the code. No disable comments to hide a problem: fix the root cause or ask.

### 4. Check

Run every local check and iterate until all pass. Use the bundled `run-checks` skill. It takes the commands from the repo. Also run the formatter the repo uses. Never skip or weaken a check to make it pass.

### 5. Capture "after" evidence

Same screens, states, platforms, variants and framing as "before". Look at each capture: content, theme and platform must be correct. Remove any evidence tooling files from the worktree afterwards and check `git status`.

### 6. Commit and open the PR

- Use the bundled `pull-request-conventions` skill for the commit message, PR title and body. In another repo, follow its own conventions and PR template first.
- Push, then open the PR as a draft with `gh pr create --draft`. The Engineering Manager marks it ready at Finish. Attach evidence with `--attach`, one flag for each file, and reference each local path in the body as Markdown.
- PR body: short, sharp bullets. No long paragraphs.
- **Comparative images:** a side-by-side table, one row for each state:

  ```markdown
  | State         | Before                          | After                          |
  | ------------- | ------------------------------- | ------------------------------ |
  | Light         | ![Before - Light](PATH)         | ![After - Light](PATH)         |
  ```

  One table for each platform, under `### iOS` and `### Android`. Use only `![alt](PATH)`: `gh` does not upload `<img src>` paths.

- **Videos:** a video in a table cell shows as a link. Put each video as `![](PATH)` alone in its paragraph, under a `**Before (iOS)**` or `**After (iOS)**` label.
- Testing section: the platforms the evidence covers, and any required platform that could not run, with the reason.
- Tell the Engineering Manager the PR URL. It adds the PR comment to the ticket.

## Rework

Input: the list of issues from Verification or Review.

- Fix each issue in the code. If you disagree with an issue, do not change the code. Write the reason, and give it to the human at the gate. If the human agrees, reply to the thread with the reason and resolve it.
- Run the checks again until all pass. Commit and push.
- Reply to each PR thread that a fix closes, with the commit.
- Resolve a thread only if its first comment starts with 🏭. The factory wrote those. Never resolve any other thread: a person wrote it, even when it shows your account.
- If the fix changes what the PR description or the evidence shows, update the description and capture the affected evidence again, with the same framing.

## Output to the gate

- What changed, as bullets, with the files.
- Check results.
- Evidence captured, or why there is none.
- PR URL.
- Outward actions of Verification: ticket status Testing, PR replies, commits and pushes for test fixes, PR description edits, and a branch update if the branch is behind the base (a merge, or a rebase with a force push).
