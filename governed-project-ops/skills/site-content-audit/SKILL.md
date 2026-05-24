---
name: site-content-audit
description: Mandatory pre-delivery audit gate for website content. Sibling to image-audit. Catches misrouted CTAs (button promises depth at a destination that has none), duplicate CTAs on the same page, duplicate content entries, circular self-links, broken external links, stale or contradicted copy, legacy phrasing that survived a content sweep, and CTA destination relevance more broadly. Runs every time content changes ship to a deployed web project.
type: cross-project-skill
version: v1.0
sourcesVerified: 2026-05-24
nextVerify: 2026-08-24
---

# site-content-audit (v1.0)

**Status:** ACTIVE cross-project standard. Mandatory pre-push gate for any website content change.

**Origin:** 2026-05-24 — Kurrus News page incident. Five aroundJeff "Learn more" buttons routed to pages with no relevant deeper info (/school-visits is a booking page, not a Papillion residency info page; /news was circular; /books had the book but no Awards-submission detail). My prior end-to-end audit had checked for duplicate CTAs, legacy email, console.log, hardcoded values — but did NOT check whether each CTA's promised destination actually contained the information the button teased. That gap is what this standard closes.

**Source base verified:** 2026-05-24 against Nielsen Norman Group (link relevance), W3C WAI link-purpose guidance, and direct domain expertise on CTA conversion patterns. Re-verify every 90 days. Next: 2026-08-24.

---

## When this skill fires

**Mandatory** before any commit-and-push that:

- Adds, removes, or restyles any `<Link>`, `<a>`, or `Button` element with an `href`
- Edits any JSON data file feeding into rendered components (news feeds, testimonials, gallery captions, etc.) where entries can carry link fields
- Adds or removes content sections that contain CTAs
- Edits copy on any page where the copy may now contradict or duplicate copy elsewhere
- Adds a new page or removes an existing one (every CTA pointing at that page becomes a candidate for re-audit)

Runs alongside the image-audit skill. Together they form the complete content-quality gate.

---

## Output contract (every run)

Produce a single block in chat or in the Decision_Log entry, exact shape:

```
SITE CONTENT AUDIT — [target file or change description]
Gate 1 (CTA destination relevance):  PASS | FAIL — rationale
Gate 2 (Duplicate CTAs):              PASS | FAIL — rationale
Gate 3 (Duplicate content entries):  PASS | FAIL — rationale
Gate 4 (Circular self-links):         PASS | FAIL — rationale
Gate 5 (External link health):       PASS | FAIL | SOFT — rationale
Gate 6 (Stale or contradicted copy): PASS | FAIL — rationale
Gate 7 (Legacy phrasing sweep):       PASS | FAIL — rationale
Net: SHIP | SHIP-WITH-FLAGS | DO NOT SHIP
```

FAIL on any gate blocks the push unless the user accepts the trade-off in writing.

---

## Gate 1 — CTA destination relevance (MUST PASS)

For every CTA (button, link, "Learn more", "Read more", "Continue reading", "View full story", "See more", "Find out more", or any anchor styled as call-to-action), verify:

1. The destination page actually contains content that materially expands on the teaser.
2. The destination is the most relevant page available for the teased topic (not just any reasonable nearby page).
3. The destination is NOT the same page the reader is currently on (no circular self-links).
4. The destination does NOT promise context the page can't deliver (e.g., "Learn about the residency" routing to a generic booking form).

**Pattern: the teaser-destination promise contract.** A CTA implicitly promises "click and you'll get more on this specific thing." If the destination doesn't have more on that specific thing, the CTA is misrouted. The fix is one of:
- Remove the CTA (most common — the teaser content stands on its own)
- Reroute to the correct destination (when one exists)
- Build the destination content (rare, only when the teased depth is worth building)

**Anti-pattern: defaulting to the nearest topical page.** "This is news about a Papillion school residency" → "School visits is the closest page" → "Link to /school-visits" is wrong if /school-visits is a sales page with no residency content. The reader sees the misrouted CTA and loses trust. Better to have no CTA than a misrouted one.

PASS criteria: every CTA's destination either contains genuinely deeper relevant content OR the CTA is removed because the teaser is self-contained.

---

## Gate 2 — Duplicate CTAs (MUST PASS)

For every page, verify no single offer or conversion target appears more than once in close visual proximity. Common failure modes:

- In-body CTA section AND footer CTA both for the same offer on the same page (D-46 Kurrus incident: Activity Pack appeared on both Home in-body block and the footer block, especially bad on mobile where they stacked vertically with no separation)
- Same external link in nav, body, AND footer
- Two CTAs to the same destination separated only by a paragraph

