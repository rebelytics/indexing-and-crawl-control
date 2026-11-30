# Link audits — removal, internal-link reports, search-URL backlinks — reference for `indexing-and-crawl-control`

Load triggers: cleaning up broken or orphaned links; an unexplained 404 population; turning an internal-link quality report into tickets; a backlink export dominated by internal search URLs

Parent skill: **indexing-and-crawl-control** (core `SKILL.md`; CC BY 4.0 — Eoghan Henn and contributors), which carries the de-indexing framework and the index naming when to load this file.

## Contents

- Anchor text evaluation for link removal
- Odd 404 populations — find what generates them
- Turning an internal-link report into assignable work
- Backlinks to internal search URLs — classify by source evidence, not target pattern

---

### Anchor text evaluation for link removal

When cleaning up broken links (404s, orphaned pages, migration leftovers),
the decision isn't just "can we find a replacement URL?" — it's also "what
happens if we remove this link entirely?" The anchor text determines whether
unlinking (stripping the `<a>` tag and keeping the text) is safe:

1. **Anchor implies a destination** ("Learn more about these figures",
   "Read all reviews", "comprehensive guide to..."): Removing the `<a>` tag
   leaves dead text that doesn't make sense as plain text — it's a
   call-to-action that leads nowhere. The entire element (link + text +
   possibly the containing sentence or block) must be removed. Flag for
   human decision.

2. **Anchor is a standalone entity or term** ("Royal Society",
   "photosynthesis", "ISO 27001"): The text reads fine without a link. Safe to
   unlink — strip the `<a>` tag, keep the text.

3. **Anchor is a navigation label** ("Garden Tools", "Accessories",
   "View all"): Removing the link breaks the navigation intent. The
   element should be removed entirely, not just unlinked. Flag for human
   decision.

**Heuristic:** If the anchor text only makes sense as something you click,
removing the link breaks the page. This applies to migration audits,
link cleanup tickets, and any agent-generated fix instructions. Agents
(and junior SEOs) default to "unlink everything" — this framework prevents
creating worse UX while fixing technical issues.

### Odd 404 populations — find what generates them

Before cleaning up a large or strange population of 404s or server errors, look
for the generator; these patterns produce populations no single broken link
explains:

- **Malformed relative hrefs.** A link written without its scheme
  (`href="www.social.example/brand"`) or as a bare handle (`href="@brand"`)
  resolves relative to every page that carries it, so each page spawns its own
  404 URL — a spiral that grows with the site. Fix the href in the template.
- **Missing URLs answering 500.** A server that answers 500 instead of 404 for
  a missing URL turns dead links into server errors; request a made-up path
  before reading a 5xx count as an outage.
- **robots.txt answering 5xx.** A robots.txt that answers with a server error
  stops Google crawling the site; check its status first when crawling drops
  alongside an error spike.

### Turning an internal-link report into assignable work

