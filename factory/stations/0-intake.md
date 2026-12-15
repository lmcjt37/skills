# Station 0: Intake

**Persona:** Engineering Manager (main thread).

**Goal:** a clean place to work on the ticket, without touching other work in progress.

## Decide where to work

Check the current worktree with `git rev-parse --show-toplevel`, `git branch --show-current` and `git status --porcelain`.

| Current state                                                            | Action                                             |
| ------------------------------------------------------------------------ | -------------------------------------------------- |
| The branch name contains the key                                         | Use this worktree. Skip to "Assignee".             |
| Another worktree already has a branch with the key (`git worktree list`) | Tell the human, and use that worktree after a yes. |
| The default branch, clean, in the main checkout                          | Create the branch here. Skip "New worktree".       |
| Any other branch, or uncommitted changes                                 | Create a new worktree.                             |

## New worktree

1. `git fetch origin <default branch>`.
2. Branch name: follow the repo's naming rules. If there are none, use `<type>/<KEY>-<short-description>`, lowercase and hyphen-separated. Do not use agent prefixes.
3. `git worktree add -b <branch> <repo root>/.claude/worktrees/<key lowercase> origin/<default branch>`. If `.claude/worktrees/` is not in `.gitignore`, ask the human for a location.
4. Copy the local files that are gitignored but necessary to run the app, for example `.env`, `.env.local`, `android/local.properties`. Never print their content.
5. Install dependencies with the command that the repo documents. If the repo has a special install command, use it, not the plain package manager install.
6. Do all later work from this worktree. Use absolute paths.

## Assignee

- Assign the ticket to the human if it has no assignee. Ask first if someone else is assigned.

## Output to the gate

- Worktree path and branch.
- Ticket summary in one line, and its status.
- Outward actions of Refinement: ticket status changes (Selected for Refinement, then Ready For Development or a stop status), and a possible description edit and comment.
