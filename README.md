# OpenAlex Funder Intelligence

A Wellcome-branded, single-page **funder intelligence dashboard** powered by the live [OpenAlex](https://openalex.org) public API (client-side fetch, no API key).

Pick one of 33 health-research funders and see, at a glance, how well their grants and outputs are represented in OpenAlex.

## Panels (Funder profile tab)

1. **Grant metadata completeness** — award count plus % of awards with an amount, lead investigator, institution, and start date.
2. **Funding type** — breakdown of award types.
3. **Top research topics** — among funded outputs.
4. **Top institutions funded**.
5. **Open access of outputs** — gold / green / hybrid / bronze / diamond / closed split.
6. **Top co-funders** — funders most often credited alongside this one.

Each panel links to the matching result on the OpenAlex web UI.

### Award-source toggle
Switch between **Direct from funder** (awards ingested straight from the funder's own data) and **All sources** (also counts Crossref-derived grant mentions, which usually carry sparser metadata). Default is *Direct from funder*.

### Compare funders tab
Rank all 33 funders on one chart by a chosen measure: direct-ingest count, Crossref-mention count, total awards, direct-ingest share, or % completeness on any metadata field.

## Run locally

It's a static file — just open `index.html` in a browser. Or run the bundled server:

```bash
npm start        # serves on http://localhost:3000 (or $PORT)
```

## Deploy on Railway

1. Create a new Railway project from this GitHub repo.
2. Railway auto-detects Node, runs `npm install`, then `npm start`.
3. `server.js` listens on `$PORT` automatically — no extra config needed.

All data is fetched live from `api.openalex.org` in the browser; there is no backend or database.
