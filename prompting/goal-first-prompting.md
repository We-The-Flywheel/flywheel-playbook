# Goal-first prompting

Operating standard for delegating work to AI agents through outcome-first briefs, enforceable guardrails, observable pass criteria and independently verifiable evidence.

## Six parts of a goal-first brief

1. **Goal:** Start one level above the activity you first had in mind. Name what should change, for whom, why it matters and when it needs to be true.
2. **Guardrails:** Enforce consequential limits through permissions or an approval step at the point of action.
3. **Pass criteria:** Write the observable conditions that must be true before you accept the result. Include an edge case or an exception that could change your decision.
4. **Verification:** Give each pass criterion a check that can produce evidence. Ask for expected and observed results, with links the reviewer can open.
5. **Information:** Link the work card, current source of truth, baseline, examples or fixtures. If you need the agent to find it, name where it may look and how to tell which source is authoritative.
6. **Agent autonomy:** Ask the agent to identify its steps and proceed within scope.

"Rewrite the weekly report" is an activity. "Give the operations lead enough reliable evidence before Monday's review to decide which property issues need action this week" states the result and the decision it supports.

## Four worked examples

### 1. Decide which property issues need action this week

- **Goal:** Give the operations lead a decision-ready list of the three issues most likely to block customer use or the next release before Monday's review.
- **Guardrails:** Read the assigned property's open Work cards and approved reports. Draft the shortlist. Card assignments, statuses and external messages need a separate decision.
- **Pass criteria:** Each item has an affected user or release, a proposed next action, a named owner or ownership gap, and a source link. Flag anything you cannot confirm. Return fewer than three if the evidence supports fewer.
- **Verification:** Reopen each cited Work card and its evidence. Check current status and confirm each issue is still open. If the board and report disagree, record the conflict.
- **Information:** Start with the property's work queue, the previous review and the latest QA report.

### 2. Give an editor a publish-or-hold decision

- **Goal:** Give the named editor sufficient evidence by Thursday to decide whether the guide update can go live.
- **Guardrails:** Inspect the assigned draft and preview. Keep edits in the draft. The editor owns approval and publication.
- **Pass criteria:** Every material claim has a current primary source. The page has one distinct search intent, and unresolved factual or preview issues have a clear owner.
- **Verification:** Open the cited sources and match the claims to the rendered preview. Compare the search intent against the existing inventory. Record the preview URL and the editor's decision when available.
- **Information:** Start in the editorial inventory. Use the work card, current live page, editorial brief, publishing gate and primary sources.

### 3. Find out whether customers can still submit an enquiry

- **Goal:** Give the release owner enough evidence to decide whether the enquiry flow can ship on the tested revision.
- **Guardrails:** Use approved staging fixtures and a test inbox. Stop if synthetic submissions can reach real recipients. The release owner makes the release decision.
- **Pass criteria:** A valid mobile submission shows confirmation and creates one staging record. An invalid submission shows an actionable message and creates zero new records.
- **Verification:** Record the staging revision and initial counts. Capture the visible result in each case. Reconcile the record counts in the staging system after each attempt.
- **Information:** Start with the release card, staging URL, approved fixtures and the read-only staging record view.

### 4. Decide whether a traffic drop needs intervention

- **Goal:** Give the property owner enough evidence by the next review to decide whether to investigate a drop in search traffic or wait for more data.
- **Guardrails:** Read the assigned property's reports and approved live URLs. Changes to pages, tracking and indexing need a separate decision.
- **Pass criteria:** State which URLs and dates are affected, the scale of the change, the most likely explanation supported by the evidence, and the next check. Identify incomplete data explicitly.
- **Verification:** Compare complete periods with matching weekdays in Search Console. Cross-check the affected URLs against live status and the release log. Record what each source supports.
- **Information:** Start with Search Console, the current sitemap, the release log and the last known-good baseline.

## Reusing briefs on recurring work

For recurring work, keep the accepted brief, the checks that helped, and one example of a miss the next run should catch. Reuse them the next time the same goal comes up.
