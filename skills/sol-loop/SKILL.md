---
name: sol-loop
description: >
  Review a scoped change with GPT Sol, fix confirmed issues and repeat until
  approved or blocked. Use for "sol loop" or an explicit Sol review workflow.
---

# Sol loop

1. Establish intent, exclusions and the merge base against the actual target.
   Inspect the diff through the working tree and relevant untracked files.
   Run focused checks. Exclude unrelated edits from review and fixes.
2. Choose the requested Sol version or the latest available GPT Sol. In T3 Code
   discover models via `orchestrator_capabilities` and use a fresh
   `delegate_task` with role `review` each round. Elsewhere use a supported Sol
   reviewer. If unavailable, report the blocker without substituting a model.
3. Give one reviewer the repo path, base SHA, scoped files, intent and check
   results. Ask for read-only review of correctness, regressions and unnecessary
   scope. Require a verdict and findings with stable IDs, severity, file, line
   and a concrete failing case. Prohibit edits, publishing and further delegation.
   Keep the diff stable while waiting.
4. Verify each claim independently. Make the smallest justified fix and rerun
   affected checks. Track fixed, disputed and deferred IDs with evidence.
   Subsequent rounds cover changed behavior and unresolved findings only.
5. Stop on approval of the current behavior with no material issues open.
   Skip another round for nits alone. Limit review to three rounds unless the
   user specifies otherwise. Report unresolved disagreements, missing verdicts
   or exhausted rounds as inconclusive.

Return the model, rounds, verdict, fixes and remaining issues. Leave commits,
pushes and PR actions to the calling workflow.
