# PR title types

The type tells what the change does to users of a released version. Release and metrics tools often read it, so a wrong type gives a wrong result.

Use the first type in this list that applies.

| Type       | Use when                                                                                                                                     | Examples                                                               |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `revert`   | The PR reverts an earlier PR. Quote the title of that PR.                                                                                    | `revert(PROJ-123): "feat(PROJ-100): add the card freeze screen (#10)"` |
| `fix`      | The PR corrects a defect in a released version.                                                                                              | A crash, a wrong amount, a broken journey in production                |
| `feat`     | The PR adds or changes behaviour that users see. This includes a fix to work that is not released yet, or that is behind a flag that is off. | A new screen, a copy change, a defect in a screen behind a flag        |
| `perf`     | The PR makes the product faster or smaller, with no visible change.                                                                          | Start time, bundle size, list render time                              |
| `refactor` | The PR changes the code structure, with no change to behaviour.                                                                              | A rename, an extracted hook, removal of a released feature flag        |
| `test`     | The PR changes only tests.                                                                                                                   | Unit tests, integration tests, end-to-end flows, a flaky test          |
| `ci`       | The PR changes only pipelines and workflows.                                                                                                 | CI workflows, the PR title check, release workflows                    |
| `build`    | The PR changes build tools or dependencies.                                                                                                  | Bundler or compiler config, native build files, package updates        |
| `docs`     | The PR changes only documentation or agent files.                                                                                            | `README.md`, `AGENTS.md`, skills                                       |
| `chore`    | No other type applies.                                                                                                                       | Repository housekeeping                                                |

## Rules

1. Use `fix` only for a defect in a released version. A released version is a version that users have, from a store, a deploy or an over-the-air update.
2. Use `feat` for a defect in unreleased work. Work is unreleased when it is only on the default branch, or behind a flag that is off in production.
3. Use `test` for each change to end-to-end flows. This includes a correction to a flow that fails.
4. Use `ci` for a broken pipeline.
5. Use `revert` for a revert, and quote the title of the reverted PR.
6. Do not use a `hotfix` type. A hotfix is a cherry-pick to a release branch, and it keeps the type of the original PR.

If you cannot tell that a defect is in a released version, ask the engineer.
