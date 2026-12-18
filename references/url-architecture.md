# URL architecture — facets, pagination and consolidation — reference for `indexing-and-crawl-control`

Load triggers: filter or faceted URL indexability; a category-vs-filter decision; canonicalising or removing paginated views; a listicle competing with a category page for one head term; reviewing a client's set of landing pages for one topic, or a cannibalisation claim between named URLs; pages generated one per entity from a dataset (authors, experts, venues) and which of them to index

Parent skill: **indexing-and-crawl-control** (core `SKILL.md`; CC BY 4.0 — Eoghan Henn and contributors), which carries the de-indexing framework and the index naming when to load this file.

## Contents

- Faceted navigation indexability
  - Reversibility — category vs filter is not a one-shot decision
- Pagination handling is only safe behind a granular subcategory structure
- Pages generated one per entity — index from an occurrence floor
- Reviewing a topic's page set — enumerate before analysing the named pages
- Consolidation: merging a "top-10" listicle into a category page

---

### Faceted navigation indexability

Faceted navigation (filter URLs on category/listing pages) is a distinct
URL class with its own idiomatic patterns. The general
"noindex over robots.txt" guidance in the core `SKILL.md` applies to one-off
de-indexing; for faceted nav, the right mechanism depends on whether
the filter URL should consolidate signal back to its parent category,
get out of the index, or be hidden from crawlers entirely.

**Four common mechanisms with their trade-offs:**

1. **Canonical to parent unfiltered category** — the most common
   pattern in Prestashop, Shopify, WooCommerce. Filter URLs are
   crawlable, signal consolidation flows back to the parent, and
   no separate index entries get created (assuming Google honours
   the canonical). Risk: Google can ignore canonicals it disagrees
   with, particularly when filter URL content is substantively
   different from the parent (very different product set, very
   different user intent).
2. **Noindex on filter URLs** — works, but less common in
   e-commerce. Removes filter URLs from the index, but Google still
   has to crawl them to see the noindex tag. Combines well with
   "no internal links + sitemap exclusion" as belt-and-suspenders.
3. **Robots.txt disallow on filter URL patterns** — only
   appropriate when crawl budget is genuinely the constraint. Has
   the same failure mode as elsewhere: if filter URLs are already
   indexed via external links, Google can keep them in the index
   because it can't see the noindex/canonical.
4. **No internal links + sitemap exclusion** — minimises
   discovery. Useful as a complement to canonical or noindex,
   not a standalone strategy.

**Default recommendation: canonical-to-parent.** Filter URLs are
usually variants of the parent category that share product overlap;
the canonical correctly expresses "this is the same conceptual page,
just filtered." Reach for noindex only when the filter URL content
diverges enough that Google would reasonably reject the canonical, or
when the filter is creating genuine duplicate-content problems the
canonical isn't resolving.

**Match the existing pattern on the client's stack.** When the dev
team has already implemented one mechanism on a sister site or
another site in the same group, reuse that pattern unless there's a
strong reason not to. Consistency matters for the dev team's mental
model — sending a different recommendation than what's already in
production produces friction with no upside.

**The "is X indexable?" question is distinct from "should we
de-index page Y?".** General de-indexing guidance (noindex vs
robots.txt) applies to the latter; faceted nav indexability is the
former. Don't conflate them in client communications — clients often
ask "what about all these filter URLs?" and the answer is usually
not the same as the answer for one-off de-indexing.

#### Reversibility — category vs filter is not a one-shot decision

When advising on whether a given attribute combination should live as
a dedicated category or as a filter, surface the reversibility of the
decision upfront. Clients often experience this as a high-stakes
permanent commitment ("we have to decide forever"); in practice it's
reversible:

- **Upgrade path: filter → category.** A filter URL with demonstrated
  demand can be promoted to a proper category later. Demand signals:
  search volume on the matching query, organic traffic landing on the
  filter URL, internal demand from PPC or onsite search, sales
  performance on the filter set.
- **Downgrade path: category → filter.** A thin category that fails
  to materialise demand can be demoted to a filter, with a 301 from
  the old category URL to the parent and the filter applied (or to a
  closer better-performing category).

**How to use the framing:** in client-facing replies on this kind of
decision, name the reversibility explicitly. "Start with X, upgrade
to Y if demand emerges" reads as a sensible default; "decide between
X and Y now" reads as a fork the client has to commit to. The first
framing reduces decision paralysis and accelerates getting to a
working baseline.

This reversibility framing generalises beyond category-vs-facet calls
— most e-commerce taxonomy decisions, most schema implementation
choices, and many indexing-strategy calls can be framed as
reversible defaults rather than permanent commitments. When clients
seem stuck on a decision that feels high-stakes, check whether the
decision is actually reversible; if it is, say so.

### Pagination handling is only safe behind a granular subcategory structure

Pagination canonicalisation or removal (e.g. canonicalising or noindexing
`?p=` views) is a crawl/index fix that **removes URLs from the index** — so
before recommending it, evaluate its second-order effect on the internal-link
graph. **Never** recommend canonicalising or removing paginated views without
first verifying that every product detail page (PDP) remains internally linked
once pagination is gone — ideally from a leaf subcategory whose page 1 holds
all of its products.

**Safe sequence — guarantee reachability, then prune:**

1. **Crawl excluding pagination links**, then diff against the full PDP
   inventory to find PDPs that are *only* reachable via pagination
   (pagination-orphaned PDPs).
