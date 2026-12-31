# Entities: one About page and matching profiles

Operating standard for establishing a clear, verifiable entity across a property's own site and its external public profiles so search engines and AI assistants can identify and cite it accurately.

## One entity home

Every brand, publication or person needs one canonical entity home page (usually `/about/`). That page is the single source of truth that declares:

- Exact canonical name, alternate names, and a one-sentence disambiguation line when other organizations share similar words.
- What the entity does, who operates or owns it, who edits or reviews its work, and how to contact it.
- Links to every official external profile controlled by the entity.

Do not scatter conflicting descriptions across pages or invent credentials, awards or founding dates that cannot be verified.

## Structured identity with JSON-LD

Emit clean `Organization` or `Person` structured data (JSON-LD) on the entity home page with a stable `@id` URI (for example `https://example.com/#organization`), matching the visible text word for word:

- Include `name`, `url`, `description`, `parentOrganization` (when part of a group), and `sameAs` listing verified external profile URLs.
- Reference that same `@id` from `WebSite`, `WebPage`, `Article`, and `Course` schemas across the rest of the site so every page connects back to one declared identity instead of spawning duplicate unnamed organizations.

## Corroboration and the sameAs loop

Search engines and AI answer engines raise confidence in an entity when independent third-party profiles state the same facts and link back to the entity home:

- Use the exact same canonical name, core summary, and official website URL across LinkedIn, GitHub, X, YouTube, Crunchbase, directories, and industry profiles.
- Close the corroboration loop: link from `/about/` to each official profile (`sameAs` plus visible links) and link from each official profile back to the canonical site.
- Audit third-party listings periodically so outdated descriptions, broken URLs, or name collisions do not dilute entity confidence.
