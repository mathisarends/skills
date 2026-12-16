---
name: first-principles
description: >
  Reason from verified fundamentals instead of convention or analogy to solve
  a problem or make a design decision. Use when asked to think from first
  principles, challenge assumptions or rethink an established approach.
---

# First principles

State the problem as the outcome the user needs, not as the solution they
proposed. Name how success is measured and which limits are fixed. For example,
"make the build cache faster" might really mean "a PR gets CI feedback within
five minutes".

## Separate facts from assumptions

List what the current or proposed approach takes for granted and sort each item.

- **Fact** — Verified by code, measurement, documentation or a physical limit.
  Cite the evidence.
- **Constraint** — Set by a person, contract or policy. Name the owner,
  because it may be negotiable.
- **Assumption** — Inherited from habit, analogy or what others do. Treat it
  as removable until shown otherwise.

Verify the assumptions that carry the most weight. Measure where it is cheap
instead of estimating. Ask the user only about constraints you cannot check.

## Rebuild from the facts

1. Describe the simplest solution that satisfies only the facts and constraints.
   Derive costs and limits from the components, not from existing totals.
2. Compare it with the current approach. Each gap points to an assumption.
   Keep the assumption only if it earns its cost.
3. Sketch at most three options, including the conventional one. For each,
   state the assumption it drops, the expected gain, the main risk and the
   cheapest way to test it.

Recommend the conventional approach when the reasoning confirms it. The goal
is a sound decision, not a novel one.

## Report

Lead with the recommendation and the facts that decide it. Follow with the
sorted list, the options and the next experiment. Label unverified claims.
