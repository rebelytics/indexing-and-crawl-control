# Robots.txt, crawl control and discovery — reference for `indexing-and-crawl-control`

Load triggers: a client proposes or questions a robots.txt rule; auditing a live robots.txt rule set; a crawler's blocked/allowed report contradicts your reading of robots.txt; gated or login-redirected URLs show up in a Page Indexing report; choosing a de-indexing lever for a URL class; masking internal links to URLs that should not be crawled or indexed; a recommendation pairs link masking with lifting a robots.txt block; enabling or auditing an automated URL-submission integration (crawler hints, IndexNow, sitemap pings)

Parent skill: **indexing-and-crawl-control** (core `SKILL.md`; CC BY 4.0 — Eoghan Henn and contributors), which carries the de-indexing framework and the index naming when to load this file.

## Contents

- Gated URLs, redirect chains, and GSC status propagation
- De-indexing levers — redirects, the noindex channel, nofollow, cookie-less agents
- Sense-checking robots.txt proposals
- Auditing an existing robots.txt rule set
- Interpreting crawler robots.txt behaviour — HTTP user-agent vs robots-matching token
- Link masking — a spectrum of discoverability
- Pre-empt "complementary measures" misreadings
- Cache-driven auto-submission inherits the origin's most permissive route

---

### Gated URLs, redirect chains, and GSC status propagation

When a URL is only accessible to authenticated users and logged-out/bot
requests are 3xx-redirected to a login page that is itself blocked in
robots.txt, two non-obvious patterns tend to surface:

1. **GSC classification propagates through blocked redirect chains.** When
   URL A 3xx-redirects to URL B and B is blocked by robots.txt, Googlebot
   can't follow the redirect to verify the destination — and GSC tends to
   label A as "Blocked by robots.txt" rather than "Page with redirect". The
   label doesn't match the actual intent, which makes the Page Indexing
   report harder to read.

