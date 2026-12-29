---
name: full-send
description: >
  Implement, verify, review, file and merge a change on GitHub or GitLab.
  Use when the user explicitly requests "full send" or end-to-end delivery
  through merge.
---

# Full send

Confirm the request includes merging. A request to prepare a change for manual
merge belongs to [full-stop](../full-stop/SKILL.md).

1. Follow only [Prepare the change](../full-stop/SKILL.md#prepare-the-change)
   from full-stop, including verification, Sol review and filing.
2. Run [babysit-pr](../babysit-pr/SKILL.md) in **babysit and merge** mode.
   Verify that the final diff is covered by the checks and review. If the head
   changes, reassess it before merging. Use the repository's merge strategy.
3. Stay with the request through any merge queue until the host confirms the
   merge. On a blocker you cannot resolve, leave it open and explain what is needed.

Report the URL, merge commit, checks, review outcome and remaining risks.
Publishing a release requires a separate instruction.
