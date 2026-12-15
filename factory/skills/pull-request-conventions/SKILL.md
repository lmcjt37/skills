---
name: pull-request-conventions
description: Use this skill before you open or edit a pull request. Use it also before you draft a commit message, a PR title or a PR body. It covers the PR title format, the PR title types and the PR body format.
---

# Pull request conventions

This skill gives the rules for a commit message, a PR title and a PR body. The repo's own files take priority over this skill.

Do each step in order.

## 1. Read the live files

Find and read the files that set the rules in the current repo, if they exist:

- The commit lint config, for example `commitlint.config.js` or `.commitlintrc`. It sets the allowed types and the subject case.
- The PR title check, for example a workflow in `.github/workflows/` that lints PR titles. It can set the allowed ticket keys and the paths that are not shipped code.
- The PR template, for example `.github/pull_request_template.md`. It sets the sections of the PR body.
- `CONTRIBUTING.md` and the agent guide (`AGENTS.md`, `CLAUDE.md`).

If a repo file disagrees with this skill, follow the file. If the repo has none of these files, use the defaults below.

## 2. Write the PR title

With a squash merge, the PR title becomes the commit message on the default branch. The default format is Conventional Commits with the ticket key as the scope:

```
type(TICKET-KEY): subject
```

### Type

Read [`references/pr-title-types.md`](references/pr-title-types.md) to choose the type. If the repo has an allowed-types list, use only a type from it.

### Scope

- If the PR changes shipped code and has a ticket, use the ticket key as the scope.
- If the PR changes no shipped code and has no ticket, omit the scope: `docs: description`.
- If the repo's title check accepts only ticket keys, a descriptive scope such as `feat(cards):` fails.

### Subject

- Write the subject in lower case or sentence case, in the imperative, with no period at the end.
- Name the primary feature that the change is for. Use the product name that a reader recognises, not the directory name. For example, write `car insurance` for `src/carInsurance/`.
- If the change is not for one feature, name the shared area, for example the shared components, the CI workflows or the agent skills.

### Length

Write 90 characters or fewer for the full title, with the type and the scope. To count the characters, run `printf '%s' '<title>' | wc -m`. The limit leaves space for a PR number, for example ` (#1234)`, that a squash merge or a cherry-pick can add.

### Special titles

- **Breaking change.** Add `!` after the scope only for a breaking change or a major version.
- **Cherry-pick to a release branch.** Keep the exact title of the original PR and end it with that PR's number, for example `fix(PROJ-1234): stop the crash on the payment screen (#8817)`.

### Examples

These titles pass the default rules:

```
feat(PROJ-1234): add the payment arrangement screen
fix(PROJ-1234): stop the crash on the repayment screen
test(PROJ-1234): correct the end-to-end flow for the renewal journey
revert(PROJ-123): "feat(PROJ-100): add the card freeze screen (#10)"
docs: add the pull request conventions to the agent skills
```

These titles fail the default rules:

```
hotfix(PROJ-1234): stop the crash        # hotfix is not a type
feat(cards): add the freeze screen       # the scope is not a ticket key
feat: add the card freeze screen         # shipped code needs a ticket scope
Add the card freeze screen               # no type
```

## 3. Write the PR body

1. If the repo has a PR template, use its sections.
2. Follow [`references/pr-body.md`](references/pr-body.md) for the content of each section.
3. Apply the [`ai-writing`](../ai-writing/SKILL.md) skill to the text that you write.

## 4. Check before you open the PR

- [ ] The title follows the repo's format, or `type(TICKET-KEY): subject` by default.
- [ ] The type is the first type in `references/pr-title-types.md` that applies, and the repo allows it.
- [ ] The scope matches the repo's ticket key format.
- [ ] The subject names the primary feature, or the shared area.
- [ ] The title has 90 characters or fewer.
- [ ] You asked the engineer if they want to write Context or Changes, unless they gave the text.
- [ ] The body follows the template and `references/pr-body.md`, and has only the sections with content.
- [ ] The `**Ticket:**` line matches the scope in the title.
- [ ] The body has no agent credit line.
