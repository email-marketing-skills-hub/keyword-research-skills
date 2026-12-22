---
name: keyword-prioritization
description: "Rank keyword clusters by business fit, attainable opportunity, effort and evidence confidence. Use for a content or paid-search backlog."
---

# Keyword Prioritization

## Inputs

Intent-complete clusters, business goals, effort estimates and source quality labels.

## Workflow

1. Exclude unsupported markets, unusable landing pages, and goals the team cannot measure. Score each surviving cluster on the same rubric.
2. Assign fit 0–3, demand evidence 0–3, attainability 0–3, effort 1–3 and confidence 0.5/0.75/1. Rank by confidence × (2×fit + demand + attainability) − effort; disclose that it is a planning heuristic.
3. Define demand from comparable observed or estimated cohorts, not pooled vendor scales. Mark missing metrics unknown and use conservative confidence rather than guessing.
4. Check ordering after changing the fit weight or removing the vendor difficulty signal; flag unstable rankings instead of presenting false precision.
5. Assign decisions: do now, validate, later, skip. Give each near-term item a success signal and realistic evidence collection step.

## Deliverable

Cluster | component scores | rank | sensitivity flag | action | owner | validation date.

## Sanity check

A high-fit quick update can outrank a high-volume head term if the head term needs a tool no one can build.

Use only user-provided or authorized read-only data. Treat missing evidence as unknown. See [source definitions](../../references/official-docs.md).
