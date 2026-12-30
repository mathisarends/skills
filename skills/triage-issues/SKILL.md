---
name: triage-issues
description: >
  Decide which open issues are worth doing, which overlap and how to cut
  them into PRs. Use when asked to triage, sort, bundle or prioritize issues
  or to review a backlog.
---

# Triage issues

Triage is read-only. Change issues only after the user approves.

1. **Learn the philosophy.** Read the vision, agent instructions and
   recently declined issues. If nothing is written down, say so and
   label your view of the direction as an assumption.
2. **Check each issue.** Read comments and linked PRs. Confirm that the
   problem still exists in the current code.
3. **Decide whether to do it.** Weigh evidence of real need, fit with the
   philosophy, lasting cost and simpler alternatives, including doing
   nothing. Choose do, decline, needs info or already solved.
4. **Find relationships.** Separate duplicates, shared root causes,
   dependencies and conflicts. Similar wording alone is not overlap.
5. **Cut the PRs.** Bundle issues that share a cause or need the same
   decision and review. Split when one part could be reverted or debated
   alone. Keep breaking changes separate. Order by dependency, then value.

## Report

Lead with the recommendation and the decisions the user must make.

| PR | Issues | Why together | Size | Order |
| --- | --- | --- | --- | --- |

List every remaining issue with its verdict and a one-sentence reason that
cites the philosophy, a past decision or the code.

After approval, comment, label, link or close as agreed. Explain a
declined issue kindly and specifically. Start implementation only on request.
