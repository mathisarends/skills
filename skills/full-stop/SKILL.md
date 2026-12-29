---
name: full-stop
description: >
  Take a change through implementation, Sol review, PR or MR creation and CI,
  then hand it back for manual merge. Use for "full stop" as a delivery request.
---

# Full stop

Leave the request open for the user to merge. Never merge, enable auto-merge
or join a merge queue. Check for existing automatic merges before work and
before pushing. If one is active, pause and flag it to the user.

## Prepare the change

1. Identify the target and work on a dedicated source branch. Preserve unrelated
   edits. Finish the smallest change that satisfies the request.
2. Verify the behavior directly. Reproduce the bug before and after when possible,
   run relevant repository checks and record any gaps.
3. Run [sol-loop](../sol-loop/SKILL.md) on the intended diff. Resolve material
   findings and verify the fixes before publishing.
4. Use [file-pr](../file-pr/SKILL.md) to open or update the PR or MR. If later
   fixes change behavior materially, repeat verification and review before pushing.

## Hand off

Run [babysit-pr](../babysit-pr/SKILL.md) until ready to merge. Recheck that
the request is still open and free of automatic merge actions. Report the URL,
head SHA, verification and review outcome. If only a required human approval
remains, identify it explicitly and hand back without claiming readiness.
