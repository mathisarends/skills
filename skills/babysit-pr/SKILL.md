---
name: babysit-pr
description: >
  Babysit a GitHub pull request or GitLab merge request through CI and review.
  Use when asked to watch a PR or MR, fix failures until ready to merge,
  follow it until merged, or babysit and merge it.
---

# Babysit a PR or MR

## Choose the finish line

- **“Babysit” or “until ready to merge”** — Report readiness and stop. Leave merging to the user.
- **“Until merged”** — Keep watching until someone or existing automation merges it. Do not initiate the merge.
- **“Babysit and merge”** — Merge when ready and confirm completion. Only merge or enable auto-merge if the user explicitly asks you to merge.

If the user asks for monitoring only, report failures without making changes or retrying jobs.

## Handle the current head

1. Identify the request, source branch, target and head SHA. Read existing checks and open review threads before waiting. On each event, refresh the request and discard stale results.
2. Inspect failed steps first (`gh run view --job <id> --log-failed` or `glab ci trace <job-id>`). Verify review findings against the code. Retry only the affected job once if evidence points to a transient failure.
3. Reproduce relevant failures locally when possible. Fix the cause, preserve test coverage and run the failing test followed by the affected suite. Never skip or weaken tests to get green. Push verified, in-scope fixes to the authorized source branch and reassess the new head.
4. Before reporting ready or merging, verify the latest head against the current target. Require a non-draft, conflict-free request, passing required checks, required approvals and no blocking feedback. Treat unknown status as pending. Respect branch protection and merge queues. Guard merges with `gh pr merge <number> --match-head-commit <sha>` or `glab mr merge <iid> --sha <sha>`.

## Wait efficiently

Use one watcher per request. In T3 Code, use `watch_pull_request` for supported requests and end the turn. Use `until: merged` when following through merge or waiting for reviews beyond CI. Reuse the watch on wake and call `unwatch_pull_request` before handoff.

Without a native watcher, use `gh pr checks <number> --watch --fail-fast --interval 30` for GitHub CI. On GitLab, track the MR pipeline with `glab ci get --merge-request <iid>`. Use `glab ci status --wait` only if it tracks that same pipeline. For remaining waits, recheck status with backoff and respect rate limits.

Stay quiet on unchanged status. Stop on merge, closure or a blocker requiring user action. Report the link, outcome, fixes and any remaining action.
