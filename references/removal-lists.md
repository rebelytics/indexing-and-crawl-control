# De-indexing and removal lists — reference for `indexing-and-crawl-control`

Load triggers: a de-indexing candidate list built from a string match; deriving a removal, noindex or 410 list from a client-maintained sheet

Parent skill: **indexing-and-crawl-control** (core `SKILL.md`; CC BY 4.0 — Eoghan Henn and contributors), which carries the de-indexing framework and the index naming when to load this file.

## Contents

- De-indexing candidate validation — string match is a candidate, not a verdict
- Derived removal lists — normalise, collision-check, then join to demand data

---

### De-indexing candidate validation — string match is a candidate, not a verdict

Before noindexing URLs surfaced by a content/string match (a scan of page
content or queries for unsafe strings), confirm **corroborating evidence of the harm** — spam
links into the URL OR unsafe-query traffic to it. String-only matches on
legitimate named entities (artists, films, books) with clean traffic are false
positives: spare them, or demote to manual review.

- **Cross-reference each flagged URL against WHICH source(s) flagged it.** A URL
  that only ever appears in the string-match column, with 0 spam backlinks and
  only legitimate query traffic, has no independent evidence of harm. (The
  failure shape: two pages about a band whose name contains a flagged
  substring, with 0 backlinks, 0 external links and only legitimate fan-query
  traffic — false positives.)
- **De-index only where independent evidence exists.** The string is what made
  the URL a candidate; the spam-link or unsafe-traffic signal is what makes it a
  verdict.

**Principle:** A substring match is a candidate, not a verdict. De-index only
where independent evidence of the harm exists; a flagged URL whose every signal
is legitimate is a false positive regardless of the string it contains.

### Derived removal lists — normalise, collision-check, then join to demand data

A keep-vs-remove partition derived from a human-maintained spreadsheet (colour
coding, a status column, a tab split) is only as clean as its duplicate handling.
Near-duplicate rows of the same URL — one with a trailing slash, one carrying a
stray query character, one differing only in case — get marked inconsistently, and
the unmarked duplicate passes the removal filter while its twin sits safely in the
keep set. The failure shape: one such pair puts a keep-marked article into a hide
list of a few thousand URLs, taken down at both ends (item hidden, old URL 410) in production.

Four steps before any removal / noindex / 410 list leaves the building:

1. **Normalise both sides through the same function** — trailing slash, query
   string, fragment, case — *before* applying the keep/remove rule.
2. **Intersect the derived removal set with the normalised keep set; the result must
   be empty.** Any collision is a contradiction in the source that goes back to the
   client, not into the list.
3. **Report near-duplicate rows in the source as a defect** in their own right. They
   will recur on the next list derived from the same sheet.
4. **Join the list to search-performance data for the same path prefix, and let the
   numbers travel with it** — clicks, impressions and average position per URL,
   with the export's date range stated beside them, since a removal decision made
   against an unstated window cannot be re-checked later. Call out two states
   explicitly rather than leaving the recipient to notice them: a URL with
   meaningful impressions is evidence of live demand even when the document behind
   it has to come down, which converts "delete" into "delete the file, answer the
   query elsewhere"; and a URL with zero impressions is a free removal, the
   cheapest part of the list to approve.

The join is cheap, and the omission is systematic, because the removal list and the
performance export are usually produced by different workstreams asking about the
same URLs from opposite ends — one asks "is any of this confidential, broken or
obsolete?", the other "what would we lose if this moved?" — and neither list
carries the other's evidence. The failure shape: a folder is audited for
accidentally-public internal documents in one workstream and for migration risk in
another; cross-referencing the two afterwards shows about 9% of the folder's organic
clicks landing on URLs already on the removal list, including its single
highest-traffic item and documents ranking in the top five for their queries.
Nobody has withheld anything — the decision-maker is simply asked to decide with
half the picture.

**Principle:** removal is the irreversible direction, so collisions default to keep.
The check is one set intersection, performed at derivation time, and costs less than
any downstream recovery. For the same reason a removal list is a decision
document rather than a filter output, and carries the demand evidence the decision
needs: whichever question is asked first tends to define the list, and the second
question then arrives too late to change a framing already set.
