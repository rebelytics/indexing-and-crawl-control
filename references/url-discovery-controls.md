# URL discovery controls — reference for `indexing-and-crawl-control`

Load triggers: a large "not indexed" count in Search Console is to be reduced or explained; planning crawling and indexing work for a site or a launch/migration, before choosing between robots.txt, noindex, canonical or redirects; deciding what to do with internal links (or sitemap, hreflang, canonical, redirect or submission-API entries) that point at non-indexable URLs

Parent skill: **indexing-and-crawl-control** (core `SKILL.md`; CC BY 4.0 — Eoghan Henn and contributors), which carries the de-indexing framework and the index naming when to load this file.

Source: Eoghan's published method,
<https://www.rebelytics.com/improve-crawling-and-indexing-with-url-discovery-controls/>.
It is the default approach for this skill; the sections below follow its structure.

## Contents

- Directives fight symptoms; discovery feeds the pipeline
- The discovery mechanisms
- Internal links — remove, replace, mask
- The remaining mechanisms — one target rule
- Measuring the result — the healthy ratio

---

### Directives fight symptoms; discovery feeds the pipeline

The pipeline is **Discovered → Crawled → Rendered → Indexed → Served**. robots.txt
stops compliant crawlers from crawling but not reliably from indexing; noindex and
canonical work only on crawlers that respect them; a redirect moves indexing to its
target. None of them stops a URL from being *discovered*, and every URL discovered
costs every crawler that finds it. So discovery control is the strongest lever and
comes first; directives are applied to what still gets through.

The goal is a site that is cheaper and easier to process for all crawlers, not a
better-looking report. Start from a full crawl **with JavaScript rendering** (links
appear in raw and in rendered HTML), and remember that "not indexed" in Search
Console is not "non-indexable": split the report by its reasons and against the crawl
before treating the count as the problem — some of those URLs are pages that should
be indexed.

Why discovery first pays: fewer URLs in the queue need fewer robots.txt rules;
canonicals are more likely to be respected when internal links stop sending crawlers
to non-canonical URLs; noindexed URLs stop being recrawled once they are no longer
rediscovered; new indexable content is crawled and indexed sooner in an unclogged
pipeline.

### The discovery mechanisms

Audit each one the site controls:

- **Internal links** — in raw HTML (crawl stage) and rendered HTML (render stage).
- **External links** — not controllable; control the signals on the URLs they hit.
- **XML sitemaps** — fully controllable.
- **hreflang annotations** — treated like links, found at crawl and render stage;
  routinely overlooked.
- **Canonical tags** — a canonical target can be queued for crawling.
- **Redirects** — a redirect target is queued when the source is requested.
- **URL submission APIs** — IndexNow (used by Bing, Naver, Yandex and Seznam, not
  by Google), often switched on in one click at a CDN and then forgotten.

### Internal links — remove, replace, mask

Deciding which internal links are crawlable is the most powerful and least used
control. Handle every crawlable internal link to a non-indexable URL one of three
ways, in this order:

1. **Remove** links nobody uses. Check click tracking first: a link users barely
   touch that serves no crawler purpose goes. A module that duplicates a clean link
   to an indexable page beside it goes too.
2. **Replace** the link with one to a valuable indexable page. Example: product pages
   linking category-like attribute values to blocked internal search results get an
   indexable landing page per value — self-referencing canonical, hreflang, sitemap
   entry — and link there; each is a new landing page for organic and AI search.
3. **Mask** what remains: keep it for users, take the URL out of the HTML. The
   methods, the test a mask must pass and its costs are under "Link masking" in
   `references/robots-and-crawl-control.md` (loaded per the core index).

Masking is not cloaking and does not replace directives: users and crawlers get the
same content, crawlers are just not fed URLs they do not need. A URL that is never
discoverable needs no robots.txt rule, noindex or canonical; one that users can still
reach — and so could attract external links — keeps them.

Measure it: compare two crawls of the same scope, before and after, on **crawlable
internal links to non-indexable URLs** (the source article's case study cut that count by 77%). Record
fixes deferred by a deadline as open, not done.

### The remaining mechanisms — one target rule

Every mechanism below may only point at **indexable URLs**: 200 (no redirect, no
error), not noindex, no canonical pointing elsewhere, not blocked by robots.txt.
Find violations with a full crawl, and set up monitoring that alerts when a rule
breaks.

- **XML sitemaps** — only URLs meeting the rule. Verify with a list crawl of the
  sitemap (practical below millions of URLs).
- **hreflang** — never point at a non-indexable URL, carry no hreflang on a
  non-indexable URL, and let indexable URLs reference only indexable alternates.
  Cluster mechanics are the `hreflang-international-seo-audit` skill's (https://github.com/rebelytics/hreflang-international-seo-audit).
- **Canonical tags** — point only at canonical URLs, which are indexable by
  definition.
- **IndexNow and other submission APIs** — submit only indexable URLs; check what
  is actually being submitted in Bing Webmaster Tools.
- **Redirects** — a redirect to a non-indexable URL gets an indexable target or the
  source returns 410. A non-indexable target is justified only in rare edge cases;
  if users need it, find a different solution for crawlers.
- **Domain migrations** — no blanket redirect rule even when paths are unchanged: it
  makes every old non-indexable URL discoverable on the new domain. Per URL, 301 to
  the exact indexable equivalent, else 410 with a page explaining the move that
  links to the new homepage only. Withholding Search Console's Change of Address
  keeps non-indexable paths off the new domain as well; weigh that against what the
  tool offers. The migration gates and their verification are the
  `redirect-verification` skill's (https://github.com/rebelytics/redirect-verification).

### Measuring the result — the healthy ratio

The metric is the **share of discovered URLs that are indexed** (indexed ÷ (indexed
+ not indexed) in the Page Indexing report), not the absolute not-indexed count.
Example from the source article: a migrated site went from about 10% to about 41%
while its indexed count grew by more than half; a site launched with these controls in place held a far
higher ratio than a sibling version without them. Compare versions on the ratio, not
on indexed totals — content parity differs between them. A healthy ratio saves
resources for crawlers and site owners alike.
