# indexing-and-crawl-control

Open-source skill that **decides and evidences what search engines may crawl and index on a site** — noindex vs robots.txt disallow, root cause before suppression, URL-retention timelines, robots.txt proposals and rule-set audits, crawler matching tokens, URL discovery controls and link masking, Search Console Page Indexing reports and URL Inspection, de-indexing and removal lists (noindex, 404, 410), faceted navigation, pagination and consolidation, internal-link and backlink cleanup, and the evidence discipline for crawl- and probe-based findings. Verifying a reported fix is the published companion [redirect-verification](https://github.com/rebelytics/redirect-verification); hreflang is the published companion [hreflang-international-seo-audit](https://github.com/rebelytics/hreflang-international-seo-audit). Load it into any MCP-capable AI agent (Claude, Cursor, Codex, n8n, etc.).

Part of the [Open Skill Library](https://github.com/rebelytics/one-skill-to-rule-them-all/blob/main/OPEN-SKILL-LIBRARY.md), the open-source agent skills maintained with Task Observer.

## When it triggers

When a robots.txt rule or noindex is proposed or questioned, unwanted URLs are indexed, a not-indexed count is to be cut, someone asks when Google drops a URL, a Page Indexing or URL Inspection result is read, a removal list is built, a removed page needs a status code, filter or pagination URLs need a decision, or a crawl or probe finding is to be reported.

## What this repo contains

- `SKILL.md` — the de-indexing decision frameworks (noindex vs robots.txt, root cause before suppression, URL retention timelines), the related published skills, and the pointer list for the reference files.
- `references/robots-and-crawl-control.md` — gated URLs and GSC status propagation, sense-checking a proposed robots.txt rule, auditing a live rule set, a crawler's robots-matching token vs its user agent, the link-masking spectrum, de-indexing levers (redirects to noindexed URLs, one noindex channel, nofollow, cookie-less agents), complementary-measures sequencing, cache-driven auto-submission.
- `references/url-discovery-controls.md` — the discovery-first method: the pipeline and the discovery mechanisms, remove / replace / mask for internal links, the indexable-targets-only rule, the indexed-share ratio.
- `references/url-architecture.md` — faceted-navigation mechanisms and the canonical-to-parent default, category-vs-filter reversibility, pagination handling behind a granular subcategory structure, enumerating a topic's page set, merging a listicle into a category page, the occurrence floor for pages generated one per entity from a dataset.
- `references/gsc-page-indexing.md` — the Page Indexing report checklist, count trends, sitemap cross-reference, sampling individual URLs, and what URL Inspection's exact-string answer can and cannot establish.
- `references/removal-lists.md` — string match as candidate not verdict, and deriving a removal list (normalise, collision-check, join to demand data).
- `references/link-audits.md` — anchor-text evaluation for link removal, turning an internal-link report into assignable work, classifying search-URL backlinks by source evidence, tracing odd 404 populations to what generates them.
- `references/crawl-evidence.md` — blast radius of a characterised mechanism, layer discipline (responder identity, resolution vs response, probe vs crawl, snapshot age, constructed URLs), fetch the instance before describing it, crawl-report triage.
- `references/ceilings.txt` — line ceilings for the reference files, read by the skill validator.
- `LICENSE` — CC BY 4.0.

## Install

Install the whole skill directory — `SKILL.md` and `references/` must travel together — into your MCP-capable agent's skills directory, following the client-specific path, and restart the client.

## Contributing

Open an issue or a PR at [github.com/rebelytics/indexing-and-crawl-control](https://github.com/rebelytics/indexing-and-crawl-control).

## Credits

- Original author: [Eoghan Henn](https://www.rebelytics.com) / [LinkedIn](https://www.linkedin.com/in/eoghanhenn)

## License

CC BY 4.0 — the licence text is in [LICENSE](./LICENSE): the full legal code, unmodified, as Creative Commons publishes it; the [human-readable summary](https://creativecommons.org/licenses/by/4.0/) says what it allows. Use it, fork it, adapt it, monetise it. Keep the attribution.

Copyright (c) 2026 Eoghan Henn / rebelytics.com