2. **X-Robots-Tag on 3xx responses is the correct de-indexing lever for
   gated content.** Google processes `X-Robots-Tag` on any HTTP response,
   including redirects — explicit in
   [Google's robots-meta-tag docs](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag).
   Because Googlebot still crawls the source URL (only the redirect
   *destination* is robots.txt-blocked), a `noindex` header on the 3xx
   response is visible and processed. It migrates the source URL from
   "Blocked by robots.txt" to "Excluded by 'noindex' tag" in GSC without
   requiring any change to the redirect behaviour itself.

**Implementation caveat — verify the header actually lands on 3xx
responses.** Several common stacks (nginx proxy configs, WordPress plugins,
certain CDNs) only attach custom headers to 200 responses by default and
silently strip them on 3xx. After deployment, verify with:

```bash
curl -I https://example.com/gated-url
# Expect: HTTP/2 301 + X-Robots-Tag: noindex in the same response
```

**Pair suppression with root cause.** The noindex header is a signal; it
doesn't fix the discovery path. Also remove internal links to the gated
URLs and drop them from sitemaps. Both are needed.

**Expected outcome framing for the client:** URLs migrate from "Blocked
by robots.txt" to "Excluded by 'noindex' tag" in GSC over a few crawl
cycles — useful language for the consulting relay.

### De-indexing levers — redirects, the noindex channel, nofollow, cookie-less agents

- **A redirect to a noindexed URL de-indexes the source.** Google treats a URL
  that redirects to a noindexed URL as noindex, a redirected URL counts as not
  indexed, and recrawling a 301 is cheap. So an action URL (add to list,
  compare, sort toggle) can be taken out of the index by a redirect, with no
  robots.txt block hiding the signal. Action URLs are the narrow exception: other
  redirect targets stay indexable.
- **One noindex channel per URL.** Meta robots for HTML responses;
  `X-Robots-Tag` only where there is no HTML to carry it — redirects, PDFs,
  images. Never both on one URL.
- **Internal nofollow is not a crawl or index control.** It is a weak hint that
  may be ignored, and the URL stays discoverable. Use removal, masking (below),
  noindex or a redirect instead.
- **Check behaviour as a cookie-less user agent.** Crawlers such as Googlebot,
  and an SEO crawler on default settings, store no cookies, and a site can
  answer them differently from a browser session. Request a URL class with
  cookies disabled as well as in a browser before describing what it does.
  Invented example: a library catalogue's "reserve this title" URLs 302 to the
  loans basket for a browser session but 301 to the title page for a cookie-less
  agent, so the crawler sees a permanent redirect nobody configured on purpose.

### Sense-checking robots.txt proposals

When a client proposes a `Disallow:` rule — especially framed as "AI
crawlers are wasting crawl budget on our static assets" — run through
this checklist before agreeing or rejecting.

**1. Identify which proposed paths host render-critical JS/CSS.** Paths
like `/build/`, `/assets/`, `/bundles/`, `/_next/`, `/static/`, and
framework-specific outputs (Webpack, Vite, Next.js, Symfony Encore)
typically hold the JS and CSS Google needs to render the page. Blocking
them breaks rendering and the content extraction that depends on it.
Never agree to block these paths. The classification step must be
evidence-backed (see point 4) — reasoning from the path name alone is
weaker than 30 seconds of live DOM inspection.

**2. Distinguish content, analytics, and render assets.** For each
proposed block:

- **Content / render asset** — never block. Blocking breaks rendering
  and de-indexes content.
- **Pure analytics beacon** (RUM endpoints, telemetry pingbacks) — safe
  to block. `Disallow: /cdn-cgi/rum` and similar are reasonable.
- **Mixed / unclear** — verify before agreeing.

**3. Check whether "wasted crawl budget" actually means wasted cost.**
High request counts to a static asset are often healthy cache behaviour,
not a cost signal:

- **Hashed / fingerprinted filenames** (e.g., `runtime.3f9a1c2e.js`)
  indicate the bundle is immutable for the lifetime of that hash — CDN
  edge caches should serve nearly all requests without touching origin.
  Hundreds of thousands of requests to a hashed file are mostly cache HITs, not a
  bandwidth bill.
- If origin hits are genuinely the concern, the right lever is cache
  header verification (Cache-Control, max-age, immutable, CDN TTLs),
  not robots.txt.

**4. Verify render-criticality via live DOM inspection before
recommending any block.** Before rejecting a proposed block, 30 seconds
of browser inspection beats 5 minutes of path-name reasoning. Load the
homepage (or any representative template) and classify every same-origin
reference by path prefix:

```js
const refs = Array.from(
  document.querySelectorAll('[src], [href], [data-src]')
).map(e => e.src || e.href || e.dataset.src)
 .filter(u => u && u.startsWith(location.origin));

const byPrefix = refs.reduce((acc, u) => {
  const path = new URL(u).pathname;
  const prefix = '/' + (path.split('/')[1] || '');
  acc[prefix] = (acc[prefix] || 0) + 1;
  return acc;
}, {});

console.table(byPrefix);
```

The output — e.g., `/build/` serves 6 JS bundles, 2 CSS files, 1 logo; 11
references total — turns the recommendation from an assertion into
evidence the client can verify themselves.

**5. Redirect the client to the right tool for the real problem.**
Robots.txt is advisory and increasingly ignored by AI crawlers. For
Cloudflare-proxied sites, the actual levers for AI crawler cost
management are:

- **AI Crawl Control / Bot Management** — block or challenge specific
  AI crawlers at the edge.
- **WAF rules** — rate limit or block user agents.
- **Cache tuning** — make sure hashed assets are being served from the
  edge rather than origin.

Frame the response as "robots.txt won't solve this problem, but here's
what will" rather than a flat rejection.

**6. Cloudflare-specific robots.txt rules.** For any site proxied
through Cloudflare, Cloudflare's own documentation recommends a blanket
`Disallow: /cdn-cgi/` rule. Their
[/cdn-cgi/ reference](https://developers.cloudflare.com/fundamentals/reference/cdn-cgi-endpoint/)
states: "As a best practice, update your robots.txt file to include
Disallow: /cdn-cgi/." Rationale: crawlers sometimes surface /cdn-cgi/
errors in webmaster dashboards (harmless to rankings), and SEO crawlers
can mistakenly index /cdn-cgi/ URLs as site content. This is the one
Cloudflare path where the vendor explicitly endorses a blanket block,
so it's the default recommendation — not just `Disallow: /cdn-cgi/rum`.

**Principle for sense-checks:** When a client cites a vendor path,
check the vendor's own docs before relying on general reasoning.
Vendors often publish explicit robots.txt guidance for their reserved
paths, and that guidance is the authoritative source. General reasoning
("this is infrastructure, leave it alone") can easily be wrong when the
vendor has a specific recommendation.

### Auditing an existing robots.txt rule set

The checklist above sense-checks a *proposed* rule. A live `Disallow:`
list needs its own audit, because two failure modes only surface once
rules are in production.

**1. Classify every rule as path-pattern or parameter-pattern, and
evaluate any stated safety property separately per class.** Disallow
lists routinely mix the two, and a safety argument written for one class
reads as though it covers the whole list. Typical example: "every blocked
parameter is stripped by the canonical-URL builder, so no canonical URL
can be hidden by these rules" — sound for parameter patterns, and
structurally incapable of holding for a path pattern sitting in the same
block, which nonetheless inherits the reassurance.

**2. For every unanchored path pattern, ask what real content could begin
with that token — then test the rule against a sample of live content
URLs**, not only against the endpoint it was written for. A wildcard
written for an endpoint is a rule about a string, and any URL whose slug
happens to start with that string obeys it too. The failure shape: a prefix
wildcard intended for one utility endpoint also blocks every in-catalogue
product URL whose slug segment begins with the same ordinary word. Prefer
anchored rules (`$`, a trailing slash, a leading path segment that cannot
occur in content) or explicitly enumerated paths over prefix wildcards
whenever the token is an ordinary word likely to appear in titles and
slugs. Verify any "this rule is blocking real content" finding two
independent ways — a crawl report plus a second robots parser refusing the
live URL — before relaying it, since the claim is that a deployed rule is
wrong.

**3. Intersect the XML sitemap with the live robots.txt as a standing
audit.** Pull every URL from the sitemap index, evaluate each against the
live robots.txt with a real parser, and report the intersection as a
defect. The correct answer is the empty set, so any hit is a genuine
finding rather than something needing interpretation, and it costs one
pass over the sitemap. No standard tool surfaces this: crawl reports show
blocked URLs but not their sitemap membership, and sitemap validators
check syntax and status codes, not the requesting site's own robots rules.
The two artefacts are usually produced by independent code paths — sitemap
inclusion keyed off the application's indexability directive, robots.txt a
static file — so neither system can see the contradiction. Run the
intersection whenever a robots.txt rule is added or a sitemap generator
changes; those are the two moments the sets can silently start
overlapping.

Before endorsing a *replacement* rule, simulate it: run it with a real parser
against the real URL set it will govern, never reason from the pattern alone.

**Principle:** where a rule-set mixes pattern kinds, an invariant proven
for one kind gives no coverage to the others but reads as though it does,
which is what lets the unaudited rule survive review. And when two
artefacts encode the same policy through independent code paths, their
disagreement is invisible to both — the audit that catches it has to be
defined on the intersection, not on either artefact alone.

### Interpreting crawler robots.txt behaviour — HTTP user-agent vs robots-matching token

A crawler's HTTP user-agent string and the token it matches against
robots.txt groups are **separate concerns**, and tools may implement
non-obvious fallback chains between them. Before reasoning about why a
tool obeyed or ignored a robots.txt group, check the tool's documented
matching order rather than assuming it matches its own UA against the
file. Vendor docs beat general reasoning.

**Screaming Frog specifics** — its documented fallback chain from its own
token to `Googlebot` to `*`, and the blank Robots User-Agent setting that
simulates a generic crawler — are in the `screaming-frog-mcp` skill (https://github.com/rebelytics/screaming-frog-mcp;
`references/workflows.md`, "Which robots.txt group the SEO Spider matches").

**Two robots.txt semantics worth restating in this context:**

- **An empty `Disallow:` means allow-all — for that group only.** It
  doesn't loosen any other group.
- **Groups don't combine.** Per RFC 9309, a crawler matches exactly one
  group (the most specific applicable one) and ignores the rest. A
  permissive Googlebot group fully overrides a restrictive `*` group
  for any crawler that matches the Googlebot token.

This pattern generalises beyond Screaming Frog: any crawler or audit
tool may carry its own robots-matching token and fallback rules. When a
tool's blocked/allowed report contradicts your reading of the file, the
first check is the tool's documented matching order — not the crawl's
UA configuration.

### Link masking — a spectrum of discoverability

When internal links point at URLs that shouldn't be crawled or indexed
(internal search results, filter pages, login redirects), "masking" the
links is not a binary choice but a spectrum of discoverability. Reason
about each level explicitly:

1. **Plain href to the target** — fully discoverable; crawl budget spent;
   PageRank flows to the target.
2. **href to a robots.txt-blocked proxy redirect** (e.g. `/r/{id}` +
   `Disallow: /r/`) — blocked proxy URLs are discovered but never crawled,
   so no crawl budget is spent and the targets aren't reached. Residuals:
   known-but-blocked URLs pile up in GSC (possible URL-only indexing),
   PageRank flows into dead ends, and the elements remain crawlable links.
3. **Non-link element with an obscured id** — keep the redirect endpoint,
   drop the href: render a non-`<a>` element carrying an id in a data
   attribute and build the `/r/{id}` request in the click handler. An id
   alone isn't a parseable URL, so nothing crawlable/discoverable remains
   in source. Trade-offs to surface explicitly: no open-in-new-tab, breaks
   without JS.
4. **POST to the resolver** — the zero-leak escalation; nothing in source
   or request pattern resembles a fetchable URL.

At each step up the spectrum weigh: crawl budget vs discovery vs PageRank
leakage vs GSC report clutter vs UX cost (open-in-new-tab, no-JS users).

**The test every mask must pass: the target URL appears in neither the raw
nor the rendered HTML.** Moving the URL into another attribute is not
masking — a URL in `data-url` behind `href="#"`, or inside an `onclick`
handler, is still discovered sooner or later. The failure shape, from the
method's published case study (<https://www.rebelytics.com/improve-crawling-and-indexing-with-url-discovery-controls/>):
noindexed comparison URLs moved from `href` to `data-url` show up in Search
Console as "Excluded by 'noindex' tag", URL Inspection naming sibling pages as
referrers. Level 2 fails the test by design (the proxy URL is in the HTML);
level 3 passes only because the source carries an id, not a URL.

**Form-based masks — no JavaScript required:**

- **Filters:** replace the parameter links with one GET form — radio buttons
  or checkboxes for the values, a select for sort order, each submitting on
  change, and a `<noscript>` submit button as fallback. A filter URL exists
  only once the form is submitted.
- **A link into a form-driven page** (advanced search): a button that submits
  the existing form with one extra hidden field.
- **Non-indexable items on a listing page** (noindexed products): one hidden
  GET form per page with a resolver action (`/go`); each such item gets a
  submit button sending its id, and the resolver redirects to the item.
  Disallow the resolver as a safeguard (`Disallow: /go$`, `Disallow: /go?`).
  Indexable items keep plain links — users see no change, crawlers find only
  indexable item URLs.

**Weigh the costs per link before choosing whether and how to mask.** A
masked button cannot be opened in a new tab or copied by right-click, and
screen readers announce a button, not a link. Every mask adds complexity and
a failure point, so it suits teams with strong development resources.
Masking is not cloaking: users and crawlers get the same content; crawlers
are only not fed URLs they do not need.

**Consulting note:** when a collaborator (client dev) proposes a partial
fix — e.g. level 2 — the strongest move is a refinement that reuses their
mechanism (keep the endpoint, drop the href) rather than a
counter-proposal. It preserves their work and lands more easily.

### Pre-empt "complementary measures" misreadings

When a recommendation pairs discovery control with crawl/index directives
— e.g. masking internal links to a URL class while simultaneously asking
for its robots.txt block to be lifted so noindex can be processed —
technical stakeholders reliably read the two as contradictory ("you want
the block lifted but also want the links hidden?"). State the sequencing
explicitly and proactively: the measures are complementary, not
alternatives — lift the robots.txt block → let the noindex be crawled and
processed on already-indexed URLs → mask the links in parallel so no new
discovery occurs. One pre-emptive sentence saves a full clarification
round-trip; answering the pushback in a follow-up round costs days.

### Cache-driven auto-submission inherits the origin's most permissive route

Features that submit URLs to an indexing API on a *cache* event rather than a
*publish* event — CDN "crawler hints", plugin-based IndexNow, sitemap-ping
automations — fire on every cache MISS, an infrastructure event with no
relationship to content. Their blast radius is therefore set by the loosest
route on the origin, not by the publishing workflow. Before enabling one, or
when auditing one whose volume looks healthy:

1. **Enumerate routes that return 200 for arbitrary path segments** — download
   and file handlers (`/download/{id}/file/{any-filename}`), image resizers,
   catch-all slug routes, paths that tolerate any locale prefix. Every distinct
   string in such a segment is a new URL, a permanent cache MISS, and therefore
   a fresh submission. Percent-encoding recursion (`%20` → `%2520` → `%252520`
   → …) supplies an unlimited stream of them and makes the loop self-feeding.
2. **Check whether error responses carry cacheable headers.** A 404 served with
   `cache-control: public, max-age=…` converts every error into a submission
   event, because its initial fill is a MISS too.
3. **Measure composition, not volume** — share of HTML pages vs assets, and
   distinct files vs distinct URLs. A runaway integration's composition looks
   like 84% download URLs, 15% media assets, under 1% actual pages, with 240
   distinct files behind 910 submitted URLs.
4. **Treat "URLs submitted" as a cost metric, not a coverage metric.** High
   submission volume sitting alongside a report panel that lists real content
   pages as never submitted is the diagnostic signature of a runaway
   integration.

**Principle:** an automated submission trigger inherits its blast radius from
the most permissive route on the origin. Audit the origin's URL space before
enabling anything that submits automatically, and measure composition — not
volume — to tell a working integration from an amplifier.
