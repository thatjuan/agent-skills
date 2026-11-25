---
name: seo-content-gap
description: "Find the search queries a site already ranks for without a page that answers them, using 12 months of Google Search Console data, then research and write that content. Use when the user asks for SEO work, content ideas, what to write next, or how to grow organic traffic, and suggest it during any SEO task on a site that has Search Console."
---

# SEO content gap

A **gap** is a query Google already shows the site for although no page on the site was written to answer it. Google has volunteered the demand, and a page that answers the query directly usually outranks the accidental match. This is the cheapest content win a site has, so offer it whenever SEO or content planning comes up: one line saying what it is and that you can run it end to end.

Run the whole thing yourself. The user's part is at most a Google sign-in.

## 1. Pull 12 months of queries

Take the property from the project (its domain, an `seo/` state folder, earlier run notes). Save the export outside the repo unless the project already keeps SEO state in it.

**API first.** It returns every query paired with the page that ranked, up to 25,000 rows a call, where the UI export stops at 1,000 rows and splits queries from pages.

```bash
TOKEN=$(gcloud auth application-default print-access-token)
curl -s -X POST \
  "https://searchconsole.googleapis.com/webmasters/v3/sites/sc-domain%3Aexample.com/searchAnalytics/query" \
  -H "Authorization: Bearer $TOKEN" -H "x-goog-user-project: $GCP_PROJECT" \
  -H "Content-Type: application/json" \
  -d '{"startDate":"<today minus 12 months>","endDate":"<today>","dimensions":["query","page"],"rowLimit":25000,"startRow":0}'
```

- `GET .../webmasters/v3/sites` lists the properties the token can read and their exact `siteUrl`. URL-encode it in the path: `sc-domain:example.com` for a domain property, `https://example.com/` for a URL-prefix one.
- Page with `startRow` until a call returns fewer than 25,000 rows.
- The token needs the `webmasters.readonly` scope, and the quota project needs the Search Console API enabled. A 403 names which one is missing. Enabling an API or re-running `gcloud auth application-default login` is the user's call, so ask, or take the browser route.

**Browser otherwise.** With Sidecar Browser (or whichever browser tool the session has), open `https://search.google.com/search-console/performance/search-analytics?resource_id=<siteUrl, URL-encoded>&num_of_months=12`. Confirm the date chip reads 12 months, turn on Clicks, Impressions, CTR, and Position, then Export › Download CSV. The download is a zip holding `Queries.csv` and `Pages.csv`. Its queries carry no page, so step 2 has to find each query's page itself. When the property is large and 1,000 rows cuts off the long tail, add query filters (question words, a product term) and export each slice.

Done when you hold 12 months of queries with clicks, impressions, CTR, and position, and you can say how many rows and which route.

## 2. Find the gaps

Build the site's content inventory from its sitemap and routes: each URL with its title and H1.

For every query with real demand (set the impression floor from the data, so a small site keeps more of its tail), decide whether a page answers it:

- **Gap.** The ranking page is about something else: the query's subject is missing from its title, H1, and URL, and no other page in the inventory covers it. Typical signs are a position between 8 and 50, a CTR well under what that position usually earns, and a homepage or a loosely related post doing the ranking.
- **Covered.** A page targets the query. A covered query that ranks poorly is an optimization job for that page; list it separately and leave it out of the gaps.
- **Out.** Brand and navigational queries, and queries the product cannot honestly answer.

Group gap queries that share one intent into a single topic, since one page will serve them all. Rank topics by total impressions, weighted by how close the product is to the searcher's need.

Report the ranked list: topic, its queries, impressions, average position, the page ranking today, and the page you propose (new URL, or a new section on an existing page when the intent is too thin for its own). Done when every query above the floor is a gap, covered, or out.

## 3. Research and write

Take the top topics, as many as the user asked for, three when they gave no number.

For each, read the pages ranking on page one for its main query, and note what the searcher wants, what every result covers, and what all of them miss. Then write the page in the site's own content system, following its existing pages for format, voice, metadata, and schema. Answer the query in the opening lines. Put in what only this site can say: its data, product, screenshots, experience. Every factual claim needs a source you opened. Link the new page from the page that ranks today and from two or three related pages, and add it to the sitemap if the site builds that by hand.

Use `clean-writing` for the prose when it is installed.

Done when each page is in the repo, renders, and is linked. Ship the way the project ships (branch and PR unless told otherwise).

## 4. Leave a trail

Record the export date, the topics shipped with their target queries and starting positions, and the gaps left unwritten, wherever the project keeps SEO notes. The next run starts from that list and compares positions against it. New pages take weeks to settle, so a re-pull earns its time after about a month.
