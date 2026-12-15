# PR body format

This file sets the default structure of a PR body. If the repo has a PR template, use its sections and apply this file to their content. The [`ai-writing`](../../ai-writing/SKILL.md) skill sets the writing style.

## Before you write

Ask the engineer 1 question: "Do you want to write the Context or the Changes yourself? Paste your text, or reply 'no' and I will write them."

- Do not ask if the engineer already gave this text, for example in the request to open the PR.
- Do not ask if no person can reply, for example in CI. Write both sections.
- Use the engineer's text exactly as written. The `ai-writing` rules and the word limit apply only to the text that the agent writes.
- If the engineer's Changes text has no visual, do not add one.

## Structure

Context and Changes always appear. The other parts appear only when they have content (`W28`).

```markdown
**Ticket:** [TICKET-KEY](<issue tracker link>)

## Context

## Changes

## Testing

## Risk
```

| Part    | When it appears                                                                      |
| ------- | ------------------------------------------------------------------------------------ |
| Ticket  | Only when the title has a ticket scope.                                              |
| Context | Always.                                                                              |
| Changes | Always.                                                                              |
| Testing | Only when a reviewer can test something by hand.                                     |
| Risk    | Only when an item from the risk list applies, or the rollback is more than a revert. |

## Word limit

The prose that the agent writes in Context and Changes has a limit of 150 words in total.

These do not count: code blocks, tables, links, file names and the engineer's own text.

If 150 words are not enough, ask the engineer 1 question: "The Context and Changes need more than 150 words. Do you want to split this PR?" If the engineer keeps 1 PR, tell them the word count when you show the draft.

## Ticket

Start the body with 1 line: `**Ticket:**` and the ticket key from the title scope, linked to the issue tracker. Remove the line when the title has no ticket scope.

## Context

State why the change is needed, in 1 or 2 sentences. Give only the facts that a reviewer needs to judge the change.

## Changes

Write 1 to 5 bullets. Each bullet says what changes for a user, an engineer or another team, in plain words. The diff shows the code, so the bullets do not repeat file names or code.

```markdown
- The policy change receipt shows the price and each fee on its own line.
- A user who leaves questions unanswered returns to those questions.
```

Use a diagram or pseudo-code only when it is clearer than bullets, for example a flow between the client, an API and a push notification. Use a `mermaid` code block for a diagram, with a caption of 1 sentence above it. Do not put a diff in the body.

## Testing

Tell a reviewer how to test the change by hand. CI shows the automated checks, and the diff shows new tests, so this section repeats neither.

```markdown
**Environment:** staging on an iOS simulator (`<run command>`)

1. Log in with a test user.
2. Open the income screen.
3. Change the income and tap "Save".
4. Make sure that the account screen shows the new income.
```

- **Environment.** Give the environment and the platform. Add the command or the build that the reviewer needs.
- **Steps.** Write numbered steps that a reviewer can follow. Each step is 1 instruction of 20 words or fewer (STE 5). Give the exact screen, button text, link or value to check.
- **Flags.** If the change is behind a feature flag, name the flag and its value in a step.

For a visual change, add a screenshot table under the steps, with 1 row for each platform or state that changes:

```markdown
|         | Before         | After         |
| ------- | -------------- | ------------- |
| iOS     | ![before](url) | ![after](url) |
| Android | ![before](url) | ![after](url) |
```

### Attach images and videos (GitHub)

Use the `--attach` flag of the GitHub CLI to upload an image or a video. Do not commit the file to the repository. On another code host, use its upload method.

1. In the body, reference the local path, for example `![before](./ios-before.png)`.
2. Pass the same path: `gh pr edit N --body-file body.md --attach ./ios-before.png`.
3. Run the command from the directory that the relative path is relative to.
4. Read the body back with `gh pr view N --json body --jq .body`. Make sure that the URLs start with `github.com/user-attachments`.

- **Commands.** `gh pr create`, `gh pr edit` and `gh pr comment` accept `--attach`. Repeat the flag for each file.
- **Limits.** One command takes 50 files. The same file cannot appear twice. The upload needs push access to the repository.
- **Unreferenced files.** The CLI adds an attached file that the body does not reference to the end of the body.
- **Image syntax.** Use only `![alt](PATH)`. The CLI does not upload `<img src>` paths.
- **Videos.** A video has no alt text. Put a video reference alone in its paragraph as `![](PATH)`.

## Risk

Add this section only when an item from the risk list applies, or when the rollback is more than a revert of the PR. Remove the section when there is no risk.

Write the section as labelled lines, with a blank line between each label, so that each label shows on its own line. Each line states a fact. The section gives no instruction to the reviewer.

```markdown
**Rating:** Low

**Affects:** the `promo-carousel` feature flag

**Rollback:** a revert of this PR.
```

- **Rating.** Low, Medium, High or Critical, from the table below.
- **Affects.** Each item from the risk list that the release changes.
- **Rollback.** For Low, write "a revert of this PR.". For the other ratings, write numbered steps in the order that they must happen.
- **Related PRs.** If the PR depends on another PR, or another PR depends on it, state in the Rollback line whether the other PR also needs a revert.

| Rating       | Rollback                                                                                                                                    |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------- |
| **Low**      | A revert of the PR, released the normal way.                                                                                                |
| **Medium**   | A revert, plus steps that 1 engineer can do in any order. For example, turn off a feature flag.                                             |
| **High**     | A new store release, steps in a fixed order, or a change that a revert does not undo. For example, a native change or a changed public URL. |
| **Critical** | Recovery needs a repair of user data. For example, a change that removes data that the product stores.                                      |

The risk list:

- Native or platform changes that an over-the-air update cannot carry, for example native code, dependencies with native parts, and native config. The rating is at least High.
- API operations that need a backend change to be live first.
- Feature flags: each flag that the PR adds, removes or reads in a new way.
- Public URLs, deep link paths and route names that emails, push notifications or other sites use.
- Data that the product stores on the device or in a database, including migrations.
- Push notification handling.
- Analytics events: each event or parameter that the PR adds, renames or removes. A rename of an event that a dashboard uses is at least Medium, because a revert does not restore the lost data.

A Medium example:

```markdown
**Rating:** Medium

**Affects:** the `promo-carousel` feature flag, the analytics events of the carousel

**Rollback:**

1. Turn off `promo-carousel`.
2. Revert this PR.
```

A High example:

```markdown
**Rating:** High

**Affects:** a dependency with native code

**Rollback:**

1. Revert this PR on the default branch.
2. Cut a new release.
3. Send the new release to the app stores.
```
