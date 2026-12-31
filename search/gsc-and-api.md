# Google Search Console and its API

Operating standard for domain-scoped Search Console credentials, Search Analytics queries, URL Inspection quota budgets and storing search history.

## Property verification and identity

Each domain has a dedicated linked Google/API identity and OAuth configuration recorded in the domain registry. All onboarding status and Google account data must be captured in the domain registry rather than personal accounts or ad-hoc spreadsheets.

The first readiness check verifies that Search Console `sites.list` includes the domain (sc-domain or https variant). Automation uses that account's token to query GSC Search Analytics for historical and ongoing totals, requesting only the read-only scope:

```
WEBMASTERS_READONLY_SCOPE = "https://www.googleapis.com/auth/webmasters.readonly"
```

## Search Analytics and URL Inspection APIs

Two distinct endpoints cover performance versus indexing status:

- Search Analytics endpoint: `https://www.googleapis.com/webmasters/v3/sites/{site_url}/searchAnalytics/query`
- URL Inspection endpoint: `https://searchconsole.googleapis.com/v1/urlInspection/index:inspect`

URL Inspection enforces a strict daily quota, so clients cap daily calls with a safety buffer:

```
MAX_INSPECTIONS_PER_DAY = 1900  # Safety margin below 2000 limit
```

The inspection client uses Search Analytics as a pre-filter to avoid wasting inspection quota on URLs that already record impressions (and are therefore indexed).

## Data storage and reporting

Import GSC data from your analytics warehouse rather than building reports manually in the web UI. Keep GSC ingestion in a dedicated time-series table (`gsc_data`) and state both source and date range whenever quoting a metric.
