# Analytics warehousing with ClickHouse and BI dashboards

Operating standard for centralizing Search Console, Bing Webmaster Tools and GA4 time series in ClickHouse, preventing double counting and distinguishing unknown data from zero.

## Warehouse architecture and tables

Run ClickHouse for analytics time series (default ports: 8123 HTTP, 9000 Native), verified with `clickhouse client -q "SELECT version()"`.

Core reporting tables:

- GSC: `search_console.gsc_data` (keyed by `site_url`, e.g. `sc-domain:<domain>`).
- GA4: `ga4.daily_overview` and `ga4.daily_*` (keyed by domain ID), which back BI dashboards.
- Bing Webmaster Tools: `bwt_data`, a permanent time-series store that preserves history past Bing's 6-month retention window.

## Preventing double counting with FINAL

Both GSC and GA4 warehouse tables use `ReplacingMergeTree`, so every read uses `FINAL`; without it a re-ingested day counts twice until background merges complete.

## Unknown is not zero, and estimates are labelled

A property with no GSC data gets `NULL`, not `0`, so "unknown" never reads as "none".

Label estimated index coverage honestly: counting distinct pages with at least one search impression over 90 days makes the indexed figure an ESTIMATE. Because Bing's own `InIndex` count (`pages_in_index`) has returned 0 across domains, treat Bing indexed-page counts the same way and label them as estimates.
