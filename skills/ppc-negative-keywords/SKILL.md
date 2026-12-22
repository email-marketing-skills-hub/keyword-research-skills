---
name: ppc-negative-keywords
description: "Draft Google Ads negative keyword candidates from search term evidence, with match type, scope, and conflict checks. Does not edit campaigns."
---

# PPC Negative Keyword Review

## Inputs

Authorized search-term report with campaign, ad group, spend, conversions, currency, conversion window and a list of protected terms.

## Workflow

1. Exclude immature click cohorts where attribution lag could hide conversions. Separate irrelevant user jobs from relevant terms that merely performed poorly.
2. Review exact/phrase/broad negative behavior against Google Ads documentation; negative matching does not expand to close variants like positive targeting. List necessary forms explicitly where appropriate.
3. Prefer narrow match and scope first. Show example searches intentionally blocked and examples that must still trigger ads.
4. Check candidate against converting terms, protected brand/product language, and other campaigns before proposing broader or shared negation.
5. Return a review-only list with evidence, known reporting gaps and rollback criteria; never upload or apply exclusions.

## Deliverable

Search term | cost/conversions/window | exclusion candidate | match and scope | protected collisions | decision.

## Sanity check

Do not block “free” globally if free-trial terms convert. A single irrelevant exact term is safer to review first.

Use only user-provided or authorized read-only data. Treat missing evidence as unknown. See [source definitions](../../references/official-docs.md).