2. **Design demand-backed leaf subcategories** so every PDP sits in at least
   one. Use a minimum product floor (~6–8) to justify a page, but keep each
   subcategory small enough that page 1 = all of its products.
3. **Only then apply pagination handling.** Once subcategories make PDPs
   pagination-independent, self-canonical paginated pages often suffice and
   canonical-to-page-1 becomes optional/lower-priority — note that
   canonical-to-page-1 is frequently ignored by Google anyway, because the
   paginated pages carry different content.

**Watch for** existing subcategories that themselves paginate deeply, and
infinite-scroll listings that hide deep PDPs from crawlers entirely — both
reinforce that the subcategory layer is the real fix, not the canonical
directive.

**Bonus upside:** curated subcategories rank for new head terms
(faceted-SEO upside), so they need index governance — only curated,
demand-backed facet combinations should be indexed.

**Principle:** a crawl/indexing fix that removes URLs from the index must be
evaluated for its second-order effect on discovery and the internal-link graph.
The safe order is "guarantee reachability, then prune" — never prune first.
Architecture is the durable fix; canonical/noindex directives are downstream
levers.

### Pages generated one per entity — index from an occurrence floor

A template that emits one page per entity in a dataset of third-party data
(one per author, expert, venue, any "one page per X") makes pages that exist
because a row exists. Such a page earns indexing through independent
occurrences of the entity, not through existence:

1. **Index only above a floor.** The default is two or more independent
   occurrences (appearances, publications, listings; past and announced count
   together); demand for the entity's name is an alternative trigger. State
   the floor in the advice. It is this page type's counterpart of the
   subcategory product floor above: count occurrences, not listed items.
2. **Below the floor, keep the entity out of the index.** Either no standalone
   page (the entity appears only on its parent pages), or a page with noindex,
   left out of the XML sitemap and not linked crawlably from indexable pages.
3. **Evaluate the floor from the data, never by hand.** The template reads the
   occurrence count, so a page becomes indexable and enters the sitemap when
   its qualifying occurrence arrives.
4. **Size the section against the site before launch.** Compare the pages the
   generator would make indexable with the site's existing indexable pages,
   and say so in the advice: when the generated set rivals the existing site,
   the floor decides the site's quality profile more than any single page does.
5. **After launch, read the indexed share.** Check what share of the section's
   URLs Search Console's Page Indexing report counts as indexed.

For example, a recipe site that generates one page per contributing chef keeps
a chef with one recipe on that recipe page only; the chef's second recipe makes
the chef page indexable and adds it to the sitemap without anyone touching it.

### Reviewing a topic's page set — enumerate before analysing the named pages

A client's list of pages for a topic — "these are our seasonal campaign
pages", "these two URLs cannibalise each other" — is the set they think
about, not the set
the search engine ranks. Before analysing the pages named, enumerate the
topic independently, along two axes:

1. **Pages.** Grep the sitemaps for the topic's vocabulary, and pull the
   domain's ranking keywords from a rank tracker filtered by a URL regex or
   a keyword regex over the topic. Report every unlisted page that ranks for
   the topic's queries as part of the cluster — the consolidation case
   usually lives there. For a **seasonal** topic, establish which page won
   the previous season, not only who ranks today: off-season positions say
   little about who wins in season. Where click data exists (Search
   Console), per-page query clicks over the whole season window settle it.
   A dated ranking snapshot is one sample of a moving assignment — report
   it as one, never as the season: a page that leads a tracker on a peak
   date can take almost none of the season's clicks. Where only ranking
   data exists, pull several dates across the peak and label the result a
   ranking reading, not a click outcome, before any consolidation advice
   rests on it. Dated pulls still surface competing pages the client never
   listed. The same pass justifies a page's place in the cluster with data
   (its demand peak coincides) rather than by theme.
2. **Markets.** On a multi-market site with stable page IDs, a client's
   example names the URLs they looked at, not the market where the problem
   lives. Check every market version of a named pair before reporting "not
   confirmed": the pattern can be absent on the domain the client quoted
   and exactly as described on two sibling markets of the same page IDs.

State in the write-up which pages and markets were enumerated and how, so a
reader can see the cluster was derived rather than accepted. Then apply the
consolidation rule below to the full set.

### Consolidation: merging a "top-10" listicle into a category page

Where a "top 10 X" listicle outranks the category page for a commercial head
term, the cannibalisation default is to **merge the editorial asset into the
category page and 301 the old URL** (a true consolidation) rather than just
de-optimising the blog post. De-optimising alone leaves two competing URLs;
only a true merge ends with one URL serving the intent.

**Gate the merge on a per-term intent check:**

- **Pure-commercial head term** → merge confidently.
- **Mixed / informational head term** (the SERP carries dictionaries,
  Wikipedia, Reddit, or editorial results) → the merged page may not stay
  ranked if it reads as a pure product listing page (PLP). Keep an editorial
  element on the merged page, or a linked guide, so the content type the SERP
  expects is preserved.

**Above-the-fold layout:** a curated top-picks product strip up top, with the
expandable/below guide copy beneath, so the editorial content doesn't push the
products down and hurt PLP conversion.

**Caveats:** it must be a TRUE merge — redirect and de-optimise the old URL —
or you create two competing URLs and worsen the cannibalisation. And it is not
a substitute for page-strength work where the category already ranks but is
stuck on page 2.

**Principle:** consolidation only helps when it ends with ONE URL serving the
intent. Before collapsing two URLs, confirm the surviving URL's content type
matches the SERP's expected intent.
