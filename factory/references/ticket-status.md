# Ticket status

The Engineering Manager moves the ticket in the issue tracker at each event below. Workflows differ between trackers and teams, so each event has a list of status names to try. A status change is an outward action: list it at the gate before the station that makes it.

## Map

| Event                                                    | Try these statuses, in order                                    |
| -------------------------------------------------------- | ----------------------------------------------------------------- |
| Refinement starts                                        | Selected for Refinement, Refinement, Triage, To do                |
| Refinement waits on a product or design answer           | Needs Product Input, Needs Info, Waiting, Blocked                 |
| Refinement stops: a blocking dependency is not done      | Blocked, On hold                                                  |
| Refinement passes                                        | Ready For Development, Ready, Todo, Selected for Development      |
| Build starts, or the work comes back to Build            | In progress, Doing, Started                                       |
| Build waits on an engineering answer from another person | Need Engineering Input, Waiting, Blocked                          |
| Verification starts                                      | Testing, QA, In QA, In Testing                                    |
| Review starts                                            | Review, In Review, Code Review                                    |
| Finish (the PR is ready for the human)                   | Review, In Review, Code Review                                    |
| Loop guard or another stop, after Build started          | Keep the current status                                           |

- **Done** is never set by the factory. The human sets it after the merge or the release.
- Intake does not move the ticket.

## How to move the ticket

1. List the transitions or the statuses that the issue can move to.
2. Try each name in the list, in order, case-insensitive. Use the first one that matches.
3. If the ticket is already in the target status, do nothing.
4. If no name matches, do not guess. If the run log already has a status decision for this event, use it. Tell the human the available statuses and ask which to use. Write the answer in the run log decisions, and use it for the rest of the run.
5. Record each move in the run log station entry: `Ticket: <from> → <to>`.

## Comments

Add a ticket comment only at these events, 2–3 sentences or bullets:

- Refinement changed the ticket: what changed.
- Build opened the PR: what changed and the PR link.
- A stop: why, and what the human must do.
- Finish: the PR link, the cycle count and what is left for the human.
