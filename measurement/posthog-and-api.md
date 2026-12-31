# PostHog and its API

Operating standard for running PostHog alongside GA4, separating public project tokens from secret personal API keys and querying events with HogQL.

## Role alongside GA4

PostHog loads **through the GTM container** and sends a `$pageview` (`/e/` or `/i/v0/e/` request), like GA4. Server-level nginx injection is allowed only while the site is noindex and is removed at launch (Phase 1 analytics: inject PostHog from nginx so the site needs no GTM).

## Key separation and ingestion hosts

Each domain stores two distinct credentials: `"posthog_project_token"` and `"posthog_personal_api_key"`.

- `posthog_token` must be a `phc_` project key (public, safe inside the GTM tag).
- The personal API key is stored in the restricted per-domain credential store and read at run time without logging.
- `posthog_host` must be `https://us.i.posthog.com` or `https://eu.i.posthog.com`.

## Querying with HogQL

Automated reporting runs PostHog HogQL over the property's own project (`us.posthog.com` or `eu.posthog.com`), resolving the project through `https://us.posthog.com/api/projects/@current/` and posting:

```json
body: JSON.stringify({ query: { kind: 'HogQLQuery', query: hogql } })
```

Quote a PostHog metric as measured only after reading the number from that system in the same session.
