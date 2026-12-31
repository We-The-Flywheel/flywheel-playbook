# Google Analytics 4 and its APIs

Operating standard for reading GA4 metrics per domain via the Data API, configuring properties via the Admin API and deciding when BigQuery export makes sense.

## Data API as the default path

The default path for all GA4 analytics is the GA4 **Data API**, queried per-domain using that domain's own OAuth identity.

```
GA4_DATA_API_BASE = "https://analyticsdata.googleapis.com/v1beta"
```

Aggregated outputs land in daily analytics warehouse tables (`ga4.daily_*`) to power reporting dashboards.

Every automated Data API client implements:

- Exponential backoff on 429 / quota errors.
- Sampling + thresholding detection (returned to caller for `daily_data_quality`) so sampled or thresholded numbers are flagged instead of treated as exact counts.

## Admin API and credential checks

Use the GA4 Admin API for configuration rather than reporting:

- Discover `property_id` from `measurement_id` (`G-XXX` -> `properties/123456789`).
- List/create key events (conversion events) and custom dimensions.

Verify live GA4 API access by confirming `runReport` on Yesterday/sessions returns 200.

## Why BigQuery export is opt-in

GA4 BigQuery export requires the destination GCP project to have a billing account attached. Across a multi-domain portfolio with isolated per-domain accounts, attaching shared or cross-linked billing undermines account separation: either way, the no-footprint architecture loses. Keep BigQuery export opt-in per property.