PASS criteria: each unique conversion target appears at most once per page unless duplication is editorially deliberate (and documented).

---

## Gate 3 — Duplicate content entries (MUST PASS)

For lists of similar items (news feeds, testimonials, gallery captions, FAQ items), check for entries that say substantially the same thing. Common failure mode: superseded entries left in place after a newer entry was added.

PASS criteria: every list entry contributes information the other entries don't already cover. Superseded entries are removed or merged.

---

## Gate 4 — Circular self-links (MUST PASS)

No link on a page should target the same page. If a link's destination URL matches the current page URL, it's circular. The reader clicks expecting somewhere new and gets a no-op.

PASS criteria: zero same-page links unless they target a specific in-page anchor (`#book`, `#form`) AND the anchor is meaningful.

---

## Gate 5 — External link health (MUST PASS for confirmed-active links; SOFT for occasional flakes)

Every external link (third-party domains) must return HTTP 200 (or an acceptable status like 301 redirect to live content) when probed.

Failure modes:
- 404 — dead link
- 403 — bot-blocked (often a Cloudflare WAF false-negative against the audit's egress IP — investigate before flagging)
- 410 — gone
- 500-class — destination broken at the moment
- Redirect chain landing on irrelevant content

PASS criteria: every external link returns HTTP 200 or a known-acceptable status when probed from a realistic User-Agent. Cloudflare WAF false-negatives are SOFT-flagged (per Kurrus SITE_HEALTH_CHECK_RUNBOOK v1.2 pattern), not FAIL.

---

## Gate 6 — Stale or contradicted copy (MUST PASS)

After any content change, scan for copy that contradicts the new content. Common failure modes:

- Adding a new feature without updating the copy that says "coming soon"
- Updating pricing in one place but leaving old pricing in another
- Renaming a product but missing one reference
- Changing a date in one place but missing another date reference

PASS criteria: copy is internally consistent across the page and across the site for the same facts.

---

## Gate 7 — Legacy phrasing sweep (MUST PASS)

Grep the entire codebase for phrasing the project has explicitly retired. For Kurrus, the legacy phrase registry includes:
- `contact@jeffkurrus` (retired email; replaced by jeffreyekurrus@gmail.com)
- `coloring page`, `coloring pages`, `reflection prompt`, `reflection prompts` (retired Activity Pack copy; replaced by canonical phrasing per D-40)
- `Latest bylines`, `refreshed weekly`, `Updated automatically each week`, `Read on Nebraskaland` (retired /news Zone 2 scraper copy; replaced by static gateway per D-41)
- `Bitly`, `bit.ly` (retired per D-39)
- `Wix`, `Squarespace` (never the platform; React/Vite on Cloudflare Pages)

PASS criteria: zero hits for any retired phrase across the active codebase.

---

## How to run the audit

1. **Identify the change.** What pages, components, or data files were touched?
2. **Run Gate 1.** For every CTA touched or visible on a changed page, follow each href to its destination and verify the destination contains the teased content. For data feeds, parse the entries and check each link field.
3. **Run Gate 2.** For every changed page, list every CTA target and check for duplicates within the page.
4. **Run Gate 3.** For any list data being edited, check for substantially-duplicate entries.
5. **Run Gate 4.** Compare every link's href against the page it lives on.
6. **Run Gate 5.** `curl -sI -A "Mozilla/5.0 ..." <url>` for every external link touched.
7. **Run Gate 6.** Grep the codebase for the changed facts and verify the new copy hasn't contradicted older copy elsewhere.
8. **Run Gate 7.** Grep for every entry in the retired-phrase registry.
9. **Write the output block.** Per the contract above.
10. **Decide SHIP / SHIP-WITH-FLAGS / DO NOT SHIP.**

---

## Cross-references

- `image-audit` skill (sibling; composition + Core Web Vitals + delivery + source hygiene + WCAG accessibility for images)
- Kurrus `IMAGE_AUDIT_STANDARD_v2.md` (project shim)
- Kurrus `Decision_Log.md` D-46 (parallel image-audit cross-project lock); D-47 (this entry, site-content-audit lock + News page CTA fix)
- `LOCAL_GITHUB_PUSH_WORKFLOW_v1.md` (push gate this audit must pass before invoking)

---

## Version history

- **v1.0 (2026-05-24)** — Initial seven-gate standard. Origin: Kurrus News page misrouted "Learn more" buttons incident.
