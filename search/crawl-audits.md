# Crawl audits with headless Screaming Frog

Operating standard for repeatable technical SEO crawls, extended checks beyond default export tabs and honest reporting.

## Running headless crawls

Run a headless Screaming Frog crawl for SEO and technical issues with a prioritized fix plan. Headless works with **no X server** (no Xvfb needed, no `DISPLAY`).

## Respecting robots.txt on staging and production

SF respects `robots.txt` by default and there is **no CLI flag** to override it. On a staging site returning `Disallow: /`, a default crawl stops after one URL. Before overriding `robots.txt` via a custom crawl config, confirm you're authorised to crawl the site before overriding it, and never do this to a third party's production domain.

## Extended checks beyond default export tabs

The default export tabs cover status codes, titles, meta descriptions, headings, image alt text, canonicals and redirect chains. The default export tabs above do **not** cover structured data, Open Graph tags, sitemap validation or full accessibility audits:

- `--create-sitemap` generates a *new* sitemap from the crawl; it does not validate the site's *existing* one. Always fetch the live sitemap and diff it against the crawl to find entries in the sitemap that 4xx/5xx or redirect.
- `Images:Missing Alt Text` only covers one WCAG criterion. Run an axe-core scan on a representative page sample for broader accessibility checks.
- SF confirms titles/H1s *exist* and aren't duplicated; it doesn't judge whether they're good SEO copy.

## Measuring honestly

Don't claim performance numbers from a headless crawl unless Lighthouse, PageSpeed Insights or real browser timing actually ran. Mark unmeasured sections clearly as not measured.
