# Glossary instructions

Some repos keep a glossary of project terms, for example `GLOSSARY.md` at the root. It lists product names, brand names, environment names, and words with a special meaning in the repo. These terms are the technical nouns and technical verbs that STE 1 expects each organisation to define. Use the glossary term for each concept.

If the repo has no glossary, use the terms that the code, the docs and the tickets already use, and use each term the same way each time.

## When to change the glossary

Add or change a term when one of these occurs:

- A term caused confusion in a review, a ticket or a handoff.
- A new product, feature or environment gets a name.
- 2 or more names are in use for the same thing.

General programming concepts, for example "component" or "API", stay out of the glossary.

## How to change the glossary

1. Add the term to the shared section of the glossary, or to the section of its feature.
2. Open a PR with the change. A PR that changes only the glossary needs no ticket scope, for example `docs: add the release train term to the glossary`.
3. Ask the code owners to review. If the term belongs to a feature, also ask the team that owns that feature.

## Format

Each entry has this format.

```md
## Releases

**Over-the-air release**:
An over-the-air release updates the JavaScript bundle of a released app version without an app store release.
_Avoid_: OTA update, hot push
```

- Put each term under the heading of its section: a shared section, or the name of the feature or topic.
- Write the term in bold, followed by a colon.
- Write a definition of 1 or 2 sentences that says what the term is. Apply the Strict profile of the `ai-writing` skill.
- Under `_Avoid_`, list the other names in use for the same thing. Omit the line when there are none.
