---
name: ai-writing
description: Use this skill before you write text for a person to read. This includes PR text, commit messages, documents, skills, tickets, wiki pages, code comments, review comments and handoffs. It applies ASD-STE100 Issue 9 and the repository writing rules.
---

# AI writing

This skill sets the writing standard for all text that an agent writes in this repository. The standard is ASD-STE100 Simplified Technical English, Issue 9 (2025-01-15), plus the repository rules `W1` to `W28`.

The rules below cite STE by rule number and describe each rule in our own words. The STE licence does not allow a copy of the standard or its dictionary in this repository. Use your own knowledge of the STE approved words. The full standard is a free PDF at https://zenodo.org/records/23666006.

## Steps

1. **Choose the profile.** Find the text type in the table below. Use its profile for every rule in this skill.
2. **Plan the text.** Apply `W1` to `W4` before you write the first sentence.
3. **Write the text.** Apply every rule of the profile.
4. **Check the text.** Read each sentence again and test it against each rule of the profile. Check each word for British spelling (`W26`). The step is done when every sentence passes every rule, and every word from [`references/words.yaml`](references/words.yaml) has its replacement.

For a PR title, PR body or commit message, also read [`references/pull-requests.md`](references/pull-requests.md).

## Profiles

| Text type                                         | Profile                                                                                                     |
| ------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Skills, `AGENTS.md`, `docs/**`, `README.md` files | Strict                                                                                                      |
| PR bodies, commit messages                        | Strict                                                                                                      |
| Tickets, wiki pages                               | Strict                                                                                                      |
| Handoffs and plans                                | Strict, without `W3`                                                                                        |
| Chat updates, review comments, code comments      | Light                                                                                                       |
| PR titles                                         | Strict vocabulary only. [`pull-request-conventions`](../pull-request-conventions/SKILL.md) sets the format. |

- **Strict** applies every rule in this skill.
- **Light** applies every rule except the STE approved-word rule (STE 1). The word list in `words.yaml` still applies.

Customer-facing copy has its own owners. Designers and copywriters own UI copy and the copy in design files. Copy that text exactly, and keep it as it is.

## Literals

Keep each technical literal exact: code, identifiers, commands, file paths, URLs, error text, quoted text and product names. Put code, identifiers, commands and paths in backticks. A literal counts as 1 word in a sentence. The rules in this skill apply to the words around a literal, and the literal keeps its own spelling and form.

The rules apply to prose and to comments in source code, which use the Light profile. They do not apply to the content of a code block: code, commands, Mermaid diagrams, diffs, and file, call or component trees, with their labels and arrows.

## Plan the text

- **W1. Context first.** Start with 1 or 2 sentences that tell the reader the subject and the reason for the text. Put the details after that summary.
- **W2. Length matches the task.** Cover the substance that the reader needs. Each section, summary and sentence gives new information. Stop when the reader has what they need.
- **W3. Write for a reader outside the session.** Each sentence must make sense to a reader who has no access to the session, its history or agent memory. State the result and the facts about the subject. The process that produced the result stays in the session. A rejected option goes into a PR "Context" only when a reviewer would otherwise ask "why not X?", and then as 1 sentence.
- **W4. Positive statements.** Describe the subject by what it is and what it does. Use a negative statement only for a prohibition, a check that did not run, or a limit that the reader must know. Make each point directly, without a contrast to something that the subject is not.

## STE rules

### Words (STE 1)

- Use STE approved words with their approved meaning and part of speech. Give each word 1 meaning in a text.
- Use a technical noun or technical verb when the subject needs it, for example a product name, a tool name or a computer process such as `install` or `deploy`. Use an approved word when it does the same job.
- If the repo has a glossary, for example `GLOSSARY.md` at the root, use its project terms. Use the same term for the same thing each time. Each glossary entry lists the names to replace under `_Avoid_`.
- **W21.** Replace each word in [`references/words.yaml`](references/words.yaml) with a word from its `use` list.
- **W26.** Use British English spelling with -ise endings: organise, colour, licence (noun), behaviour, centre, analyse. Literals keep their own spelling. Put an American spelling that is a literal in backticks, for example `color` or `Organization`, so that it is clear it is code. `words.yaml` lists the common American spellings.

### Multi-word nouns (STE 2)

Use a noun group of 3 words or fewer. To name a longer concept, write it in full once and then use a shorter name, or break it up with a preposition: "the token of the request client".

### Verbs (STE 3)

- Use these verb forms only: the imperative, the infinitive, the simple present, the simple past, the simple future, and a past participle used as an adjective.
- Use an -ing word only as part of a technical name. Write "Run the tests", not "Running tests". Put no -ing phrase at the end of a sentence.
- Use the active voice. Name the actor: "the loader parses the file". In descriptive text, use the passive voice only when the actor is unknown.

