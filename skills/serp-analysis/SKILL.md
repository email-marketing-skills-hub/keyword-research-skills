---
name: serp-analysis
description: "Analyze search results for content formats, competitors, features, and click opportunity. Use with a dated SERP export or public result snapshot."
---

# SERP Analysis

## Inputs

Target query and SERP snapshot with country, language, device, date, and source.

## Workflow

1. Separate ranked organic URLs from ads, map packs, shopping, snippets, and answer features. List the observed features without estimating their impression share.
2. Normalize result URLs conservatively: remove observed tracking variants, preserve different pages, domains, subfolders and locale paths.
3. Review up to ten ranking organic pages for format, user job, freshness, supporting evidence and unique utility. Mark any page you could not inspect.
4. Compare feature crowding and format against the proposed URL. Distinguish authority differences from avoidable content gaps.
5. Capture specific gaps and a rerun date. Never infer a stable ranking from a single personalized or localized snapshot.

## Deliverable

SERP conditions | organic sample size | leading formats | features | unmet jobs | recommended page | uncertainties.

## Sanity check

If a map pack dominates and the business has no local presence, deprioritize the local head term instead of estimating traffic from its rank.

Use only user-provided or authorized read-only data. Treat missing evidence as unknown. See [source definitions](../../references/official-docs.md).
