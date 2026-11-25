# seo-content-gap

> Finds the searches a site already shows up for without a page that answers them, then writes those pages.

## What it does

Google Search Console records every query a site appeared for, including the ones no page was written for: a homepage ranking 23rd for a question, a blog post picking up impressions for a neighbouring topic. Those queries are demand Google has already matched to the site, and a page that answers one directly usually outranks the accidental match.

The skill runs the whole play as an agent:

1. **Pulls 12 months of query data** through the Search Console API (every query with the page that ranked), or by driving the Search Console UI in a browser and downloading the export.
2. **Finds the gaps** by checking each query against the site's own pages, sorting them into gap, covered, or out, and grouping gap queries into topics ranked by impressions.
3. **Researches and writes** the top topics as pages in the site's content system, sourced, internally linked, and shipped as a PR.
4. **Leaves a trail** of what shipped and what is left, so the next run can measure movement.

Agents with this skill also bring the play up on their own during other SEO work.

## When to use it

- *"What should we write next for SEO?"*
- *"Find queries we rank for but have no content for."*
- *"Run a content gap analysis from Search Console."*
- *"Grow our organic traffic."*

Not the right skill for fixing technical SEO (crawl errors, speed, indexing) or for improving a page that already targets its query. It lists those poorly ranking covered queries separately so another pass can take them.

## Example walkthrough

> "Run the content gap play on example.com and write the top two."

The agent pulls 18,400 query and page rows for the last 12 months from the Search Console API, builds an inventory of the site's 140 URLs, and reports:

```
Topic                          Queries  Impr.   Avg pos  Ranking today        Proposed
csv to postgres import         14       9,210   17.3     /blog/release-2-1    new: /guides/import-csv-postgres
sqlite vs duckdb for analysis  6        4,880   22.9     /                    new: /compare/sqlite-vs-duckdb
export query results to excel  9        3,105   11.4     /docs/shortcuts      new section in /docs/export
```

It then reads the page-one results for the top two topics, writes both pages in the repo's content format, links each from the page that ranks today, and opens a PR.

## Requirements

- A verified Google Search Console property for the site.
- One way in: `gcloud` application-default credentials with the `webmasters.readonly` scope and a quota project that has the Search Console API enabled, or a browser tool (such as Sidecar Browser) signed in to the Google account that owns the property.

## Installation

```bash
npx skills add thatjuan/agent-skills --skill seo-content-gap
```

## Bundled resources

| File | Purpose |
| --- | --- |
| `SKILL.md` | The four-step play: pull, find gaps, research and write, leave a trail. |

## Tips

- Prefer the API route. The UI export stops at 1,000 rows and does not pair queries with pages.
- Name how many pages you want written. The default is three.
- Re-run after about a month, once new pages have settled, and compare against the recorded starting positions.
- Sites with little traffic still have gaps. The agent lowers the impression floor to fit the data.

## Related skills

- [clean-writing](../clean-writing/README.md) for the prose of the pages.
- [capture-issues](../../engineering/capture-issues/README.md) to file the unwritten gaps as issues.
