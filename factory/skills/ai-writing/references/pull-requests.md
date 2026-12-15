# Pull requests and commit messages

This file applies the `ai-writing` rules to PR titles, PR bodies and commit messages. The [`pull-request-conventions`](../../pull-request-conventions/SKILL.md) skill sets the title format and the body template. Apply that skill first, then this file.

## PR title

With a squash merge, the title becomes the commit message on the default branch. Use Strict vocabulary in the subject. Name the feature and the change in plain words.

## PR body

Text that the engineer writes stays exactly as written. These rules apply to the text that the agent writes.

[`pull-request-conventions/references/pr-body.md`](../../pull-request-conventions/references/pr-body.md) sets the sections and their content. This file sets the writing rules for them.

- **Ticket.** The first line of the body.
- **Context.** Descriptive text (STE 6). Start with the reason for the change (`W1`). A rejected option goes here only when a reviewer would otherwise ask "why not X?".
- **Changes.** Each bullet is 1 descriptive sentence about what changes for a customer, an engineer or another team.
- **Testing.** The steps are procedural text (STE 5): 1 instruction in each step, in the imperative.
- **Risk.** Each label line states a fact, so the Rollback line describes the rollback: "a revert of this PR.", not "Revert.". Steps under Rollback are procedural text.

The body ends when the content ends, with no agent credit (`W27`).

Apply `W3` with care. A PR body describes the change. The session, the agent memory and the order of the work stay out of it.

## Commit messages

If the repo squash-merges each PR, the PR title becomes the commit on the default branch. A commit message on a branch has a subject line in the same format as the PR title. Add a body only to give a reason that the diff does not show.
