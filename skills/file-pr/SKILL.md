---
name: file-pr
description: >
  Open a GitHub pull request or GitLab merge request for the current change.
  Use when asked to file, create or open a PR or MR.
---

# File a PR or MR

1. Read the full diff against the actual target. If one problem does not
   explain every changed file, propose a split.
2. Run the relevant checks. For changed behavior, run the same scenario on the
   target and on this branch.
3. Check the diff and body for secrets, then push only intended changes. Update
   an existing request instead of opening a second one, and keep text the user
   wrote. Return the URL.

Filing alone grants no merge permission.

## Title

Conventional commit naming the effect: `fix(client): lights no longer flicker
after reconnect`, not `fix(client): add debounce to EventStream`.

## Body

A repository template takes precedence. Routine changes such as dependency bumps
get one sentence. Everything else, at most 15 lines plus proof:

```markdown
## Problem
<what goes wrong or was not possible, and for whom>

## Change
<how behavior differs now>

## Proof
**Before:** <observed output, or screenshot for UI>
**After:** <observed output, or screenshot for UI>
**Not verified:** <gaps; omit if none>

## Breaking
<old call → new call; omit if none>
```

If there is no meaningful before, as with new features or refactors, show only
what you ran and its result.
