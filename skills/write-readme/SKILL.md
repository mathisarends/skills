---
name: write-readme
description: >
  Write, shorten or update a project README that shows people what the project
  does. Use when asked for a README, when one is bloated, generic or sloppy,
  and before editing README.md as part of any other change.
---

# Show people what the project does

Write for a person who just found the repository. Within a minute they should
know what it does, what using it looks like and whether they want it.

## Look first

Read the current README, the package manifest, the public API or `--help`,
the examples and `docs/`. Check every name and command you show against the
code, and show output only from a real run or a simulator the project ships.
If the main path needs credentials or hardware you lack, skip the run and tell
the user. Do not build a stand-in for it.

Then read the closest example and match its density and tone, not its headings
or content.

| Project | Example |
| --- | --- |
| Library or SDK | [z2mify](references/sdk.md) |
| Framework built on one idea | [harnessed](references/framework.md) |
| CLI or service | [circadia](references/cli.md) |
| App with a UI | [playhead](references/app.md) |

These are fixed copies of approved versions. Do not fetch the live READMEs
instead, and change a copy only when the user asks for it.

## Build it in this order

1. **Intro** — Two to four sentences below the title. Say what it is, then name
   things a user does with it. Add badges only for facts that exist, such as
   the published version, supported runtimes, CI and license.
2. **Proof** — The strongest evidence you have, before any explanation.
   - SDK: the smallest complete program that does something real, and its output.
   - CLI: one command and what it prints.
   - UI: a screenshot, or a short GIF when the motion is the point.
3. **Quickstart** — Requirements, install and first result in one go. Combine it
   with the proof when they are the same code. If the project has a demo that
   needs no account or hardware, start there.
4. **Main uses** — Two to six sections, each with a short example and only what
   the reader needs to use it. Name them after the task, like “Find devices
   and read their state”, not “Features” or “Advanced usage”.
5. **Limits and links** — State what it leaves to other tools and what is still
   untested, if that affects the choice. End with one line of links to guides,
   changelog, contributing and license.

Leave out features that do not work yet. Report bugs you find to the user
instead of documenting them, unless one blocks the quickstart.

Drop any step that has nothing to say. A small tool fits in 70 lines and a
broad SDK in 250. Past that, move detail users still need into `docs/`, one page
per topic, and drop what the code or `--help` already says.

## Use real pictures

Look for existing media first. Otherwise run the app with believable demo data
and capture it, without private data in the frame. Write alt text that says
what is visible. GitHub does not play videos stored in the repository, so link
a preview GIF to the MP4. If you cannot capture anything, leave the image out
and tell the user which shot is missing. Never add a placeholder. A banner is
decoration and does not replace the proof.

## Keep the slop out

Say what happens instead of praising it.

- Before: “A powerful library that handles the full device lifecycle, so you
  can focus on what matters.”
- After: “Find every temperature sensor, dim a group of lights or listen for
  a button press.”

Cut these on sight:

- Feature lists that repeat the intro, emoji bullets, “Why X?” sections, tables
  of contents and horizontal lines between sections.
- Architecture, file trees, endpoint tables, full option lists, milestones and
  test descriptions. Move what is still useful into `docs/`.
- Prose that narrates the code above it, and edge cases nobody meets on day one.

Write new READMEs in English, including names and data in examples. Rewrite an
existing one in its own language. Use absolute URLs if PyPI renders the file.

## Update without growing it

A new feature is not a reason for a new README section. Fix what the change
made wrong, document the rest in a guide or the changelog and link the guide.
Write more only if a newcomer would choose the project because of it, and then
replace something weaker. Follow the repository if it restricts README edits.

## Check it

Run the quickstart as written if you can, and open every link and image. Then
read only the intro, headings and examples. If they do not explain the project
on their own, fix them before adding prose. Report anything you could not run.