A link-quality report ("internal links to noindex pages", "links to
non-self-canonical pages", inlink counts per URL) is a list of instances. Work
three steps before any of it becomes a ticket.

**1. Measure the top destination's concentration share before grouping
anything.** A site-wide count multiplies one templated decision by the number
of pages that inherit it, so the largest number in a crawl report is usually
the least informative one. The failure shape: a headline of 61,200 internal
links to noindex pages, of which 60,450 (98.8%) point at 15 URLs on one
third-party-hosted subdomain linked from the global header — one intentional
link, no fix, and the remaining ~750 links are the entire real finding. The
same host accounts for the identical count inside a second headline metric,
because its responses carry no canonical tag and "no canonical" is scored as
"non-self-canonical". Where one destination or destination host
dominates, separate it explicitly as an intentional/expected class and restate
the metric excluding it. Two recurring sources: a global-template link to a
deliberately non-indexable destination, and a destination that blocks the
crawler so its response carries neither canonical nor meta-robots and is
counted as a defect twice (see the responder-identity rule in `references/crawl-evidence.md` before
concluding either).

**2. Split dev work from editorial work by unique sources per destination.**
The report tells you source, destination and anchor text, but not the thing the
split depends on: whether the link is emitted by a template or typed by an
author. Page type is a poor proxy — editorial and navigation links live on the
same page types and reach the same destinations. The discriminator is
arithmetic on the report itself: aggregate rows by destination and compute
**unique source pages per destination**.

- **Template** (ratio in the thousands) — e.g. 54,000 links to 9
  destinations from 18,000 sources: a nav/footer block. Dev ticket; the fix is
  a handful of template strings.
- **Semi-structured module** (tens to hundreds) — dev ticket.
- **Authored** (≈1, or ≈1 per locale) — editorial backlog. The 1-per-locale
  shape deserves its own name: one authored link replicated across every
  translation of an article looks templated by raw count but is fixed in the
  source article, i.e. editorial work with a locale multiplier.

Use the ratio as the effort estimate in the ticket — it predicts effort where
page type does not. Where the crawler exposes the emitting element's component
class or XPath, prefer that as ground truth (a classification read off the
emitting element itself) and use the ratio as the fallback.

**Close the grouping with a coverage check.** Every emitting component in the
export maps to exactly one issue or to an explicit "ignorable" verdict; a
summary that files a minor emitter under the dominant one's issue leaves it
without an owner. A component's small share in a crawl sample is not its share
on the full site: a sample entered through popular pages under-represents the
long tail that listing pages and deep pagination expose.

**3. Constrain both endpoints before ranking anything "worst first".** Source
filtering to HTTP 200 is habitual; target filtering usually is not, and the
asymmetry is invisible until a row is inspected. The failure shape: sorting
~40,000 products ascending by inlinks-from-non-paginated-sources surfaces
exactly three with zero — all `410 Gone`, delisted products still linked from a
sale category's deep pagination with the anchor "Out of stock". Reported
unfiltered the finding is "three products are reachable only via pagination";
filtered to live targets it becomes "no live product is", the opposite conclusion, and the
one that redirects the analysis from *whether* pagination is a sole access path
to *how much* link equity depends on it. Removed pages, redirects and noindexed
targets belong out of the population, not at the top of it — and the top few
rows of any "worst" ordering get manually inspected before the number is
quoted.

**Principle:** the unit of a fix is not the link, it is the thing that emits
the link — so grouping by what a link points at produces tickets nobody owns,
while grouping by what emits it produces tickets with an owner and an effort
estimate. And in any ranking by deficiency, the extreme end is where the
population definition fails first: an unfiltered extreme is a claim about the
dataset, not about the site.

### Backlinks to internal search URLs — classify by source evidence, not target pattern

When a backlink export shows internal search URLs (e.g. `/search?query=...`)
as top link targets, the instinct is to treat them as one phenomenon
("these look spammy"). In practice the same URL pattern can be the target
of several distinct mechanisms at once, and a classification based on how
the target URL *looks* cannot tell them apart:

1. **External spam abuse (echo-page).** An open search page that reflects
   arbitrary query text back into the page is a free landing page for
   spammers — they link to a search URL whose query echoes their ad copy.
   The search page itself becomes the spam surface.
2. **Legacy organic links.** A minority of search-URL backlinks are
   genuine — e.g. an external blog that once linked a search URL as
   "buy here". These are real editorial links, not spam.
3. **Architectural artifacts.** Some external sites' own architecture
   links item names through to the shop's search URLs, producing
   search-URL backlinks as a structural by-product rather than intent.

**Method.** Before classifying search-URL backlinks for any purpose
(disavow, redirect-mapping in a migration, or a spam-surface argument),
sample individual backlinks and read the **from-URLs** per target. The
source URL distinguishes spam abuse from legacy organic from architecture;
the target pattern alone cannot.

**Two arguments this supports:**

- The echo-page abuse mechanism is a concrete argument for `noindex` on
  internal search pages plus masking the links (so the open search page
  stops attracting and reflecting spam).
- Because a minority of search-URL backlinks are legitimate, redirect
  decisions in a migration shouldn't blanket-drop them — check the
  sample first.

**Keep the backlink problem separate from the crawl/index problem.**
Backlink tools surface **external** links only. A site's own **internal**
search-linking architecture (its templates linking to search URLs) never
appears in backlink data — that's a crawl/indexing problem found by
crawling the site, not by reading its backlink profile. Don't let one
data source stand in for the other.

**Principle:** The same URL pattern can be a spam target, an organic link
target, and an architectural artifact simultaneously. Classification needs
source evidence per link, not pattern-matching on the target.
