---
name: modernize
description: >
  Reassess and update an older GitHub PR or GitLab MR against its current target.
  Use when asked to modernize, rebase or bring an existing request up to date.
---

# Modernize a PR or MR

Fetch the source and actual target. Record the original remote head SHA and
merge base. Read the request, review threads and diff to identify its purpose.
Inspect target changes since divergence for replacements, changed assumptions
and overlapping work, even if Git reports no conflicts.

Choose a course before changing the branch.

- **Modernize** when the goal and approach still fit. Rebase onto the fetched
  target, preserving both the intended behavior and newer target constraints.
- **Rework** when the goal still matters but the implementation no longer fits.
  Describe the smallest redesign and proceed only if it is in scope.
- **Recommend closure** when the change is superseded. Cite the replacement
  and leave the request untouched.

Protect local work by using a clean checkout at the recorded head. Compare
the old and new series with `git range-diff <old-base>..<old-head> <target>..HEAD`,
inspect the resulting diff and run focused checks. For an authorized remote
update after a rebase, use
`git push --force-with-lease=refs/heads/<branch>:<old-head> <source-remote> HEAD:refs/heads/<branch>`.
If the lease fails, fetch and reassess the new commits.

Report the URL, decision, evidence, checks and push status. Modernizing alone
does not authorize changing the target, merging or closing the request.