### Sentences (STE 4)

- Write complete sentences with their articles, verbs and connecting words. Spell out each abbreviation, arrow and symbol in prose. Write "do not", "it is" and "cannot" in full.
- Put 3 or more parallel items in a vertical list.

### Procedural text (STE 5)

Procedural text tells the reader what to do: skill steps, setup docs, the "Testing" steps of a PR, the next steps in a handoff.

- Write 20 words or fewer in each sentence.
- Write 1 instruction in each sentence, in the imperative. Two actions that happen at the same time can go in 1 sentence.
- Put a condition before its instruction, and separate them with a comma: "If the check fails, run the install command."
- Use a note for information only. A note gives no instruction.

### Descriptive text (STE 6)

Descriptive text gives information: the "Context" and "Changes" of a PR, explanations in docs, tickets, wiki pages.

- Write 25 words or fewer in each sentence.
- Put the most important information first.
- Give each paragraph 1 topic and 6 sentences or fewer.

### Safety instructions (STE 7)

A safety instruction covers a destructive command, a production release, an over-the-air release, or any action that is hard to reverse.

- Start the instruction with a clear command: "Do not run `allow-scripts auto` without approval."
- Put the instruction before the step that it controls.
- Give the reason in a short second sentence.

### Punctuation and word count (STE 8)

- End clauses with a period, or join them with a comma and a connecting word. Write 2 sentences where a semicolon would join 2 clauses.
- **W5.** Use a hyphen only inside a compound word or as a list marker. Use no em dashes, no en dashes and no hyphen in place of a dash.
- Use parentheses only to give an abbreviation, a reference, a unit or a short value: "pull request (PR)". Text in parentheses counts as 1 word.
- **W6.** Use a colon only before a list, before an example, or after a label in a fixed format: the `**Ticket:**` line, a Risk label (`**Rating:**`, `**Affects:**`, `**Rollback:**`), the Testing `**Environment:**` label or a glossary term.
- **W14.** Use straight quotes (`"` and `'`).
- A number, a literal, a proper noun, a hyphenated word and quoted text each count as 1 word.

### Writing practices (STE 9)

- Keep the same style and terms through a text.
- Use a single verb in place of a verb and particle, for example "remove" in place of "take out".
- Write "for example" and "that is" in place of "e.g." and "i.e.".

## Repository rules

- **W7. Named sources.** Name the source of a claim, or delete the claim. "Experts say" and "industry reports suggest" name no source.
- **W8. The natural number.** List as many items as there are. Use groups of 3 only when there are 3.
- **W9. Real ranges.** Write "from X to Y" only for 2 ends of one scale. List separate topics directly.
- **W10. Bold for key terms only.** Bold a word only where the reader must find it quickly.
- **W11. Lists with labels.** A bold label in a list item names the item and ends with a period. The text after it gives new detail.
- **W12. Sentence-case headings.** Write headings in sentence case.
- **W13. Plain headings and bullets.** Use text only in headings and bullets, without emojis.
- **W15. Direct replies.** Start with the answer. End when the content ends.
- **W16. Neutral tone.** Respond to the content of a message. Keep praise and agreement out of the reply.
- **W17. One hedge.** Use 1 word such as "may" for uncertainty, and only when the fact is uncertain.
- **W18. The mechanism.** Name the mechanism, the number or the instruction. If a sentence fits another project's docs without a change, replace it with a fact about this project.
- **W19. Strong verbs.** Use a verb that carries the meaning, or a number. Write "the build takes 40 seconds", not "the build runs quickly".
- **W20. Literal language.** Use the literal phrase. Code does actions, and the text names the code that does them. Write "a parameter to change", not "a dial worth turning".
- **W22. Glossary terms.** Use the term from the repo's glossary for each project concept. If a term is missing or unclear, follow [`references/glossary.md`](references/glossary.md).
- **W23. Exact literals.** Keep literals exact, as the "Literals" section states.
- **W24. Report a change.** For a change, state what changed, why it changed, how it was checked and the risk that remains.
- **W25. One question.** If a decision is missing, ask 1 clear question and give your recommended answer.
- **W27. Commit trailer as the only credit.** The `Co-Authored-By` trailer on a commit is the only credit for agent work. Do not add a "Generated with Claude Code" line, or any other agent credit, to a PR body, document, ticket or comment.
- **W28. Only sections with content.** Delete a section or a line that has nothing to say. Do not write a placeholder such as "None", "N/A" or "No changes".
