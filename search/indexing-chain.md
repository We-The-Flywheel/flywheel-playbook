# Post-deploy indexing chain

Operating standard for submitting newly published or updated URLs to search engines after every deploy, verifying pre-flight readiness and reading submission results honestly.

## Automated multi-service submission

Run multi-service indexing on every merge or production deploy. Submit recently deployed URLs to Google Indexing API, Bing IndexNow, and RalfyIndex in one shot, and copy the list to the clipboard for IndexChex.

## Pre-flight checks

Before submitting any URL:

- HTTP status must be `200`. Never announce an undeployed or erroring URL to crawlers.
- Inspect CDN cache headers. If any URL has `CF-Cache-Status: HIT`, the CDN is still serving stale content; purge it and re-check before submission.
- Verify the IndexNow key file at `https://<domain>/<key>.txt`, because that file is how IndexNow proves ownership.

## Service specifics

- **Google Indexing API:** The Indexing API officially supports `JobPosting` / `BroadcastEvent` schemas; for general URLs Google may silently ignore the request. Treat a 200 response as a hint and verify indexing later in Search Console.
- **RalfyIndex:** Auth: apikey in JSON body (not header). Cloudflare in front of `api.ralfyindex.com` blocks the default urllib UA, so send a standard browser user agent.

## Reading results honestly and rate hygiene

- Exit code: 0 if at least one service succeeded, 1 otherwise. Always read the per-service breakdown instead of assuming exit 0 means every service accepted every URL.
- Never silently swallow missing credentials as a passing skip: ignoring missing keys produced a green-looking `skipped` on launches whose URLs were never submitted.
- Don't rerun for the same URL set within an hour, which wastes paid credits with no crawl gain.
- Don't submit staging/preview URLs (such as `next.*` preview hosts).
