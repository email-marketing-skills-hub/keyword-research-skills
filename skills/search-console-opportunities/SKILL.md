---
name: search-console-opportunities
description: "Find actionable organic keyword opportunities in Search Console by query and landing page, with data-quality caveats. Use for first-party performance audits."
---

# Search Console Query Opportunities

## Inputs

Authorized Search Console query/page export for stable, equal windows, including clicks, impressions, device, country and search type.

## Workflow

1. Align periods, property type, country, device and search type. Separate brand from non-brand and label the rule; remove incomplete days where applicable.
2. Use CTR = total clicks/total impressions; do not average row CTRs. Average position is not a current rank; anonymized queries and row limits can make table totals differ from property totals.
3. Prioritize high-impression relevant clusters with low observed CTR or weakening impressions; compare the same page and cohort.
4. Check the actual result and existing page first. Diagnose fit, snippet, competition, indexing, seasonality or demand rather than declaring one cause from aggregates.
5. Record a specific edit hypothesis and a follow-up comparison. Do not add projected clicks to observed clicks.

## Deliverable

Cluster | current URL | periods | clicks, impressions and CTR | issue hypothesis | verification step | owner.

## Sanity check

A 1.5-point CTR change from 200 impressions is too sparse to score like the same change from 20,000.

Use only user-provided or authorized read-only data. Treat missing evidence as unknown. See [source definitions](../../references/official-docs.md).
