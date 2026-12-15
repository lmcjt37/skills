---
name: run-checks
description: >-
  Use when the user asks to run CI checks locally: typecheck, tests, lint or
  format. Covers run-checks, ci checks, run ci, typecheck, lint.
---

# Run checks

Run the repo's CI checks locally, in order, and stop at the first failure.

## Step 0: Find the commands

Do not guess the commands. Take them from the repo, in this order:

1. The agent guide (`AGENTS.md`, `CLAUDE.md`) or `CONTRIBUTING.md`.
2. The CI workflow files, for example `.github/workflows/*.yml`. These show what CI really runs.
3. The scripts in `package.json`, `Makefile`, `justfile`, `pyproject.toml` or the equivalent.

Use the repo's package manager and wrappers, for example `yarn`, `pnpm`, `npm run`, `make` or `./gradlew`. If the repo documents a special install command, use it after a dependency change.

## Step 1: Find the changed files

```bash
git diff --name-only --diff-filter=d origin/<default branch>
```

Keep the source files that each stage below can check.

## Stage 1: Typecheck or compile

Run the repo's typecheck or compile command. Stop on failure.

## Stage 2: Targeted tests

Skip this stage if no source files changed.

Run the tests that cover the changed files, for example `jest --findRelatedTests <files>`, `vitest related <files>` or `pytest <test paths>`. Stop on failure.

## Stage 3: Lint and format

Skip this stage if no source files changed.

Run the linter and the format check on the changed files, with the repo's config. Run both. Stop on failure.

## Stage 4: Check again after the commit

A pre-commit hook can change files after Stage 3 passed, for example a formatter with `--write` or a linter with `--fix`. A fix can also hide the errors that it adds. So a clean Stage 3 and a clean commit do not prove that CI will pass.

1. After the commit, run the repo-wide lint and format checks exactly as CI runs them. Use the quiet or errors-only option if the repo has many warnings, so that one error is easy to see.
2. If a check fails, fix it and amend the commit.
3. If the hook changes the files again on the amend, amend with `--no-verify`. This is safe only because the content passed Stages 1 to 3.
4. Run the checks again. Repeat until they pass. Push only after they pass.
