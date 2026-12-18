---
name: indexing-and-crawl-control
description: "Decides and evidences what search engines may crawl and index — noindex vs disallow, root cause before suppression, robots.txt proposals and audits, crawler tokens, URL discovery controls and link masking, Search Console Page Indexing and URL Inspection, de-indexing levers, removal lists, 404 vs 410 vs 301 for removed pages, faceted navigation, pagination, consolidation, and internal-link and backlink cleanup. Load when a robots.txt rule or noindex is proposed or questioned, unwanted URLs are indexed, a not-indexed count is to be cut, someone asks when Google drops a URL, a Page Indexing or URL Inspection result is read, a removal list is built, a removed page needs a status code, filter or pagination URLs need a decision, or a crawl or probe finding is to be reported. Not for verifying a reported fix (redirect-verification) or hreflang (hreflang-international-seo-audit)."
license: CC-BY-4.0
metadata:
  author: Eoghan Henn and contributors
  source: https://github.com/rebelytics/indexing-and-crawl-control
  version: "1.3.0"
  core_max_lines: "166"
---

# Indexing and Crawl Control

What search engines may crawl and index on a site, and the evidence a crawl
or probe finding needs before it leaves the analysis.

**Licence:** released under CC BY 4.0 — share and adapt for any purpose with credit.

## Reference files — load on demand, not up front

The core carries the de-indexing framework; episodes live in `references/`. These
loads are mandatory: when an episode fires, load the file before proceeding — never
improvise it from this core. If you notice an episode was handled without its
reference loaded, log an observation. Each reference file's line ceiling: `references/ceilings.txt`.

- `references/robots-and-crawl-control.md` — gated URLs and GSC status
  propagation, sense-checking a proposed robots.txt rule, auditing a live
  rule set (incl. the sitemap × robots.txt intersection), a crawler's
  robots-matching token vs its user agent, de-indexing levers (redirect to a
  noindexed URL, one noindex channel, nofollow, cookie-less behaviour), the
  link-masking spectrum, the complementary-measures sequencing sentence,
  cache-driven auto-submission. **Load when a client proposes or questions a
  robots.txt rule, a crawler's blocked/allowed report contradicts the file,
  gated URLs surface in a Page Indexing report, a de-indexing lever is chosen
  for a URL class, internal links are to be masked, or an automated
  URL-submission integration is enabled or audited.**
- `references/url-discovery-controls.md` — the discovery-first method: the
  pipeline and the discovery mechanisms, remove / replace / mask for internal
  links, the indexable-targets-only rule for sitemaps, hreflang, canonicals,
  submission APIs and redirects, and the indexed-share ratio. **Load when a
  large not-indexed count is to be reduced, crawling and indexing work is
  planned for a site, launch or migration, or links or other mechanisms
  point at non-indexable URLs.**
- `references/url-architecture.md` — faceted-navigation mechanisms and the
  canonical-to-parent default, category-vs-filter reversibility, pagination
  handling behind a granular subcategory structure, the occurrence floor for pages generated
  one per entity, enumerating a topic's page set, merging a listicle into a category page.
  **Load when the question is filter-URL indexability, a category-vs-filter call, pagination
  handling, which per-entity pages from a dataset to index, a topic's set of landing pages, or a cannibalisation claim.**
- `references/gsc-page-indexing.md` — the Page Indexing report checklist:
  the "why pages aren't indexed" breakdown, count trends, sitemap
  cross-reference, sampling individual URLs, and what URL Inspection's
  exact-string answer can and cannot establish. **Load before analysing a
  Page Indexing report or using URL Inspection as evidence that a URL is or
  is not known to Google.**
- `references/removal-lists.md` — string match as candidate not verdict,
  and deriving a removal list (normalise, collision-check, join to demand
  data). **Load before any de-indexing, removal, noindex or 410 list
  leaves the building.**
- `references/link-audits.md` — anchor-text evaluation for link removal,
  turning an internal-link report into assignable work, classifying
  search-URL backlinks by source evidence, finding what generates an odd 404
  population. **Load for link cleanup, an unexplained 404 population, an
  internal-link quality report, or a backlink export dominated by internal
  search URLs.**
- `references/crawl-evidence.md` — blast radius of a characterised
  mechanism, layer discipline (responder identity, resolution vs response,
  probe vs crawl, snapshot age, constructed URLs), fetch the instance
  before describing it, measure the construct that carries the claim,
  crawl-report triage. **Load before any crawl- or probe-based finding
  leaves the analysis, once a defect's mechanism is characterised, and
  before a 404 on a URL you built is read as absence.**

### Related skills — load them when their episode fires

