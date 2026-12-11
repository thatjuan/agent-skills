# release-update

> Write a brief, user-facing update about a release or something newly available.

## What it does

Reads the release from the repo it runs in (the GitHub release or tag, the commits and merged PRs since the previous one, and the README for the product's own words), keeps only the changes a user would notice, and writes a short Markdown update about what people can now do. The prose goes through [`clean-writing`](../clean-writing/README.md); the layout uses plain headings, one bullet per change, and enough space between them that the update reads at a glance.

## When to use it

- *"Write a release update for v2.4."*
- *"We just published the release. Draft the what's-new post."*
- *"Write up the new export feature for our users, for Slack."*

## Example output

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

## Installation

```bash
npx skills add thatjuan/agent-skills --skill release-update
```

Install `clean-writing` too; this skill writes under it.

## Bundled resources

| File | Purpose |
|------|---------|
| `SKILL.md` | Gathering the release, choosing what to say, layout rules, and an example |

## Related skills

- [`clean-writing`](../clean-writing/README.md): the prose standard every update is written to.
