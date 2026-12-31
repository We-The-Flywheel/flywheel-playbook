# Direct traffic and dark social measurement

Operating standard for interpreting Direct and Unassigned traffic in GA4, measuring private shares with a baseline and keeping UTM tagging consistent.

## Direct versus Unassigned

Private link sharing lands in GA4 as **Direct**, not Unassigned.

- **Direct:** No referrer, no UTMs. Includes bookmarks, type-in, and private messenger shares.
- Links shared in WhatsApp, iMessage, Slack, Discord, private groups arrive without referrer metadata.
- Dark social is a Direct problem, not an Unassigned problem.
- Unassigned is caused by non-standard `utm_medium` values with no matching rule.

No clean technical solution exists to recover every private share, so teams combine a baseline with strict link tagging.

## Baseline before launch

Pull GA4 Direct sessions for the previous 30 days before any social campaign launches. When Direct rises during a campaign targeting privately shared pages, that delta is attributable dark social.

## UTM discipline and branded short links

UTM discipline is the single highest-leverage action in social measurement.

- Use `paid_social` (paid) and `social` (organic) for social campaigns.
- Format campaign names as human-readable, lowercase, underscores.
- Tag newsletter links with `utm_source=email`, `utm_medium=newsletter`.
- Tag outreach links with source (`utm_source=outreach`).

For widely shared guides and tools, route links through a branded short domain that appends UTMs before forwarding. This converts dark social sessions into attributable sessions before GA4 sees them.

## Limits and measurement hygiene

- Classify and exclude automated email security scanners when counting newsletter clicks.
- Double opt-in confirmation emails remain strictly untracked.
- Brand citation is a brand awareness and trust signal, not a direct traffic driver.
