---
name: file-pr
description: >
  Open a GitHub pull request or GitLab merge request for the current change.
  Use when asked to file, create or open a PR or MR.
---

# File a PR or MR

1. Confirm the source repository, branch and actual target. Fetch the target
   and inspect the complete change from the merge base, including pending files.
   Check for an existing request with the same source and target before filing.
2. Follow the repository's template and title conventions. Lead with the problem
   and the effect of the fix. Include a short verification section with observed
   results and gaps. Check the diff and description for secrets or private data
   before publishing either.
3. Run relevant checks and update the verification section. Commit only intended
   changes and push the source branch. Reuse a matching open request and preserve
   user-written text. After a timeout, check the host before retrying.
4. Open for review unless a draft was requested or the work is incomplete.
   Prefer the host integration, otherwise use `gh pr create` or `glab mr create`
   with explicit source and target. Verify the remote head and return the URL.

Continue with [babysit-pr](../babysit-pr/SKILL.md) only when requested by the
user or the calling workflow. Filing alone grants no merge permission.
