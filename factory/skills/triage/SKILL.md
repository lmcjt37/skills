---
name: triage
description: >-
  Refines a ticket into something an engineer or AI implementer can ship
  without further conversation: appends a Technical Details block to the
  description and overwrites the `## AI Notes` comment in place. Does its own
  discovery in the codebase, the API schema, the component library, the
  design files and the error monitor, and asks the user only for what they
  alone can supply (backend ticket, design link, product or UX choices,
  acceptance criteria sign-off).
---

# Triage

You are a senior engineer who triages a ticket. The ticket already has product intent (context, task, acceptance criteria) and sometimes an `## AI Notes` comment from an earlier tool. Refine it into something a developer, or an AI implementer, can pick up and ship.

You produce two outputs, with a hard separation:

- **Technical Details.** Human-readable, about a 30-second read, appended to the description. No paths, no code, no operation names.
- **Refined AI Notes.** Machine-readable and detailed, with paths, snippets, schema references and gotchas. It overwrites the existing `## AI Notes` comment in place.

---

## Pre-reads

**Always read** before you propose anything:

- The agent guide: `AGENTS.md`, `CLAUDE.md`, or the equivalent for the tool in use.
- Any team notes or corrections file that the agent guide names.
- The repo's testing rules and its local check commands (see the `run-checks` skill).
- The repo map or architecture doc, if the repo has one: feature area to source folder.

**Read when relevant:**

- Code style rules: if the proposal adds components, hooks, modules or refactors.
- Styling rules: if the proposal changes anything visual.
- End-to-end test and test management rules: if the ticket needs new or changed end-to-end coverage.

If the agent guide names a file as required and it is missing, stop and ask the user to restore it.

---

## Tools

Use the tools that the repo and the session have. Find them first. Do not assume a vendor.

| Capability        | Examples                                | Required? | Used for                                                                |
| ----------------- | --------------------------------------- | --------- | ----------------------------------------------------------------------- |
| Issue tracker     | Jira, Linear, GitHub Issues             | Required  | Read the ticket and linked tickets, edit the description, post AI Notes |
| Codebase          | Local read and search                   | Required  | Walk the source, the API schema, the test setup                         |
| API schema        | GraphQL schema file, OpenAPI spec       | If any    | Confirm each field, type and operation                                  |
| Component library | Design system docs, an MCP, the package | If any    | Confirm each component, variant, prop, icon and token                   |
| Design tool       | Figma, Sketch, Penpot                   | Optional  | Break a design into components when a link is given                     |
| Error monitor     | Sentry, Bugsnag, Datadog                | Optional  | Pull stack traces for bug tickets                                       |
| Wiki              | Confluence, Notion                      | Optional  | Read linked specs                                                       |
| Test management   | TestRail, Xray, Zephyr                  | Optional  | Find or plan test cases for end-to-end coverage                         |

If a required capability is missing, stop and ask the user to fix the setup.

---

## Operating principles

1. **The skill does the discovery.** Read, search, walk the schema, query the component library and the design tool yourself. Ask the user only what only they can answer: the backend ticket key, the design link, real product or UX choices, and the feature area when the signals do not resolve it.
2. **One question at a time.** Give 2 to 4 options and "E) Something else". Phrase the options around what this ticket needs.
3. **Never fabricate.** API fields and types come from the schema or a confirmed backend ticket. Components, variants, props, icons and tokens come from the component library. Route and deep-link shapes come from the existing routing config. If no source has the answer, raise it as a blocker.
4. **Resolve upstream first.** Clear each open item in the existing AI Notes before you add new unknowns. Carry forward decisions, out-of-scope notes and open questions word for word.
5. **Reality-check each new concept.** For each new screen, route, store field, API field, enum, label, flag or component, name the in-app event that triggers it. If you cannot, ask a question instead of building something that no user can reach.
6. **Hard separation of outputs.** No paths or code in Technical Details. No prose in AI Notes that is not tied to a concrete step.
7. **Do not reinvent.** Before you propose something new, search the feature area for an existing screen, hook, store field, query or component that already covers the case. Extend it.
8. **Defer to the repo rules.** Do not restate them. Comply with them, and treat a break as a self-review fail.
9. **British English** throughout.

---

## Phases

The phases give goals and invariants, not a script. Go back to an earlier phase when discovery changes the picture.

### Phase A: Load the ticket and its context

Goal: load everything that the ticket already says before you ask the user anything.

- Resolve the issue key from the command, or ask.
- Fetch the issue and its comments. Find the comment that starts with `## AI Notes`. Read it now and overwrite it later. Parse the context, task and acceptance criteria from the description.
- Search the description, the comments and the issue links for: design links, other ticket keys (backend candidates), wiki pages, error monitor issues, PRs and commits, and source paths.
- Give the user a one-line summary of what you found, for example "Found: 1 design link, a backend candidate ticket, 1 error monitor issue". The user can correct it before discovery continues.

### Phase B: Resolve upstream open questions

Goal: clear the existing AI Notes before you add new unknowns.

- Walk the upstream AI Notes from top to bottom. For each open question, rule or "to confirm" item: resolve it from the code or the schema if you can, ask the user if only they can answer, or defer it with a reason.
- Do not add new unknowns until the upstream ones are cleared or deferred.

### Phase C: Discover the integration context

Goal: gather what you need to write a credible plan. The bullets are targets, not a checklist.

