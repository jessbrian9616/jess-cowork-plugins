---
name: image-audit
description: Mandatory pre-delivery audit gate for any image work across any Jess project. Runs before a website push, document export, slide deck render, social media post, or printed material is declared final. Five-tier layered audit grounded in primary sources (web.dev for Core Web Vitals, MDN for HTML image semantics, Cloudflare for edge delivery, W3C/WAI for accessibility). Catches face crops, dead space, layout shift, slow LCP, missing modern formats, missing alt text, color profile drift, EXIF leakage, and unbalanced compositions before they ship.
type: cross-project-skill
version: v2.0
sourcesVerified: 2026-05-24
nextVerify: 2026-08-24
---

# image-audit (v2.0)

**Status:** ACTIVE cross-project standard. Mandatory pre-delivery gate for every image change.

**Origin:** 2026-05-24 — Kurrus D-44/D-45 incident. v1 (composition-only) shipped with a face-crop on the live site and visible cream dead-space around a wide-aspect classroom photo. v2 expands to layered enforcement grounded in primary sources and applies cross-project, not just to the Kurrus site.

**Source base verified:** 2026-05-24 against [web.dev](https://web.dev), [developer.mozilla.org](https://developer.mozilla.org), [developers.cloudflare.com](https://developers.cloudflare.com), [w3.org/WAI](https://www.w3.org/WAI). Re-verify every 90 days. Next: 2026-08-24.

---

## When this skill fires

**Mandatory** before any of the following is declared final:

- A website commit-and-push that touches an image file, an `<img>` element, `<picture>` element, CSS background-image, or any layout class affecting an image
- A Word/PDF document export that contains photos or graphics meant for distribution (Kurrus deliverables, clinical handouts, patient education, proposals)
- A presentation deck (.pptx) render where images carry communicative load
- A social media post or email campaign where the image is the message
- A printed material proof (one-pager, postcard, signage)

If a change touches an image and the deliverable will be seen by someone other than the author, run the audit. Skipping the audit is the failure mode this skill exists to prevent.

---

## Output contract (every run)

Produce a single block in chat or in the Decision_Log entry, exact shape:

```
IMAGE AUDIT — [target file or change description]
Tier 1 (Composition):       PASS | FAIL | SOFT — one-line rationale
Tier 2 (Performance):       PASS | FAIL | SOFT | N/A — one-line rationale
Tier 3 (Delivery):          PASS | FAIL | SOFT | N/A — one-line rationale
Tier 4 (Source hygiene):    PASS | FAIL | SOFT — one-line rationale
Tier 5 (Accessibility):     PASS | FAIL | SOFT — one-line rationale
Net: SHIP | SHIP-WITH-FLAGS | DO NOT SHIP
```

Tiers 2 and 3 are N/A only for non-web contexts (print, slides). FAIL on any tier blocks the push unless the user accepts the trade-off in writing.

---

## Tier 1 — Composition and subject preservation (MUST PASS, all contexts)

Five gates, all required.

**1A. Aspect math.** For every image being added or repositioned, compute and document:
- Source aspect = source_width / source_height
- Slot aspect = rendered_width / rendered_height (use actual rendered dimensions, not assumptions — at lg breakpoint inside a Tailwind `container` with `lg:grid-cols-[X_Y]` the actual column width depends on the fraction)
- With `object-cover` and source aspect ≠ slot aspect: calculate exact crop in pixels per edge
- With `object-contain`: calculate exact dead space in pixels

PASS criteria: no single edge crops more than 10% of the scaled image, AND no dead space exceeds 20% of the slot dimension. If either threshold breached, FAIL unless a documented editorial override applies (Tier 5 manual judgment).

**1B. Face-safe zone.** For any image with human subjects: locate face positions in the source as percentage from top and left. Verify they survive the crop. Tune `object-position` away from the default `center center` when subject is not geometrically centered. Standard patterns:
- Face upper portion → `object-[center_top]`, `object-[center_15%]`, or `object-[center_25%]`
- Face lower portion → `object-[center_bottom]` or `object-[center_75%]`
- Subject left of frame → `object-[left_center]` or `object-[25%_center]`
- Subject right of frame → `object-[right_center]` or `object-[75%_center]`

PASS criteria: every face is visible inside the rendered slot. Hairlines, foreheads, chins, and eyes are not cropped at edges.

**1C. Dead-space elimination.** Default away from `object-contain` + colored-background + uniform-height patterns. They produce visible rectangles of dead background whenever source aspect ≠ slot aspect. Preferred patterns, in order:
1. **Match slot aspect to source via `aspect-[W/H]` Tailwind class** (e.g., `aspect-[2027/949]`) so the slot fits the image exactly. Zero crop, zero dead space.
2. **Match source to a uniform slot via pre-crop** of the source file (4:5 portrait, 16:9 landscape, 1:1 square) so a uniform grid renders without `object-contain` cream.
3. **`object-cover` with face-safe `object-position`** when slight crop is acceptable and source has obvious safe zones.

PASS criteria: no visible mat-board / cream / dead-space rectangle around any image unless intentional editorial framing was explicitly approved.

**1D. Composition and balance.** Editorial judgment step. After computing the crop math, look at what will actually render:
- Heads, hands, props (books, posters), and feet not cropped at awkward joints
- All members of a group photo visible inside the frame
- Rule-of-thirds, headroom, and lead-room respected where appropriate (subject's gaze direction has space ahead of it, not into the edge)
- Image balances against neighboring text blocks and adjacent images without crowding or floating in dead space

PASS criteria: image looks like it was placed deliberately by an art director, not auto-cropped by a script.

**1E. Multi-image set coherence.** When more than one image renders together (gallery, grid, carousel), the set must read as a deliberate composition:
- Consistent tonal grading or, if mixed, a deliberate editorial reason
- Uniform border-radius, shadow, and spacing unless variety is the point
- Aspect ratios that pair coherently (a 0.45-aspect hard-portrait paired with a 0.98-square in the same 2-up row is an inherent mismatch — separate them into different rows or pre-crop the portrait)

PASS criteria: the set reads as curated, not assembled.

---

## Tier 2 — Performance: Core Web Vitals (MUST PASS for web contexts)

Web context = HTML page served to a browser. N/A for slides, print, social media platforms (where the platform handles delivery).

**2A. Cumulative Layout Shift (CLS) prevention.** Every `<img>` element must have explicit width and height attributes OR an `aspect-ratio` CSS rule that lets the browser reserve space before the image loads. Without either, the page reflows when the image arrives — visible as content jumping during page load. CLS contributes to the page's Core Web Vitals score and to Google ranking.

Implementation in the Kurrus stack (React + Tailwind): the Tailwind `aspect-[W/H]` class produces a CSS aspect-ratio rule. PASS condition met automatically when Tier 1A uses `aspect-[W/H]`. If using fixed `h-[Npx]` only, also include `w-full` so the box has both dimensions reserved.

PASS criteria: no layout shift attributable to images on initial page load.

**2B. Largest Contentful Paint (LCP) optimization.** The image that paints into the largest pixel area above the fold is the LCP element. Slow LCP is the most common cause of "feels slow" on web pages. For the LCP image only:
- Use `loading="eager"` (the default, but state it explicitly)
- Add `fetchpriority="high"` to hint to the browser this is the top-priority resource
- Do NOT use `loading="lazy"` — lazy-loading an LCP image always hurts LCP
- If the image is not discoverable in the initial HTML (CSS background, JS-injected), add `<link rel="preload" as="image" fetchpriority="high">` in the document head

Source: [Optimize Largest Contentful Paint — web.dev](https://web.dev/articles/optimize-lcp), [Fetch Priority API — web.dev](https://web.dev/articles/fetch-priority).

Hard limit: set `fetchpriority="high"` on at most one or two images per page. More than that defeats the purpose.

PASS criteria: the LCP element loads eager + high priority. All other above-fold images load eager. All below-fold images load lazy.

**2C. Below-fold lazy loading.** For images that are not above the fold, add `loading="lazy"` to defer loading until they approach the viewport. Combine with `decoding="async"` so decoding does not block the main thread. Source: [Browser-level image lazy loading — web.dev](https://web.dev/articles/browser-level-image-lazy-loading).

PASS criteria: every below-fold image carries `loading="lazy" decoding="async"`. The LCP image does NOT carry `loading="lazy"`.

---

## Tier 3 — Modern delivery (MUST PASS for web contexts)

**3A. Responsive image delivery.** A single fixed-size JPG served to every device wastes bandwidth on phones and looks soft on high-DPI desktops. Use one of:

- **`srcset` + `sizes` (resolution switching).** Provide multiple image widths and tell the browser which to use at which viewport. Example: `srcset="img-400.jpg 400w, img-800.jpg 800w, img-1600.jpg 1600w"` plus `sizes="(min-width: 1024px) 540px, 100vw"`. Source: [Using responsive images — MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Guides/Responsive_images).
- **`<picture>` (art direction OR format fallback).** Use when you need a different crop at mobile vs desktop OR to serve AVIF/WebP with a JPEG fallback for older browsers.

Note: `sizes` only takes effect when `srcset` uses width descriptors (`400w`, `800w`), not pixel-density descriptors (`1x`, `2x`).

PASS criteria: any image rendered above 480px wide on desktop has at least one alternate width in `srcset`, OR is documented as deliberately served at fixed resolution.

**3B. Modern format strategy.** Format priority for photographs (smallest file at same visual quality):
1. **AVIF** — smallest, supported by Chrome, Edge, Firefox, Safari 16+
2. **WebP** — universal modern browser support, ~17% smaller than JPEG for photos, ~26% smaller than PNG for graphics
3. **JPEG** — fallback for photos
4. **PNG** — only for screenshots, UI graphics, or images requiring transparency that cannot be served as SVG

Implementation pattern with `<picture>`:
```html
<picture>
  <source type="image/avif" srcset="photo.avif">
  <source type="image/webp" srcset="photo.webp">
  <img src="photo.jpg" alt="..." width="..." height="...">
</picture>
```

Source: [Cloudflare Polish compression — Cloudflare](https://developers.cloudflare.com/images/polish/compression/).

PASS criteria: every photo above the fold has AVIF or WebP delivered; below-fold can be JPEG-only with documented reasoning. SVG used for icons and vector marks.

**3C. Edge optimization.** If the site is on Cloudflare Pages, Cloudflare Polish should be enabled to auto-compress and strip metadata at the edge. Polish lossy strips most EXIF and compresses ~48% without visible quality loss. Polish lossless strips metadata only. Source: [Cloudflare Polish — Cloudflare](https://developers.cloudflare.com/images/polish/), [Activate Polish — Cloudflare](https://developers.cloudflare.com/images/polish/activate-polish/).

For Kurrus current state: Polish is NOT confirmed enabled. Recommend enabling Lossy mode under Cloudflare dashboard → Speed → Optimization → Image Optimization. Flag as SOFT until confirmed.

PASS criteria: Polish enabled on production OR confirmed-not-needed (e.g., images are already pre-optimized at build time).

---

## Tier 4 — Source hygiene (MUST PASS, all contexts)

**4A. Color profile.** Web target = sRGB. Adobe RGB and ProPhoto RGB color spaces produce desaturated images in many browsers. Convert all source files to sRGB before commit. CLI: `magick input.jpg -colorspace sRGB -strip output.jpg`. Python: PIL `Image.convert("RGB")` and save without ICC profile.

For print: CMYK or Adobe RGB acceptable per print vendor spec.

PASS criteria: web images are sRGB. Print images match vendor spec.

**4B. EXIF / metadata stripping.** Camera EXIF data may leak GPS coordinates, camera serial number, timestamps, or photographer identity. Strip before commit. Cloudflare Polish lossy mode strips most metadata automatically. For source-side stripping: `exiftool -all= file.jpg` or PIL `image.save(..., exif=b"")`.

Hard exception: do not strip EXIF when the image is part of a deliverable where chain-of-custody matters (legal, clinical, journalism).

PASS criteria: EXIF stripped on web-served images unless chain-of-custody required.

**4C. Compression quality benchmarks.** Default quality settings that produce strong perceived quality at minimum file size:
- JPEG: q=82-88 progressive (q=85 is the universal sweet spot)
- WebP: q=75-85 (WebP is more efficient than JPEG at the same numeric quality)
- AVIF: q=50-65 (AVIF uses a different quality scale; 50-65 = JPEG q=85 equivalent)
- PNG: pngquant or oxipng for lossless reduction; do not save PNGs without optimization

PASS criteria: every served image was either re-saved with the above settings OR auto-optimized by Cloudflare Polish OR pre-optimized by an established build tool (Vite assets plugin, Next.js Image, etc.).

**4D. Retina / device-pixel-ratio coverage.** Source width should be ≥ 2× rendered slot width for sharp display on 2x DPR screens (retina, most modern phones, 4K monitors). If source falls short by more than 25%, the image will be visibly soft on retina; FLAG to user and recommend a higher-resolution source rather than blocking.

PASS criteria: source width ≥ 2× rendered slot width, OR documented soft-on-retina acceptance.

**4E. Filename hygiene.** Kebab-case, lowercase, ASCII-safe. No spaces (force `%20` URL encoding), no asterisks or wildcards (break URL routing on Linux file systems), no double-extension. Examples: `jeff-bio-classroom.jpg`, `hero-barn-golden-hour.jpg`. Anti-examples: `Jeffbiopic bio1.png`, `schoolvisitpic1**.png`.

PASS criteria: filenames are kebab-case, lowercase, ASCII-only.

---

## Tier 5 — Accessibility (MUST PASS, all contexts where assistive technology may consume)

WCAG 2.2 Success Criterion 1.1.1 (Non-text Content) — every non-text content element must have a text alternative serving an equivalent purpose. Source: [Informative Images — W3C WAI](https://www.w3.org/WAI/tutorials/images/informative/), [Decorative Images — W3C WAI](https://www.w3.org/WAI/tutorials/images/decorative/), [An alt Decision Tree — W3C WAI](https://www.w3.org/WAI/tutorials/images/decision-tree/).

**5A. Alt text presence.** Every `<img>` element must have an `alt` attribute. Omitting the attribute causes screen readers to announce the filename, which is broken UX. PASS criteria: zero `<img>` elements ship without an `alt=` attribute, even if empty.

**5B. Alt text content matched to image role.** Use the WCAG decision tree:

- **Informative image** (conveys content the surrounding text does not duplicate) → `alt` describes the meaning or content shown, NOT a literal pixel-level description. Example: `alt="Jeff Kurrus seated with two students holding signed copies of The Legend of Donnie Bats during a school visit"` — describes the scene and its significance for the page.
- **Decorative image** (purely visual, content already in adjacent text, or aesthetic only) → `alt=""` (empty string). The screen reader skips it. Examples: a background texture, a divider line, a thumbnail that duplicates an immediately-adjacent caption.
- **Functional image** (a link or button that uses an image) → `alt` describes the destination or action, not the image. Example: an envelope icon linking to mailto → `alt="Email Jeff"`.
- **Image of text** (text rendered as a graphic) → `alt` is the verbatim text content. Avoid images of text when possible per WCAG 1.4.5.

PASS criteria: every alt text either describes meaning (informative) or is empty (decorative), per the role of the image.

**5C. Color contrast on text overlays.** If text sits on top of an image (hero overlays, banner captions), the text-to-background contrast must meet WCAG 2.2 AA:
- Normal text: ≥ 4.5:1 contrast against the image area behind it
- Large text (≥18pt or ≥14pt bold): ≥ 3:1 contrast

Implementation patterns: gradient overlay shading, solid color scrim with opacity, separate text card on background fill.

PASS criteria: every text overlay measured against its background (use Chrome DevTools color picker on the rendered output, not the design tool) and meets the threshold.

**5D. CSS background images for purely decorative cases.** If an image conveys no information and is purely aesthetic, prefer CSS `background-image` over an `<img>` element so it lives outside the accessibility tree by default. PASS criteria: decorative-only images use CSS background where possible.

---

## Tier-by-context applicability

| Context | Tier 1 | Tier 2 | Tier 3 | Tier 4 | Tier 5 |
|---|---|---|---|---|---|
| Website (HTML) | MUST | MUST | MUST | MUST | MUST |
| Word / PDF deliverable | MUST | N/A | N/A | MUST | MUST |
| PowerPoint deck | MUST | N/A | N/A | MUST | MUST |
| Social media post | MUST | N/A | platform-handled | MUST | MUST when alt is available |
| Print material | MUST | N/A | N/A | MUST (vendor profile) | N/A unless paired with digital |
| Email campaign | MUST | partial (LCP applies) | partial | MUST | MUST |

---

## How to run the audit

1. **Identify the change.** What image is being added, replaced, or restyled? What file path? What container CSS?
2. **Pull source dimensions and rendered slot.** Source: `python3 -c "from PIL import Image; img=Image.open('path'); print(img.size, img.mode)"`. Slot: read the className and compute against the breakpoint.
3. **Run Tier 1 math.** Compute aspect, crop or dead-space per edge, locate face positions, predict the rendered crop.
4. **Run Tier 2-3 only if web.** Check HTML for explicit dimensions, fetchpriority/loading attrs, srcset, picture element, format used, Polish status.
5. **Run Tier 4 on the source file.** PIL inspection for color mode, EXIF, dimensions; manual filename check.
6. **Run Tier 5 on the markup or surrounding context.** Confirm alt presence and content quality; if text overlay, sample contrast.
7. **Write the output block.** Per the output contract section above.
8. **Decide SHIP / SHIP-WITH-FLAGS / DO NOT SHIP.** Flag-only items get listed for follow-up but do not block. FAIL on any MUST tier blocks unless the user accepts the trade-off in writing.

---

## What this skill does NOT cover

- Color grading, white balance, color science beyond sRGB conversion (out of scope — accept source files as graded by the photographer; flag if visibly wrong)
- Subjective creative direction (e.g., whether a particular photo "fits the brand" — that's the brand-voice skill's job)
- Video, animated GIFs (separate skill domain)
- 3D, AR, or volumetric media
- DRM, copyright clearance, model release verification (separate legal/governance gate)
- Pre-flight checks for print bleed, trim, and color separation beyond confirming vendor's color-profile spec (printer's preflight tool is canonical)

---

## Source base (verified 2026-05-24)

Primary sources only. No blogs, no influencer content, no marketing summaries.

- **web.dev (Google) — Core Web Vitals and image performance**
  - [Optimize Largest Contentful Paint](https://web.dev/articles/optimize-lcp)
  - [Fetch Priority API](https://web.dev/articles/fetch-priority)
  - [Browser-level image lazy loading](https://web.dev/articles/browser-level-image-lazy-loading)
  - [Preload responsive images](https://web.dev/articles/preload-responsive-images)
  - [Responsive images](https://web.dev/learn/design/responsive-images)
  - [Common misconceptions about how to optimize LCP](https://web.dev/blog/common-misconceptions-lcp)

- **MDN (Mozilla) — HTML image semantics**
  - [Using responsive images in HTML](https://developer.mozilla.org/en-US/docs/Web/HTML/Guides/Responsive_images)
  - [`<picture>` element reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/picture)
  - [`<img>` element reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/img)
  - [HTMLImageElement: srcset property](https://developer.mozilla.org/en-US/docs/Web/API/HTMLImageElement/srcset)
  - [HTMLImageElement: sizes property](https://developer.mozilla.org/en-US/docs/Web/API/HTMLImageElement/sizes)

- **Cloudflare — edge image delivery**
  - [Cloudflare Polish overview](https://developers.cloudflare.com/images/polish/)
  - [Polish compression](https://developers.cloudflare.com/images/polish/compression/)
  - [Activate Polish](https://developers.cloudflare.com/images/polish/activate-polish/)
  - [Cloudflare Images overview](https://developers.cloudflare.com/images/)
  - [Make responsive images](https://developers.cloudflare.com/images/optimization/make-responsive-images/)

- **W3C Web Accessibility Initiative — image accessibility**
  - [Informative Images tutorial](https://www.w3.org/WAI/tutorials/images/informative/)
  - [Decorative Images tutorial](https://www.w3.org/WAI/tutorials/images/decorative/)
  - [An alt Decision Tree](https://www.w3.org/WAI/tutorials/images/decision-tree/)
  - [Resources on Alternative Text for Images](https://www.w3.org/WAI/alt/)

Source-base re-verification cadence: every 90 days OR sooner if any of the above publish a major revision. Next scheduled re-verify: 2026-08-24.

---

## Cross-references

- `IMAGE_AUDIT_STANDARD_v1.md` (project shim, Kurrus) — SUPERSEDED by this v2.0
- Cross-project memory `feedback_image_audit_pre_push` (upgraded to v2 in lockstep)
- Kurrus Decision_Log D-44 (origin incident — face crop + cream dead-space)
- Kurrus Decision_Log D-45 (v1 standard locked, image fixes shipped)
- Kurrus Decision_Log D-46 (this v2 standard locked, cross-project activation)
- `governed-project-ops` plugin (host plugin for cross-project skills; this skill activates everywhere once Block B installs)
- `AI_AUTOMATION_SAFETY_BRIEF_v1.md` (parallel cross-project safety framework)
- `CONNECTOR_RISK_AUDIT_v1.md` (parallel cross-project gate)

---

## Version history

- **v2.0 (2026-05-24)** — Layered five-tier expansion; cross-project promotion; primary-source citations; web context vs document context tier-applicability table. Locked under Kurrus D-46.
- **v1.0 (2026-05-24)** — Kurrus-only composition audit (Tier 1 only). Locked under Kurrus D-45.
