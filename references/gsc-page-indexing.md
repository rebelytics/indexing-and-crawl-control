# Search Console Page Indexing report analysis — reference for `indexing-and-crawl-control`

Load triggers: analysing a Search Console Page Indexing report for a client; reading an indexed-page count trend; using URL Inspection as evidence that a URL is or is not known to Google

Parent skill: **indexing-and-crawl-control** (core `SKILL.md`; CC BY 4.0 — Eoghan Henn and contributors), which carries the de-indexing framework and the index naming when to load this file.

## Contents

- GSC Page Indexing Report Analysis
  - 1. Start with the "Why pages aren't indexed" breakdown
  - 2. Check indexed page count trends
  - 3. Cross-reference with sitemaps
  - 4. Sample individual URLs

---

## GSC Page Indexing Report Analysis

When analysing a GSC Page Indexing report for a client, follow this checklist:

### 1. Start with the "Why pages aren't indexed" breakdown

Sort by count. The largest buckets tell you where to focus. Common high-volume
reasons and what they mean:

- **Crawled — currently not indexed:** Google crawled the page but chose not to
  index it. This is a quality signal — these pages may be thin, duplicate, or
  low-value in Google's assessment.
- **Discovered — currently not indexed:** Google knows about the URL but hasn't
  crawled it yet. High counts here suggest crawl budget issues or low perceived
  value.
- **Excluded by noindex tag:** Intentional if the noindex was placed deliberately.
  If the count is unexpectedly high, investigate whether noindex tags are being
  applied too broadly (e.g., through a CMS default or a staging-environment tag
  that leaked to production).
- **Duplicate without user-selected canonical:** Google found duplicates and
  chose its own canonical. Compare Google's choice with the intended canonical —
  mismatches indicate canonicalisation problems.
- **Duplicate, Google chose different canonical than user:** inspect a sample
  from this reason's drilldown (its first rows give URLs and last-crawl dates)
  and record the Google-selected canonical of each, host included. A selected
  URL on another host is the cheapest direct evidence that Google clusters the
  two hosts as duplicates; read the net traffic effect as in section 2. The
  canonicals show only once the inspection's indexing panel is expanded, so an
  empty read of a collapsed panel is not an absent canonical.
- **Blocked by robots.txt:** Cross-reference with the de-indexing framework in the core `SKILL.md` and `references/robots-and-crawl-control.md` ("Gated URLs, redirect chains, and GSC status propagation"). Are
  these pages intentionally blocked, or is the robots.txt overly broad? Note
  the propagation pattern — gated URLs redirecting into a robots.txt-blocked
  login page can surface here even though the intent is "page with redirect".

### 2. Check indexed page count trends

A declining trend in indexed pages without corresponding content removal signals
a problem — Google is choosing to drop pages. An increasing trend without
corresponding content creation may indicate parameter explosion or duplicate
generation.

**An indexed count measures Google's canonical choice, not visibility.** When
the dropped URLs sit in a same-language hreflang cluster (a ccTLD beside an
international host in the same language) and the bucket is "Duplicate, Google
chose different canonical than user", pull performance for **both hosts over
matched windows** before characterising the loss: the ccTLD's property against
the sibling host's property filtered to the ccTLD's country, clicks rather
than impressions. Report the net across the two. Search Console attributes
clicks to the cluster's canonical, so a collapse on one property and a
near-equal rise on the other is a reporting move, not lost traffic. "Which
host do users land on" is a separate question for analytics hostname data,
because the search engine can rank the canonical and still send users to the
URL it chose to cluster. The failure shape: an indexed count falls from
thousands to a few dozen, non-homepage clicks on that property fall ~90% within
two weeks, and the sibling property filtered to that country rises by almost the
same amount — while organic sessions on the ccTLD host stay unchanged across
matched windows before, just after and well after the shift. Read alone, the
indexing report says "de-indexed"; the net says "re-attributed".

### 3. Cross-reference with sitemaps

Pages in the sitemap that aren't indexed warrant investigation. Pages indexed
but not in the sitemap are either fine (Google found them through links) or
signal sitemap incompleteness.

### 4. Sample individual URLs

For each major "not indexed" category, inspect 5–10 individual URLs to verify
the pattern. Don't rely on the aggregate numbers alone — the same status reason
can have different root causes for different URL groups.

**URL Inspection answers for the exact byte string you submit.** Inspect a
URL in the form the site emits it — read from the HTML attribute, the sitemap
or the server log, never from a Search Console table, which displays URLs
decoded (a comma for `%2C`, a `?` for `%3F`). One "URL is unknown to Google"
result is a claim about the string typed, not about the URL class: before
reading it as "not discovered", inspect the encoded form, and inspect one
known-positive sibling of the same class taken from the report's own example
list. The failure shape: a URL copied from the report table returns "unknown"
while its percent-encoded twin has been crawled, is excluded by noindex and
carries referring pages — and the masking method under test is reported as
keeping the URL out of Google's queue when it does no such thing.

The same caution applies to the counts themselves, and more so to the
enhancement reports (Events, Products, Profile pages, Breadcrumbs): each
reports what Google has crawled and currently holds, not the site. A count
there identifies a defect class; the rate is measured on the live site
against a stated denominator before it reaches a client: an enhancement or
coverage count bounds visible exposure, not the defect rate.
