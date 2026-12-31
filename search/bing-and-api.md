# Bing Webmaster Tools and its API

Operating standard for registering domains in Bing Webmaster Tools, managing per-domain API keys, archiving search history past six months and handling throttling and date parsing safely.

## Registration and IndexNow

Bing IndexNow (also pings Yandex/Seznam) is a separate step from Bing Webmaster Tools verification. Always register each domain in Bing Webmaster Tools even when its IndexNow key and root file are already correct.

## Authentication and health checks

Auth: query param `apikey`. Base URL: `https://ssl.bing.com/webmaster/api.svc/json`.

Generate at `https://www.bing.com/webmasters/` -> Settings -> API Access. Store the per-domain key in your encrypted credential store rather than in a site repository.

Verify registration by confirming `GetSites?apikey=...` returns 200 and includes the domain.

## Retentions and permanent time-series storage

BWT only retains 6 months of data. Weekly syncs accumulate history into a permanent time-series warehouse table (`bwt_data`) so year-over-year comparisons survive Bing's rolling window.

## Throttling and date parsing traps

- Bing throttles per user, not per key, so when one user owns many sites a burst pauses calls across every key at once.
- When an endpoint stays throttled, a skipped read is reported instead of looking like an empty day. Never write zeros when data was skipped.
- Bing date responses use `/Date(ms+offset)/` (TZ offset became mandatory around Feb 2026, which silently broke parsers that expected bare milliseconds).
