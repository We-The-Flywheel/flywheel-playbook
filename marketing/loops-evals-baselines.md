# Loops, evals and baselines

Standard contract for recurring marketing loops, baselines, evaluation windows and loop reporting.

## Anatomy of a marketing loop

A loop comprises its code, strategy, visualization, reporting, safeguards, decision rules for when to bring in a human, active-versus-blocked status, and escalation threshold.

## Baselines, evaluation and stop rules

Why a loop needs a baseline and an eval before it can run on its own: benchmark, measured increase, success and rollback thresholds.

The practical distinction to develop is an operating method: baseline, bounded agent action, evaluation after an appropriate observation window, retained learning, and human approval/escalation or rollback.

Supply a baseline/evaluation worksheet with a completed illustrative example, observation window, confounders, missing-data state and stop/reverse decision.

A null or negative result is a valid outcome and ends the rollout.

## Choosing the balanced metric

A useful north star has to be a balanced metric that weights the goals in place. The combined GA4 value heuristic remains unresolved and must not be invented. Confirm the exact GA4 metric/value, heuristic formula, comparison window and success/rollback thresholds before relying on them.

## Loop reporting contract

When a loop reports into an operations hub, the loop owns: its data model, scoring, cadence, endpoints, and the truth of every payload. The hub owns rendering.

- Eight views. Declare only the ones you have. `status` is mandatory.
- Rule of thumb: workflow is a queue with one decision per item, exceptions is a log, actions is a control panel.
- `measure.metrics[].direction` is required so deltas render with the right polarity (`up_good`, `down_good`, `neutral`).
- `status` must answer in under 1 s even when the loop is broken.
