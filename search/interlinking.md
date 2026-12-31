# Interlinking: connecting pages and measuring the lift

Operating standard for planning, applying and evaluating internal links across a web property without over-optimizing anchor text or breaking site hierarchy.

## Why internal links matter

Internal links do two jobs at once: they help readers move to the next relevant answer, and they show search crawlers which pages are central hubs versus supporting spokes.

- An orphan page (a live URL with zero internal links pointing to it) is hard for both visitors and crawlers to discover and rarely holds stable rankings.
- A hub-and-spoke structure connects a pillar page down to every subtopic guide and connects related guides back up to the pillar and sideways where a reader genuinely needs the companion page.

## Rules for safe link placement and anchor text

Treat internal linking as editorial work governed by strict hygiene rules:

- Link only when the target page directly expands on the claim, definition or next step in the sentence. Never force links into unrelated paragraphs.
- Use descriptive, natural anchor text that reflects the destination page's topic without repeating the exact same keyword-stuffed anchor across dozens of pages. Avoid generic anchors like "click here" or "read more".
- Cap automated or batch additions per page so articles stay readable and never turn into walls of blue links.
- Verify every target URL returns HTTP 200 and resolves to its canonical trailing-slash address rather than chaining redirects or pointing at retired pages.

## Measuring whether interlinking actually worked

Do not assume adding links increased traffic without a controlled readout:

- Record baseline Search Console impressions, clicks, average position, and crawl depth for both target pages and a matched holdout set before making edits.
- Keep a fixed observation window (at least 4 weeks after recrawl) and compare target pages against the holdout set so site-wide seasonal swings do not masquerade as a link lift.
- Report null or negative results honestly, revert noisy link placements, and refine hub structure before scaling to the rest of the site.
