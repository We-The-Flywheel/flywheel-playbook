# Keyword research, SERP snapshots and cannibalization checks

Operating standard for keyword intelligence, SERP feature capture and running cannibalization checks before writing any new page.

## System of record and enrichment

Use a standalone content management, SEO tracking, and keyword intelligence platform as the single system of record for which page owns each keyword.

- Pull batch SV, KD, CPC via DataForSEO and recalculate priority scores after each enrichment run.
- DataForSEO uses HTTP Basic auth (`base64(user:pass)`). Endpoints live under `https://api.dataforseo.com/v3/`.
- Uses SERP API (Advanced) for PAA, Related Searches, Featured Snippets, AI Overview so FAQ and answer sections match live queries.

## Location keyword research and dry runs

For location-based sites, keep a dedicated location-research workflow that owns keyword templates and materialization, DataForSEO SERP capture and People Also Ask models.

Dry runs only read the supplied database and mapping. They do not construct an API client, write files or mutate the database.

## Cannibalization pre-check

Two pages targeting one intent split authority and rank neither. Run the cannibalization check before drafting any new page:

- `SHARED PRIMARY (BLOCK)`: another non-retired page on the same site already owns the same primary keyword.
- `SERP SELF-OVERLAP (BLOCK)`: the latest SERP snapshot for the primary keyword already shows two or more URLs from the same domain.
- `INTENT MISMATCH`: advisory warning when the primary keyword's measured `search_intent` disagrees with the planned page type.
