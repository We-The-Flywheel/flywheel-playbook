# Experiments and quoting numbers honestly

Operating standard for turning marketing claims into falsifiable tests with deterministic holdouts, fixed observation windows and honest null reporting.

## Framing a testable hypothesis

When a team disagrees about a factual marketing outcome, turn the claim into an experiment. Decide your sample size or run duration up front, not after inspecting early numbers.

As a worked example, an internal-linking pilot tests whether giving each indexable page enough relevant in-body links improves average GSC position, clicks and impressions against a holdout. Treat community rules of thumb honestly: the 5 and 10 come from one forum post, so they are targets the pilot tests, not rules.

## Deterministic holdout cohorts

Use a deterministic holdout cohort (a fixed hash of domain and path) so the cohort is fixed at assignment and later changes in inbound counts do not move a page between cohorts.

## Fixed windows and preserved records

Compare equal, pre-committed windows (28 days before vs the 28 days from `deployed_at`), and print treated vs holdout medians per domain rather than relying on before-and-after totals alone.

Keep rolled-back pages in the treated cohort so a rollback request cannot erase the intervention's measurement record.

## Reporting null and negative results

A null or negative result is a valid outcome and ends the rollout. Report a null or negative result the same way you'd report a positive one.
