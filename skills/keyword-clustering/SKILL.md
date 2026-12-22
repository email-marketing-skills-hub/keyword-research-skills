---
name: keyword-clustering
description: "Group keyword variants by overlapping organic URLs and user intent. Use to decide which queries belong on one page and which need distinct pages."
---

# SERP-Based Keyword Clustering

## Inputs

Deduplicated candidates, intent labels, and same-market dated top organic URL sets if available.

## Workflow

1. Cluster first by user job and candidate page format; avoid combining similar words with incompatible outcomes.
2. Calculate shared normalized URLs divided by the smaller valid result set; as a starting heuristic, require at least three shared URLs and at least 40% overlap with matching format. Flag sparse rows for review.
3. Prevent transitive drift: compare every member to the cluster head and manually reconsider conflict terms. Never sum overlapping volumes as unique demand.
4. Pick one head by clarity, fit and supporting evidence; assign secondary variants and separate variants that need a distinct job or page.
5. Without SERPs, label clusters semantic-only and validate the highest-priority pairings before publication.

## Deliverable

Cluster ID | head term | secondary terms | shared URLs | dominant job | suggested page | split rationale.

## Sanity check

Keep “buy payroll software” separate from “how to calculate payroll” unless both format and real SERP evidence support a shared page.

Use only user-provided or authorized read-only data. Treat missing evidence as unknown. See [source definitions](../../references/official-docs.md).
