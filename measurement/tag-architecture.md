# Tag architecture: GTM loads GA4 and PostHog

Operating standard for single-container analytics loading, preventing duplicate initialization and validating analytics in a rendered browser.

## Single GTM container

Sites MUST install analytics through the domain-specific Google Tag Manager container. Do not install a separate GA4 / Google tag alongside GTM.

Every non-exempt rendered page includes exactly one GTM `gtm.js` bootstrap in `<head>`, supplied by the shared layout.

PostHog loads **through the GTM container** and sends a `$pageview` (`/e/` or `/i/v0/e/` request), like GA4. Server-level nginx injection is allowed only while the site is noindex and is removed at launch.

## Avoiding duplicate tracking

- No hardcoded `gtag.js` snippets alongside GTM.
- A GA4 `gtag.js` script injected by that container is expected and does **not** violate GTM-only installation. Always verify the request initiator before flagging a duplicate.
- Count actual GTM bootstraps per page rather than raw ID occurrences, since both the `<script>` loader and `<noscript>` iframe carry the container ID.
- Exactly one PostHog init per page: a second copy from nginx or a page template fails verification.

## Installation versus delivery and launch verification

Report installation validation separately from delivery validation. A pending Realtime hit is never a reason to add a hardcoded tag.

Launch verification checks every sitemap URL in a rendered browser:

- **PASS:** 100% of URLs have GTM + a GA4 hit + a PostHog pageview, both loaded by GTM. Zero direct gtag snippets, exactly one PostHog init.
- A missing GTM container, GA4 property or PostHog project is a provisioning gap, not a code fix.

## Provisioning and domain registry

Keep each domain's analytics IDs (GTM, GA4, PostHog and CDN zone metadata) in one canonical domain registry record. While a new domain is still noindex, Phase 1 analytics can inject PostHog from nginx so the site needs no GTM until launch, then move it into GTM before indexing opens.