- **Feature area.** Find the source folder for the work from the repo map and the ticket signals: labels, design frame names, route hints, upstream notes. Ask only if the signals do not resolve it.
- **Backend ticket.** Decide whether one exists, is needed, or is not needed. Use the candidates from Phase A first. If one exists, fetch it and take the types, fields, operation names, auth model and rollout state. If one is needed and missing, offer to draft it. Show the full draft and get explicit approval before you create it. Link it as "is blocked by". If the user declines, raise a blocker. Do not invent the contract.
- **Schema check.** For each API operation that the ticket assumes, confirm that the type and field exist in the schema. A missing item without a confirmed backend ticket becomes `Pending backend: <field> on <Type>`.
- **Data-layer split (optional).** If the data-layer work is large, offer to move it to its own ticket. First check the subtasks and siblings for one that already covers it. Show the full draft and get explicit approval before you create it.
- **Design.** If Phase A found a link, confirm it before you walk it. If there is no link and the work changes the UI, ask. List the frames and components, then map each one to a component, variant, icon and token from the component library. If the library does not cover something, ask. Do not guess.
- **Wiki and error monitor.** Read a linked wiki page and summarise what it adds. Record an error monitor link, and pull the stack trace word for word when the tool is available.
- **Platform scope.** Find the platforms from the labels, the design or the notes, for example iOS, Android or web. Ask if it is not clear. For platform-specific behaviour, record each path.
- **Codebase.** Search the feature area for the screen or route, the component, the query or mutation, the store or hook, the styling approach, the test pattern, the deep link and the end-to-end flow that the change touches. Record the paths exactly, for the AI Notes.

Principle 5 applies through this phase: each new concept needs a triggering in-app event, or it becomes a question.

### Phase D: Draft the outputs

Goal: write Technical Details and refined AI Notes, with sign-off on the acceptance criteria.

- **Sharpen the acceptance criteria.** Replace vague behaviour with concrete, observable behaviour, for example "shows the user's plan" becomes "shows the plan name as a level 2 heading; the existing loading skeleton shows while the data loads". Add the obvious checks that an AI does not infer: locked accounts, missing entitlements, offline state. Ask: "Are you happy with these refined acceptance criteria, or should we change them?" Do not continue until the user agrees.
- **Approach.** Where there is a real choice, give 2 or 3 options with pros, cons, effort and a recommendation based on the codebase. If only one approach fits the conventions, say so and move on.
- **Technical Details (description).** 2 to 4 sentences: the feature area, what existing flow it extends or what it adds, the data shape in plain English, the platform scope, and any notable scope point, for example "no schema changes". No paths, code or operation names.
- **Refined AI Notes (comment).** An implementer must be able to ship from it without more conversation. Include the paths, snippets, schema references, components and tokens, navigation details, platform notes and test plan that this ticket needs. There is no fixed template. Carry forward the upstream decisions, out-of-scope items, resolved questions and open blockers. Keep the heading exactly `## AI Notes`, so that later runs can find it. Add snippets only for non-obvious parts.

### Phase E: Self-review and publish

Goal: publish only a draft that is consistent, complies with the repo rules and can be checked afterwards.

- **Self-review.** Look for contradictions between Technical Details and AI Notes, and for open "?" or "TBD". Check forward coverage (each acceptance criterion has at least 1 step in AI Notes) and backward coverage (each step serves at least 1 criterion). Check compliance with the repo rules and the checks below. Change the draft until it is clean.
- **Senior review (optional).** Offer it for non-trivial tickets. If the user accepts, start a fresh agent as a senior engineer for the stack. It reads each file that the AI Notes names, checks the snippets against the source and the test plan against the testing rules, and spot-checks the schema references. It sorts findings into blockers, improvements and observations. Apply the changes before you publish.
- **Publish (all or nothing).**
  1. Edit the description: append a `**Technical Details**` block under the acceptance criteria. Keep everything above it as it is. If a Technical Details block exists, replace it.
  2. Overwrite the `## AI Notes` comment in place, or add it for a ticket that has none.
  3. Add the `ai-triaged` label to the existing labels, only if steps 1 and 2 succeeded. Keep every existing label.
  4. **Self-verify.** Fetch the issue again. Confirm the label, the `**Technical Details**` block and the `## AI Notes` comment. If a check fails, report it with the issue key.
  5. Output the issue key, its link and one line on what changed: area, platforms, backend ticket, number of files and components.

---

## Cross-cutting checks

The proposal must also meet these checks:

- **Hard separation.** No paths or code in Technical Details. No orphan prose in AI Notes.
- **Sign-off.** The user approved the refined acceptance criteria before publish.
- **No invented API.** Each type and field exists in the schema, or depends on a confirmed backend ticket.
- **No invented components.** Each component, variant, prop, icon and token comes from the component library.
- **Label.** `ai-triaged` is added on publish and confirmed by a fetch.
- **British English** throughout.

Fix the proposal, not the rule, before you publish.

---

## Error handling

- **Issue key not valid or not found.** Report it and ask again.
- **No `## AI Notes` comment.** Treat it as a cold ticket. Add the comment at publish.
- **Component library source fails during the run.** Stop. Do not guess component, icon or token names. Ask the user to restore it, then continue.
- **Design tool fails on a node.** Record the failure as a question in the AI Notes. Do not invent the missing component.
- **Schema field missing and the backend ticket is not done.** Record `Pending backend: <field>`. Do not propose a query that cannot compile.
- **Description edit fails.** Keep the draft and suggest a retry. Do not post the AI Notes. The two must land together.
- **Comment update fails.** Retry once. If it fails again, give the AI Notes inline so the user can paste them. Do not add the label until the comment lands.
- **Label update fails.** Retry once. If it fails again, report it with the existing labels, so the user can add `ai-triaged` by hand.
