---
name: release
description: >
  Prepare or cut a versioned release using the current repository's GitHub
  or GitLab workflow, including tag-driven GoReleaser projects. Use for
  "cut a release", "ship a new version" or "neue Version veröffentlichen".
---

# Release

## Identify the release

1. Read the project's release instructions, CI triggers, version files and
   recent releases. Identify the package, release branch, remote, channel and
   publishing mechanism. Prefer the project's release command or automation.
   For a dry run, keep all actions local and show what would be published.
2. Fetch the branch and tags. Check the working tree and compare the intended
   commit with the remote. Keep unrelated work out. Verify that the exact SHA
   to release is pushed and passes the project's release checks.
3. Use the requested version or inspect changes since the last relevant tag.
   Follow the project's version scheme, including prefixes and prereleases.
   For SemVer, use patch for fixes, minor for compatible features and major
   for breaking changes, respecting any pre-1.0 policy.
4. Update version files and release notes only as required. If a release PR
   is required and filing is in scope, use [file-pr](../file-pr/SKILL.md).
   Recheck the final release SHA and checks after any changes. For preparation
   or dry runs, stop before publishing.

## Publish once

Check for an existing tag, workflow run or published version first. If one
exists, verify its target and resume from its actual state. Never move a
published tag, overwrite a version or repeat a publish after an uncertain result.

When a tag push triggers GoReleaser, use the project's tag format and signing
policy. For an annotated tag, run these commands against the verified commit.

```sh
git tag -a <tag> <sha> -m "<tag>"
git push <remote> refs/tags/<tag>
```

Let CI publish the artifacts. Match the workflow, tag and SHA with
`gh run list --workflow <workflow> --commit <sha>` or
`glab ci list --ref <tag> --sha <sha>`. Inspect failed jobs before any retry.
Report the version, SHA and run URL. Distinguish a started run from a published
release. When asked to follow through publication, verify the release and
expected artifacts and return the release URL.
