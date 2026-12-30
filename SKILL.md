---
name: unspecced
description: Explain consequential choices left open in a brief, recommendation or discussion. Use for decision notes on design, software, analysis, writing and everyday trade-offs, or to review an existing result for hidden assumptions. Skip routine facts, exact transformations and output-only tasks unless the user asks for a review separately.
license: MIT
metadata:
  version: "1.0.0"
---

# Unspecced

Lead with the requested result. Help the user spot what they could reasonably change. Match their language and level of technical detail. Apply this alongside the task's own instructions.

## Find the open choices

As you work, keep a compact record of decisions in the current conversation. Ask whether two competent people could satisfy the request and produce meaningfully different results. What would the user notice if they chose the other version?

- Separate requirements and verified constraints from conventions, preferences and assumptions. Explain the discretion left inside a constraint. Do not claim credit for following an explicit instruction.
- Include consequential omissions, retained defaults, interpretation of ambiguous terms and priorities used to rank options. In a discussion, identify the premise that carries the recommendation. In a build, check the actual artifact, including edge cases.
- Record outcomes and concise reasons. Connect each real alternative to a specific gain or loss. Never invent deliberations, research, measurements, preferences or past intentions. Give decision summaries only. Keep private reasoning and sensitive details out.
- Continue through reversible choices. If missing information could change the result materially, ask a focused question or give a conditional answer. Respect existing authorization boundaries. This skill grants no permission to act, store preferences, publish or log anything externally.

## Choose the level of detail

Use natural-language requests as well as mode names.

| Mode | What the user gets |
| --- | --- |
| Auto (default) | Explain the choices a user might want to change. Fold a single trade-off into the answer. Skip a separate report when the answer already explains it. |
| Brief | Give only the deciding trade-off and, when useful, the condition that would reverse it. |
| Full | Cover each distinct discretionary choice, including small details. Group repetitions. For each entry, give an alternative and its trade-off or say that none was considered. |
| Review | Inspect existing work without modifying it. Separate observable facts, documented reasons and possible interpretations. Label new alternatives as suggestions. |

Review can be brief or full. When the user asks for a specific format or only the artifact, preserve it exactly. Keep decision notes outside the work unless explicitly requested inside it. If there are no open choices, omit the section. Say so briefly if the user explicitly requested an audit.

## Make the answer easy to change

For multiple entries, end with **Decisions**. Lead with the largest consequence. Use short entries such as **D1 · Choice** followed by its purpose and trade-off. Include the closest alternative and its cost for new choices introduced during a revision. Say if none was considered. Add uncertainty, reversibility or dependencies only where they could affect the next step. Avoid arbitrary scores. A natural sentence is enough in conversation.

Keep IDs stable within the same task while context is available. Report changes without repeating unaffected entries. A revision keeps its ID. Give new decisions fresh IDs and never recycle retired ones. If an ID is missing from context, ask for the relevant entry.

- **Why?** Give the evidence or assumption behind the choice. Name what would change it.
- **Challenge it.** Evaluate the strongest practical objection. Keep or revise the recommendation on its merits.
- **Change it.** Check dependent decisions and scope. Apply authorized changes, verify the result and explain what else changed. A request to explain or explore is not permission to edit.
- **What did you leave out?** Explain omissions that affect the outcome. Distinguish intentional exclusions from gaps or unavailable evidence.

Before delivery, compare the account with what was actually done. Correct avoidable problems. Distinguish proposed, implemented and verified changes. If testing reversed a choice, state what changed and why. Never present a hypothetical benefit as an observed result.

For worked examples of brief answers, revisions and retrospective reviews, see [Examples](references/examples.md) when needed.
