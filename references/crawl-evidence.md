# Crawl and probe evidence — layers, instances, constructs — reference for `indexing-and-crawl-control`

Load triggers: a crawl or probe finding is about to leave the analysis; a defect's mechanism has just been characterised; a finding rests on a URL you constructed; triaging a crawl export's artefacts

Parent skill: **indexing-and-crawl-control** (core `SKILL.md`; CC BY 4.0 — Eoghan Henn and contributors), which carries the de-indexing framework and the index naming when to load this file.

## Contents

- Blast radius — enumerate a mechanism's other symptoms once it is characterised
- Layer discipline — what a signal can and cannot establish
- Fetch the instance before describing it
- Measure the construct that carries the claim
- Verifying a reported fix — owned by redirect-verification
- Crawl-report triage — known ignorable artifacts

---

### Blast radius — enumerate a mechanism's other symptoms once it is characterised

A write-up names the symptom that prompted the investigation and stops there. The
other behaviours the same mechanism produces then surface later as separate
problems, each investigated in whatever workstream happens to meet it — and each
investigated in the wrong place, because the workstream that meets a symptom
frames it. The failure shape: an asset route of the form `/download/{id}/file/{name}`
matches on the id and returns 200 for any value of `{name}` and any locale
prefix. It is diagnosed and documented as the cause of an unbounded crawl space
(that symptom is covered under "Cache-driven auto-submission inherits the origin's
most permissive route" in `references/robots-and-crawl-control.md`). The same mechanism then produces two more, both
presented as unrelated: a URL indexed under a translated filename serves the
untranslated document to searchers in that market, and a link pasted into a ticket
tracker is truncated by the autolinker yet still resolves when clicked. Without the
route's behaviour already known, the first is investigated as a
translation-workflow bug and the second as a tracker rendering quirk.

So once the mechanism can be stated, **enumerate the observable behaviours it can
produce and put them in the write-up**, not only the one that prompted the work. A
permissive layer earns the enumeration more than most, because the wrong request
still succeeds: anything that makes malformed input work removes the feedback that
would have surfaced the malformation, so its symptoms disperse into unrelated
workstreams instead of clustering into one. The tell runs in the other direction
too — a symptom reported as "it works but it looks wrong" is usually a permissive
layer covering a genuine upstream defect, and is traced to a mechanism rather than
accepted as cosmetic. (On the deliverable side, that pair of symptoms is
prevented by percent-encoding every URL copied from a console or tool export.)

**A permissive route's URL data is not an inventory of what it serves.** Where
identity lives in one path segment and the rest of the path is decorative, every
crawl log, submission log and index export over that route is a list of fabricated
names over a much smaller set of real files — thousands of URLs across a few
hundred assets, with the true asset names nowhere in the URL data, which also
makes the library look unauditable. Two cheap probes recover what the URLs threw
away:

- **Read the real names off the response.** A HEAD request carrying an arbitrary
  filename still returns the server's own
  `content-disposition: filename*=utf-8''<real name>`. Deduplicate the log to
  distinct ids, HEAD each one at modest concurrency (5–8), and decode the header:
  an unbounded URL list becomes a finite, correctly-named asset inventory.
  `content-length` comes free as a fingerprint — identical sizes repeating across
  many ids expose a deleted-asset placeholder being served as 200 rather than
  404.
- **Walk the identifier space around any cluster.** Sequential ids are usually one
  upload session, so a finding at id N tends to have siblings at N±k. Sweeping
  the surrounding range can surface a whole block of related documents the
  original log never contained. Report coverage accordingly: a log is a sample of what
  was crawled, never a census of what the route serves — say so explicitly.

The converse failure, two workstreams holding halves of the same decision and
neither carrying the other's evidence, is under "Derived removal lists" in `references/removal-lists.md`.

**Principle:** a defect's blast radius is a property of its mechanism, not of the
workstream that happened to find it, so naming the full symptom set once is
cheaper than re-diagnosing each symptom from scratch wherever it next appears —
and far cheaper than diagnosing it in the wrong place. Where the mechanism
discards information, ask what the *response* reveals that the request does not;
headers frequently carry the canonical identity the URL threw away.

### Layer discipline — what a signal can and cannot establish

The recurring failure in crawl and probe work is substituting a signal from one
layer for a claim about another. The cheaper signal is always the tempting one,
and it is most tempting exactly when the right one is blocked, slow or
sample-based. Before a finding leaves the analysis, name which layer it was
measured at and which layer the claim is about. Four instances that keep
recurring:

**Responder identity before indexability.** A crawler records what answered,
not what was asked for. Before accepting a `noindex`, a missing canonical or a
4xx on any host the crawler does not control, verify the response came from the
destination and not from an interposed WAF/CDN challenge. The failure shape:
some 48,000 internal links recorded as pointing at 403 pages carrying
`noindex,nofollow` with no canonical — a coherent, plausible "deliberately
non-indexable support site" story that survives review and is reported as
no-fix. The attributes are the interstitial's own: `server: cloudflare`,
`cf-mitigated: challenge`, a body titled "Just a moment…" carrying the noindex.
The real pages redirect, which the site owner can see in Search Console because
the search engine is allowlisted and never meets the challenge. The check is
one request reading *headers*, not status. Two things make it hard to catch:
the challenge is applied on IP/fingerprint rather than user agent (browser UA,
search-engine UA, crawler UA and bare curl all return the identical 403), and the fabricated
attributes are exactly the ones a genuinely non-indexable page would have. The
arithmetic tell is available in the report — a robots-tag value distribution
that sums precisely to one host's link count means one response is being
replicated, not many pages agreeing. For triage: this is a crawl-access defect
to fix (allowlist the crawler, or scope the host out) *before* the finding can
be classified at all, and expect the class to reappear under a different
heading once access is restored rather than disappear.

**Resolution identifies the responder; only a response reveals the answer.**
Matching A records, a CNAME into a vendor's zone and a shared certificate all
establish that a vendor serves a branded hostname (help centre, status page,
community forum, docs, careers site). None of them distinguishes "serves 200"
from "301s to the vendor's own domain". The failure shape: byte-identical A
records inside the vendor's registered range are read as proof of a working
host mapping, and the recommendation built on it steers the site owner away
from asking why the URL redirects — while Search Console shows the branded URL
as "Page with redirect" with the Google-selected canonical on the vendor
hostname. Host mapping exists in DNS and is reversed in the product's own
settings, so every internal link to the branded host is a cross-host redirect
and all consolidation accrues to the vendor's domain. Where the origin cannot be
fetched directly, use substitutes that still carry response-level evidence — a
Search Console URL inspection on the branded host (indexing status,
Google-selected canonical, referring pages), or a live check from an
unchallenged network — never an infrastructure signal.

**A probe tests existence; a crawl tests usage.** A live URL sweep cannot
confirm, extend or contradict a crawl's link-level finding, because the two
measure different populations. The failure shape: crawl data shows internal
links to redirecting URLs concentrated in three of twelve locales; requesting
the same paths directly on all twelve returns 301s from ten, and the obvious
reading — "the defect is nearly site-wide, the crawl under-reported" — is
wrong. The legacy alias *exists* on every non-English locale, correctly; only
three locales' templates point at it. Use a sweep to characterise the
destination (does the alias exist everywhere, does it resolve, where does it
land) and the crawl to establish incidence (what links to it, from how many
pages). Name the reconciliation check: a sweep returning materially more hits
than the crawl's distinct-destination count is the two populations diverging as
expected, never a reason to revise incidence upward. The sweep is still worth
running as a **control**: proving the aliases and redirects are universal
localises the defect to what three templates emit, which changes the ticket
from "fix the redirects" to "fix the templates". State in the deliverable which of
the two questions each number answers.

A probe's negative result needs the same discipline. A URL you built — a
template or page-type existence test, a category page, a profile path, a
sitemap location — tests your guess at the site's URL vocabulary, not the
site, so a 404 on it counts as "this does not exist" only after a positive
control on the same pattern: fetch the same shape for a value known to exist
and confirm it returns 200, one extra request, before the negative is written
up. Where the site publishes an index of that page type (a hub page, a
sitemap, a category list), enumerate it and read membership off the index
instead of probing. The failure shape: a page type probed at `/brands/<name>`
and recorded as absent, on a site that publishes every brand page at
`/brand/<name>/` — the check could only ever return 404, so it reached its
conclusion by a route that could not have falsified it, whether or not the
conclusion was true.

**Snapshot age is a rival explanation for every sitemap/crawl mismatch.** A
crawl compares two observations taken at different moments, so a discrepancy
measures both the defect and the elapsed time. The failure shape: 85
redirecting and 6 noindexed URLs in a sitemap sample, reported as generation
defects, all 91 trace back to drift — the catalogue's slugs embed volatile
metadata that a supplier feed rewrites constantly (most eligible items modified
within a week) and a rolling indexability window moves a fraction of URLs into
noindex each week, while the sitemap is generated live per request through the
same indexability decision that renders the meta robots tag, so it cannot
contain a bad URL at generation time. Controls to build in: fetch the sitemap and crawl
its URLs in the same pass and record the elapsed time between them; on any
mismatch, re-fetch and re-test those specific URLs immediately — if the count
collapses and a *different* set of URLs appears, it is drift, not a defect. Ask
the site owner for the catalogue's churn rate and the size of any rolling
indexability window, and compare the observed mismatch rate against the
population rate they imply. On a churning corpus, the churn rate is the null
hypothesis the finding has to beat. State the control in the report so the
developer does not have to construct it to disprove you.

**Principle:** infrastructure evidence, availability evidence and stale
evidence are all easier to obtain than the response-level, usage-level,
current-state evidence a finding actually claims — which is why they get
substituted under access pressure or time pressure. Any claim about what a URL
*is* — canonical, redirect, indexable, linked — is a claim about a response
observed now, so establish who answered, and when, before interpreting what
they said.

### Fetch the instance before describing it

Layer discipline has a general form: before asserting what a specific artefact
*is* — a page's type, a link's emitting component, a host's behaviour — obtain
the artefact itself (fetch the page, parse the document, read the response)
rather than reasoning from a correlated signal. Four instances of the same
failure:

- **Character proximity in serialised HTML read as DOM containment.** Iterating
  substring occurrences of a component class and scanning a fixed character
  window forward for a matching href attributes a link to menu component A when
  it belongs to component B — and A is a real component emitting a real,
  correct link elsewhere on the page, so the wrong attribution is plausible
  and ships as a *precise* fix location, whose precision is exactly what gets
  it acted on. Serialised HTML has no notion of containment, and a character
  window silently crosses element boundaries — worst in densely nested
  navigation markup, which is also the most common target. Parse the DOM,
  locate the anchor, and read the class from the anchor's own attributes,
  walking up the parsed ancestor chain only if the anchor carries none.
  Cross-check: run the same lookup across sibling locales or templates and
  confirm the identifier maps to the *same semantic element* everywhere — an
  identifier that names one component in three locales and a different one in
  the fourth is the signature of a proximity artefact, not a real difference.
- **A URL's shape read as its page type while the dataset carried a page-type
  column.** A link target is described as a category because its URL matches
  the site's category shape; the crawl rows already carry a page-type field
  for both endpoints of every link, and it says the target is content, which a
  fetch confirms in one step (Article JSON-LD, headline, author, dated). URL
  shape is the weakest available signal — below the dataset's own column and
  below the page's structured data — because sites routinely route editorial
  and commercial pages identically. The mislabel misdirects the work, not just
  the prose: "a category was replaced by a category" describes a taxonomy
  change, "an article's URL changed" describes a stale reference, and they
  imply different fixes. Before describing any URL's page type in a
  deliverable, check whether the dataset already classifies it, and read that
  field.
- **DNS records read as proof a host served content** — it served a redirect
  (see "Resolution identifies the responder" above).
- **A live-URL sweep read as evidence of what links to those URLs** (see "A
  probe tests existence; a crawl tests usage" above).

State the classification's source in the working notes ("segment column",
"fetched and read the schema type", "parsed anchor attributes") — never leave
it implicit.

**Principle:** inference is what you reach for when the answer is absent, and
the failure mode is reaching for it when the answer is present but unread — in
a column nobody opened, or one fetch away. A plausible inference from a
correlated signal never announces itself as a guess, so ask what the artefact
itself asserts before asking what the signal suggests: prefer response-level
channels over infrastructure-level signals, and the dataset's own
classification over re-derivation.

### Measure the construct that carries the claim

Companion to the rule above, for the reporting side: four ways a cheap textual
measurement silently substitutes for the quantity the decision actually turns
on. All four produce well-formed, stable numbers, which is what lets them
ship.

**A selector's match count comes from parsing, never from substring
frequency.** A count offered in support of a selector decision must come from
parsing the document with that selector, not from searching its source text.
The failure shape: a class name "appearing 24 times" in raw HTML is read as 24
matching elements that would overcount an article body, steering the choice
toward an 8-occurrence alternative — parsed, the first selector matches exactly
**one** element containing the entire 2,900-word body while the alternative
matches seven navigation blocks totalling 190 words. Report the node count, and for
text-extraction decisions the per-node word distribution too, since one large
node and many small nodes are the two cases that need distinguishing and a
bare total hides which one you have. Note that CSS-class matching is usually a
substring predicate (`contains(@class, X)`), so a class-name count is doubly
unreliable: it over-counts in the source *and* can over-match in the parse —
different errors needing separate checks.

**Reachability is tested at anchor level, not by id substring.** Any check of
whether an item is linked from a listing page must match the anchor — the
pattern must include `<a` and `href=` — because modern listing templates ship a
JSON/dataLayer payload that mentions far more ids than the grid links.
The failure shape: 90 id substring matches on a page carrying 48 product
anchors; the substring test places one product on pages 2, 3 *and* 4 of a
stable-sorted four-page category, while the anchor test returns zero on every
page — the item is not pagination-hidden but linked from nowhere in its own
category, a different problem with a different fix. Cross-check: count product anchors per
page against id substring matches; a large gap means the test is reading the
payload. And treat an arithmetically impossible result as a measurement fault,
not a site fault — impossibility is the cheapest error signal available, and
it is absent from every plausible wrong answer, so re-examine the method
before hypothesising about the site.

**Key selectors on semantic attributes, never on presentation — the
exceptional member is usually the subject.** In an investigation, the item
under investigation is disproportionately likely to be the structurally
exceptional one — it is new, or different, which is why it is being checked —
so a selector built from a presentation detail shared by the established
members (icon class, image path, colour, position) is selectively blind to it
by construction. The failure shape: selecting a country switcher's entries by
their flag images returns 18 well-formed entries, stable across pages and
domains, and the one entry it drops is the newly launched international domain
the whole check exists to find — rendered with a globe icon because it has no
country. A semantic selector (`a[rel~="alternate"][hreflang]`) finds all 19.
Two rules: key on `rel`, `hreflang`, `role`, ARIA or the component's own
container; and validate the selector against an independent count of the
population — the annotation set in `<head>`, a published list of markets, the
raw markup of one page read directly — because a selector returning n−1 looks
exactly like one returning n. Silent incompleteness is more dangerous than
emptiness: zero rows invites suspicion, a nearly complete result suppresses
it, and re-running on more instances of the same template feels like
corroboration while testing nothing.

**A heuristic span measurement is read on one instance per side before its
contrast ships.** Any page metric built from a stop pattern or a boundary
heuristic — words of intro copy before a product grid, text above the first
listing, body length before a module — is tuned on one template and becomes a
different instrument on another. A measurement that separates "us" from
"them" is therefore most likely to be an artefact exactly when the two sides
run on different templates, which is the usual case in a competitor
comparison. Before such a contrast carries a client-facing recommendation,
print the extracted span for one page on each side and read it. The failure
shape: a stop pattern that matches a class or label containing "price" fires
immediately after the H1 on the client's template and not on the competitors',
returning ~4 words against 50–180; the contrast becomes the lead
recommendation ("our pages go straight into the grid") on pages that carry a
two-sentence intro on every market. Reading one span per side costs a minute
and is the only check that sees the instrument rather than its output.

**Principle:** a number handed to someone else becomes the basis of their
decision, and they will read it as measuring the thing under discussion rather
than the thing that was easy to measure. Match the construct to the claim —
parsed nodes for selector decisions, anchors for reachability, semantic keys
for membership, a read span per side for heuristic contrasts — and either
measure the quantity the decision turns on or state plainly which quantity
you measured.

### Verifying a reported fix — owned by redirect-verification

Dating the deployment from evidence before dating the crawl against it, sampling
along the axis the emitter varies on, and never counting occurrences of the old
string are the `redirect-verification` skill's Shared verification rules 1–2 and
its no-crawl variant (https://github.com/rebelytics/redirect-verification). Load that skill before verifying any reported fix.

### Crawl-report triage — known ignorable artifacts

Crawl exports mix genuine issues with rendering artifacts. Keep a standing
triage dictionary of known ignorable patterns so reports stay actionable
and dev time is protected. First entry:

- **Fragment self-links (`href="#"` UI toggles).** Bootstrap dropdowns and
  similar UI toggles use `href="#"`, which resolves to the current page's
  URL — crawlers report them as self-referencing internal links, and on
  noindex pages they inflate "internal links to noindex URLs" counts. No
  SEO impact (the fragment is stripped; self-links carry no consequence).
  Triage: classify as ignorable UI artifact, exclude via crawl config, and
  don't ticket to devs — the clean fix (`<button>` instead of
  `<a href="#">`) is an accessibility improvement worth mentioning only if
  the template is being touched anyway.

Add new artifact classes here as they recur.
