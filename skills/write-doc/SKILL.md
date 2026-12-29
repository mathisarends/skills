---
name: write-doc
description: >
  Write or revise technical documentation, guides, design decisions and
  specifications. Use when asked to document behavior, write a spec or make
  an explanation easier to understand and follow. Use write-readme for READMEs.
---

# Write for someone who was not in the conversation

Identify the reader and what they need to do, understand or decide. Use the
requested language or match the surrounding documentation. Open with the
reader's problem and the outcome they can expect.

## Give the reader a path

Choose the structure that fits the question. Skip sections that add no value.

- **Guide** — State prerequisites before the first step. Walk through one
  realistic example in order. Show what success looks like and how to recover
  from the most likely failure.
- **Explanation or decision** — Start with the behavior or decision. Explain
  the constraint that led to it, the trade-off and the effect on the reader.
  Link to the evidence for decisions that might otherwise seem arbitrary.
- **Spec** — Separate current behavior from the proposal. State the goal,
  scope and open questions. Make each requirement testable by naming the
  condition, action and observable result. Cover meaningful failure cases.

For example, replace “The system handles stale checks correctly” with
“If a contributor pushes commit B while tests for commit A are running,
the PR stays pending when A passes. It becomes ready only after B passes
and all required approvals are in place.”

## Edit for clarity and accuracy

- Use headings that answer real questions. Give each paragraph one point.
  Name who acts, use consistent terms and explain unfamiliar concepts on first use.
- Put examples next to the rule they illustrate. Introduce implementation
  details only when they help the reader predict behavior or make a decision.
- Verify current behavior against code, tests or observed output. Check links
  and run safe examples where possible. Label assumptions and missing evidence.
  Preserve the strength of requirements when simplifying existing text.

Read the draft once without relying on the chat. Can a new reader explain
what happens, why it happens and how to tell whether it worked? Fill any
gaps and cut repetition.
