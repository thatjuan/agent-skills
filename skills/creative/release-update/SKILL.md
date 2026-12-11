---
name: release-update
description: Write a brief, user-facing update about a release or something newly available, in plain language about what people can now do. Use when the user asks for a release update, release notes, a launch or "what's new" announcement, usually right after a release is published.
---

# Release update

Write a short update that tells the product's users what is now in their hands: what they can do today that they couldn't yesterday. The reader is a user, never a contributor, so every item describes a change they can see or feel. Write every sentence under the `clean-writing` skill.

## Gather what shipped

Work from the repo you're running in.

1. **The release.** The one the user names, else the latest: `gh release view [tag] --json tagName,name,publishedAt,body,url`. With no GitHub release, use the newest tag (`git describe --tags --abbrev=0`). With neither, ask the user what is being made available.
2. **The changes.** Every commit between the previous tag and this one (`git log --oneline <prev>..<tag>`), and the merged PRs behind them (`gh pr list --state merged --search "merged:>=<prev tag date>" --json number,title,body,labels`). Read PR bodies and linked issues for the effect on users; titles describe the code.
3. **The product.** The README and user docs, for the product's name, its audience, and the words users already know: screen names, button labels, commands, settings.

Done when every change in the range is sorted as user-facing or internal.

## Choose what to say

- Keep what a user would notice: a new capability, a changed workflow, a fix for a problem users hit, a speed or size change they'd feel (with the number), anything removed, anything they must do.
- Leave out refactors, tests, CI, dependency bumps, and internal renames, unless one changes what a user sees.
- Fold related changes into one item. Order items by how much they matter to the reader.
- Anything the user must act on (a migration, a renamed setting, a dropped platform) goes first, under its own heading.
- Past about seven items in a section, keep the ones that matter most and close the section with a link to the full changelog.

## Write

Each item is one or two short sentences: what the user can now do, then where or how. Use the reader's verbs and the product's own labels.

- Before: "Added CSV exporter to reporting module."
- After: "Export any report as a CSV from the **Download** menu on the Reports page."

Lay it out in Markdown so it reads at a glance:

- `# <Product> <version>` as the title, or the new thing's name when there is no version.
- One or two sentences under the title naming the headline change. No subtitle, tagline, or stats block.
- Plain section headings, only the ones that have items, in this order: `## Before you upgrade`, `## New`, `## Improved`, `## Fixed`. With five items or fewer in all, drop the headings and use one list.
- One bullet per item. Put a blank line between bullets when any bullet runs past one line, and a blank line above and below every heading, so nothing crowds.
- Bold a UI label the reader will look for on screen. Commands, flags, settings, and file names go in backticks.
- End with one line linking the full release or changelog, and the docs for any new feature that has them.

The whole update fits on one screen, roughly 250 words or fewer.

## Example

```markdown
# Ledger 2.4

You can now share a read-only view of any report with people outside your workspace.

## New

- Share a report by link from the **Share** menu. Anyone with the link sees the report as it stands, without signing in, and you can revoke the link at any time.

- Schedule a report to arrive by email every Monday, or on any day you choose, from **Report settings**.

## Fixed

- Totals no longer round to the nearest dollar on reports with more than 1,000 rows.

Full release notes: https://github.com/acme/ledger/releases/tag/v2.4.0
```

## Deliver

Print the update in your reply, ready to paste. When the user names a destination, format for it: for Slack, use `*bold*` and plain-text section labels in place of `#` headings; for the GitHub release body, `gh release edit <tag> --notes-file <file>` after the user approves.

Done when every user-facing change appears exactly once, every item says what the user can now do, no internal change remains, and the text has had its `clean-writing` pass.
