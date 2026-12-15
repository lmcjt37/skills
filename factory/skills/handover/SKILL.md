---
name: handover
description: >-
  Produce a structured session handover. Use at the end of a long task, when switching
  tools, or when asked for a summary to continue work in the next session.
---

# Handover

Produce a **structured handover** that the user can paste into the next session in any tool. If they ask for a file, save it as `HANDOVER-<short-topic>-<YYYY-MM-DD>.md` in the repo root.

## Output structure

Use clear Markdown headings and short bullets.

1. **Objective.** What the work tries to achieve.
2. **Done.** Completed work.
3. **Decisions.** Key technical or product decisions.
4. **Current state.** What works, what is partial, and the branch name if relevant.
5. **Files touched.** Important paths. Group them by feature if the list is long.
6. **Open items.** Next steps, blockers and questions for the team.
7. **Resume prompt.** One paragraph that the user can paste to continue: the context, and "continue by doing X".

## Rules

- Do not include secrets, tokens or personal data.
- Prefer file paths and behaviour over large code blocks.
- Use the same sections in every tool.