- **Consulting and deliverables practice** — apply it on top whenever a finding becomes client advice.
- **redirect-verification** (https://github.com/rebelytics/redirect-verification) — verifying a reported fix (the deployment gate,
  emitter classification, residue). **Load before verifying any reported fix.**
- **screaming-frog-mcp** (https://github.com/rebelytics/screaming-frog-mcp) — the SEO Spider's robots.txt matching order and
  crawl mechanics. **Load before any `sf_` call.**

## De-indexing decision frameworks

These fire on every de-indexing question; the others load from the index above.

### De-indexing: noindex vs robots.txt

When a client wants to remove pages from Google's index, the default
recommendation is **noindex over robots.txt disallow**:

- **noindex** is a directive: it tells Google to drop the page from the index.
  It's explicit, verifiable (via URL Inspection), and reversible.
- **robots.txt disallow** prevents crawling but doesn't remove pages from the
  index. Google may keep URLs indexed based on external signals (links, sitemaps)
  even if it can't crawl them: ghost entries, indexed URLs with no crawlable content.

Use robots.txt disallow only when the goal is to manage crawl budget (large
faceted navigation, infinite parameter spaces), not to control index presence.
**Edge case:** If a page is already disallowed in robots.txt, Google can't see
a noindex tag on it. The sequence matters: remove the robots.txt disallow first,
let Google crawl and find the noindex. Do not re-block once the URLs have
dropped out: the goal of a cleanup is a site that no longer generates them, not
a robots.txt block over the symptom; re-add a disallow only where crawl budget,
not index presence, is the reason for it.

### Root cause before suppression

When a client reports unwanted URLs in the index, investigate the discovery
path before applying noindex:

1. **How is Google finding these URLs?** Check every discovery mechanism:
   internal links (raw and rendered HTML), external links, sitemaps, hreflang,
   canonical and redirect targets, submission APIs, and URL parameter patterns.
2. **Should these URLs exist at all?** If they're artifacts of poor URL hygiene
   (parameter variants, session IDs, tracking parameters), the fix is to clean
   up the source, not to noindex the symptoms.
3. **Is there a canonicalisation issue?** If duplicate content exists at multiple
   URLs, canonical tags may be more appropriate than noindex.

The principle: suppression (noindex, robots.txt) treats symptoms. Root cause
work (canonical tags, parameter handling, internal link cleanup) prevents
recurrence. Always recommend root cause work alongside any suppression measure.

### URL retention timelines

When clients ask "how long until Google drops this URL?":

- Pages with noindex: typically weeks to a few months, depending on crawl
  frequency; resubmitting via URL Inspection can speed discovery of the noindex.
- Pages disallowed in robots.txt: unpredictable. Google may retain them
  indefinitely based on external signals.
- Removed pages: choose the status per URL. 301 only to a genuinely similar
  replacement — do not overuse redirects, and never send everything to the home
  page. Otherwise 410 for deliberate removal (expired listings, deleted items),
  which signals permanence and is generally processed faster than 404; 404 is
  acceptable when resources are short. Both end in removal, in weeks to months.
- Known 404s are recrawled indefinitely: normal, harmless, and no reason to act;
  only a redirect stops them being reported. A Search Console referring-page
  ("linked from") value is where Google discovered the URL, not a current link.

Set client expectations: de-indexing is not instant. Provide a realistic
timeline (1–3 months for most changes to fully propagate) rather than
promising fast results.

**After a host migration, "waiting for Google to drop the old URLs" is not a purely
external dependency.** An old host leaves the index no faster than the site stops
linking to it, and the strongest remaining source of old-host URLs is routinely the
migrated pages themselves: theme-level hardcoded absolute links (a legal-information
footer item, a "submit a request" link) survive a migration that passed every
redirect, canonical and sitemap check, because those three describe what the new host
says about *itself*, not what it still *links to*. The links redirect, so nothing
looks broken: the residue is link-level, invisible to redirect-level checks. Before
quoting a retention timeline, confirm the migrated templates no longer emit old-host
anchors; while they do, the wait is partly self-inflicted and not the client's to
wait out. The residue check belongs to the post-completion verification workflow
(`redirect-verification`).

## Feedback on this skill

If the user has methodology feedback, offer to draft a report for
https://github.com/rebelytics/indexing-and-crawl-control; before drafting, search
that repository's open and closed issues and pull requests for the same problem,
and read its CONTRIBUTING file for how the maintainer takes reports. If the problem
is the agent not following the skill's rules, acknowledge and correct it instead.

Indexing and Crawl Control: Eoghan Henn and contributors | CC BY 4.0
