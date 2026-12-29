---
name: show-me-your-work
description: >
  Keep a reviewable decision log for long-running or unattended work: one row
  per decision with what, why, evidence and result. Use for "show me your work",
  autonomous or multi-phase runs, or work the user reviews after stepping away.
---

# Show me your work

Keep one append-only TSV log so the user can follow and verify each decision
without rereading the conversation.

## Log decisions

Start the log with this header and keep every cell on one line:

```
ts	phase	decision	why	evidence	result
2026-05-24T11:15:00Z	widget	moved widget styles without visual changes	keep the diff small	commit 7c21e0a	pixel diff 0, tests pass
2026-05-24T12:30:00Z	widget	discarded a subagent's result	its screenshots were blank	worktree reset	reverted
```

- **evidence** — A pointer, not prose: commit SHA, PR, `file:line` or artifact path.
- **result** — The observed outcome, such as `tests green`, `reverted` or `open`.

Log forks, completed units with their verification, pivots, reverts and
blockers. Skip trivial steps. Write each row the way you would tell a teammate.
Never edit or delete a row. Correct a wrong call with a new row that supersedes it.

Keep the log at `decisions.tsv` in the working directory and out of git.
Commit it only if a reviewer needs the trail to trust the result.

## Hand back

Before handing back, check the log against what actually happened. Each row
must match a real action and its evidence must resolve. Add rows for unlogged
pivots or abandoned approaches.

End the reply with an **Attention** section listing weak evidence, skipped
verification and risky choices, each pointing to its row. Write "No flags"
if there are none.
