# Agentic Skills 🦾

Home to my personal collection of agentic skills that were written to solve specific needs.

---

## Journal 📝

Maintains a per-project engineering journal (journal.md) plus structured decision, observation, and session records.

```
npx skills@latest add lmcjt37/skills/journal
```

*Slash commands*

- `/journal`
- `/observation <comment>`

## Dev Plan 🛫

Maintains a per-project engineering plan (plan.md) plus a structured decision log for tickets, docs, or local tasks.

```
npx skills@latest add lmcjt37/skills/dev-plan
```

*Slash commands*

- `/dev-plan <task reference>`
- `/dev-plan`

## Summarise 🎬

Summarises the current state of the project based on the journal and plan, extracting key decisions, observations, and progress.

```
npx skills@latest add lmcjt37/skills/summarise
```

*Slash commands*

- `/summarise`

## Revert 🔄

Revert a previously merged pull request by creating a fresh branch from the target base branch.

```
npx skills@latest add lmcjt37/skills/revert
```

*Slash commands*

- `/revert <pull request link>`

## Map Architecture 🗺️

Maps a project or domain by tracing screens, interfaces, functions, callsites, branches, and data flow into Mermaid-based architecture notes.

```
npx skills@latest add lmcjt37/skills/map-architecture
```

*Slash commands*

- `/map-architecture <domain>`

## Cosmograph 🪐

Walks a codebase and produces a render-ready Cosmograph architecture dataset.

```
npx skills@latest add lmcjt37/skills/cosmograph
```

*Slash commands*

- `/cosmograph`

## Factory 🏭

Runs one ticket through a software factory: Intake, Refinement, Build, Verification and Review. Each station has its own persona, and the human approves each move to the next station.

```
npx skills@latest add lmcjt37/skills/factory
```

*Slash commands*

- `/factory <ticket key or link>`
- `/factory <ticket key or link> --from <station>`

*Flow*

Solid boxes run in the main thread. Dashed boxes are subagents. Ticket statuses are in brackets.

```mermaid
flowchart TD
    Start(["/factory #lt;ticket#gt; [--from station]"]) --> EM

    subgraph Main["Main thread"]
        EM["Engineering Manager<br/>owns gates, routing, ticket status,<br/>CI wait, loop guard and run log"]
        Intake["Station 0: Intake<br/>Engineering Manager<br/>resume check, worktree and branch"]
        Refine["Station 1: Refinement<br/>Technical Product Manager<br/>uses triage skill<br/>[Selected for Refinement → Ready For Development]"]
        Build["Station 2: Build<br/>Principal Engineer<br/>before evidence → code → checks →<br/>after evidence → draft PR<br/>[In progress]"]
    end

    subgraph Subs["Subagents"]
        Verify["Station 3: Verification<br/>Staff QA Engineer<br/>tests, CI, PR threads, sync evidence<br/>[Testing]"]
        Review["Station 4: Review<br/>Code Reviewer, fresh context<br/>diff only, one PR review of 🏭 comments<br/>[Review]"]
    end

    EM --> Busy{"Run log exists, or<br/>current worktree busy?"}
    Busy -- yes --> Intake
    Busy -- no --> Refine
    Intake --> G0{"Gate: approve?"}
    G0 -- yes --> Refine

    Refine --> Ctx{"Enough context?"}
    Ctx -- "no, after questions" --> Stop
    Ctx -- yes --> G1{"Gate: approve?"}
    G1 -- yes --> Build

    Build --> G2{"Gate: approve?"}
    G2 -- yes --> CI["Engineering Manager<br/>waits for CI"]
    CI --> Verify

    Verify --> VOK{"CI passes, threads resolved,<br/>branch up to date?"}
    VOK -- "no: code issues" --> Loop
    VOK -- "waiting on CI" --> CI
    VOK -- yes --> G3{"Gate: approve?"}
    G3 -- yes --> Review

    Review --> ROK{"Clean review?"}
    ROK -- "no: findings" --> Loop
    ROK -- yes --> FOK{"CI passes, threads resolved,<br/>branch up to date?"}
    FOK -- "no: back to Verification" --> CI
    FOK -- yes --> G4{"Gate: approve?"}
    G4 -- yes --> Finish

    Loop{"Loop guard:<br/>fewer than 3 returns to Build?"}
    Loop -- yes --> Build
    Loop -- no --> Ask{"Human: continue?"}
    Ask -- "yes: 3 more cycles" --> Build
    Ask -- no --> Stop

    G0 & G1 & G2 & G3 & G4 -- no --> Stop
    Stop(["Handover<br/>run log + resume command"])
    Finish(["Finish<br/>PR marked ready, ticket in Review<br/>human merges"])

    classDef sub stroke-dasharray: 5 5
    class Verify,Review sub
```

---

## References

- [https://skills.sh/](https://skills.sh/)
- [https://github.com/vercel-labs/skills](https://github.com/vercel-labs/skills)
- [https://cosmograph.app/](https://cosmograph.app/)