# Skills

These are the agent skills I use across projects to review changes, ship
pull requests and write documentation. Ask for `full-stop` to leave the
merge to you, or `full-send` to take the change through merge.

## Install

With Node.js and npm installed, list the skills and pick the ones you want.

```sh
npx skills add mathisarends/skills --list
npx skills add mathisarends/skills -g -a codex --skill write-readme
```

Omit `-g` to install in the current project. To try it, ask your agent
to use `write-readme` to explain how to run your project locally.

## Choose a workflow

| Skill | What it does |
| --- | --- |
| [full-stop](skills/full-stop/SKILL.md) | Implement a change, get a review, open a PR and wait for CI. Leave the merge to you. |
| [full-send](skills/full-send/SKILL.md) | Run the same workflow and merge when ready. |
| [sol-loop](skills/sol-loop/SKILL.md) | Review a change with GPT Sol and fix confirmed issues. |
| [file-pr](skills/file-pr/SKILL.md) | Open or update a GitHub pull request or GitLab merge request. |
| [babysit-pr](skills/babysit-pr/SKILL.md) | Monitor CI and reviews, then address failures and feedback. |
| [modernize](skills/modernize/SKILL.md) | Reassess an older PR against its current target and update it. |
| [release](skills/release/SKILL.md) | Prepare or publish a versioned release using the project's workflow. |
| [first-principles](skills/first-principles/SKILL.md) | Test assumptions before making a design decision. |
| [show-me-your-work](skills/show-me-your-work/SKILL.md) | Keep a decision log with evidence during a long task. |
| [write-doc](skills/write-doc/SKILL.md) | Write guides, design decisions and specifications. |
| [write-readme](skills/write-readme/SKILL.md) | Show what a project does and how to try it. |

Install the delivery workflows together so they can call each other.
They require access to GPT Sol for review and an authenticated Git host.

```sh
npx skills add mathisarends/skills -g -a codex --skill full-stop full-send sol-loop file-pr babysit-pr
```

## Edit skills across projects

If you maintain this collection, link each skill directly from your checkout
instead of installing a separate copy. In PowerShell on Windows, run this
from the repository root. Existing installations are left alone.

```powershell
$root = Join-Path $HOME '.agents/skills'
New-Item -ItemType Directory -Force -Path $root | Out-Null
Get-ChildItem -Directory ./skills | ForEach-Object {
    $link = Join-Path $root $_.Name
    if (-not (Test-Path -LiteralPath $link)) {
        New-Item -ItemType Junction -Path $link -Target $_.FullName
    }
}
```

Edits through either path change the same files. Switching branches also
changes what your agent sees. Run the snippet again after adding new skills.
