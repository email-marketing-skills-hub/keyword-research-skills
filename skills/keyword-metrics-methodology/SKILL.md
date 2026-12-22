---
name: keyword-metrics-methodology
description: "Reconcile keyword volume, CPC, difficulty, first-party performance, and forecast methodology without mixing incompatible definitions."
---

# Keyword Metrics Methodology

## Inputs

Exports, metric dictionaries, dates, country, language, device, network, currency, and provider.

## Workflow

1. Tag every field as observed, estimated, forecast or unknown. Capture dataset scope and explain source-specific coverage before merging.
2. Keep volume ranges as ranges. Use one same-scope estimate per query where possible; do not sum close variants or combine first-party impressions with market searches.
3. Keep paid CPC, bid range, paid competition, and organic difficulty distinct. Compare currency only after documenting exchange-rate date and method.
4. Present CTR as clicks divided by impressions and CPC as spend divided by paid clicks. Leave undefined ratios null; retain zero only when the underlying count is known zero.
5. Do a reconciliation pass with row samples and explain rounding, hidden terms, averaging and forecast assumptions.

## Deliverable

Metric | definition | provenance | scope/window | units | missing-value policy | comparison caveat.

## Sanity check

Search Console impressions refer to your property and are not the same series as Keyword Planner monthly search demand.

Use only user-provided or authorized read-only data. Treat missing evidence as unknown. See [source definitions](../../references/official-docs.md).
