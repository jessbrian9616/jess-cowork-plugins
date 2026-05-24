---
name: web-deploy-verify
description: Verifies a web deploy reached production correctly, including cache header checks for any images or PDFs in the change set. Generic across static-site projects with CDN (Cloudflare Pages, Fastly, Vercel, Netlify). Use after every git push to a web project.
---

# web-deploy-verify

**Purpose.** Eliminate the "did the deploy actually ship the change?" gap by verifying production immediately after every push. Surfaces cache poisoning, missing assets, build failures, and deploy lag before the user finds them.

**When to run.** After any git push that targets a deployed web project. Triggered by:

- A push command was just run (commit-and-push.sh or equivalent)
- The user says "I pushed it" or "it's live" or "did it deploy?"
- A scheduled task (e.g., weekly site health check) calls this verification step

## What this skill does

1. **Wait 90 seconds after push.** CDNs need time to build and deploy.

2. **Identify the change set** from the most recent git commit or from session context:
   - Files modified
   - Asset paths added
   - Component or page edits

3. **Run baseline production checks:**

   a. Curl the canonical homepage URL — verify HTTP 200 and `content-type: text/html`.
   b. Curl the latest JS bundle path (`/assets/*.js`) — verify HTTP 200 and `content-type: text/javascript` or `application/javascript`.

4. **For each image, PDF, or other static asset** added or modified in this push:

   a. Curl the asset URL.
   b. Verify content-type matches expected:
      - `.jpg/.jpeg` → `image/jpeg`
      - `.png` → `image/png`
      - `.pdf` → `application/pdf`
      - `.json` → `application/json`
   c. **If content-type returns `text/html`** → flag as **cache poisoning** (the CDN cached the SPA fallback before the file existed).
   d. **If HTTP 404** → flag as **deploy gap** (file in source not deployed).
   e. **For images specifically — image rendering audit:**
      - Read the image dimensions via `python3 -c "from PIL import Image; img=Image.open('<path>'); print(img.size)"`.
      - Identify the rendering container in the codebase (e.g., `h-[220px] w-full object-cover` for news cards). Compute the container aspect ratio.
      - Compare to image aspect ratio. If they differ significantly, the image will be cropped.
      - **Risk flag — face/head crop:** if the image is a person photo AND the rendered container has a different aspect ratio than the source AND no `object-position` override is set, faces/heads are likely cut. Recommend `object-position: center top` (or a per-image `focalPoint` field in the data file) so the upper portion is preserved.
      - **Risk flag — orientation mismatch:** if the image is landscape but rendered in a portrait container (or vice versa), warn that the crop will lose significant content.
      - **Action recommendation:** for each flagged image, output the suggested `focalPoint` value the user should add to the data file (e.g., `"focalPoint": "center 25%"`) or the inline `object-position` style override in the component.

5. **For component or copy changes:**

   a. Identify expected text strings the change should produce (e.g., new heading, new section).
   b. Curl the JS bundle for those text strings (since SPAs render client-side, the strings live in the bundle).
   c. Confirm match count matches expectation.

6. **Report in this exact format:**

```
**Production verification — <project name> — <commit hash short>**

PASS / FAIL: <count> checks
- [PASS] homepage (text/html, 200)
- [PASS] JS bundle (application/javascript, 200)
- [PASS] /images/<asset> (image/jpeg, 200, <size>KB)
- [FAIL] /images/<asset> (text/html, 200) — cache poisoning detected

If FAIL:
- Diagnosis: <one line>
- Recommended action: <specific next step>
```

## Cache poisoning fix recommendations

When content-type returns `text/html` for an asset URL, the CDN cached the SPA fallback response. Fix options:

**Option A — manual purge (60 seconds, durable):**

For Cloudflare: dashboard → Caching → Configuration → Purge Cache → Custom Purge → enter exact URL.
For Fastly: Purge → Single URL.
For Vercel/Netlify: cache invalidation usually automatic on next deploy.

**Option B — cache buster (instant, no dashboard):**

Update the reference in source code to `<asset-url>?v=N` and re-push. Forces fresh fetch.

**Option C — fix the root cause:**

Update the project's `_headers` or equivalent CDN config to set image/PDF cache to `must-revalidate` with shorter max-age (recommended: 86400 = 24 hours). This prevents the cache poisoning class entirely going forward. Reference the project's `CACHE_PURGE_RUNBOOK.md` if it exists.

## Configuration

Project-specific values live in `04_SYSTEMS/WEB_DEPLOY_CONFIG.json` (optional):

```json
{
  "production_url": "https://www.jeffkurrus.com",
  "asset_path_patterns": ["/images/*", "/downloads/*", "/assets/*"],
  "deploy_wait_seconds": 90,
  "cache_runbook_path": "04_SYSTEMS/CACHE_PURGE_RUNBOOK_v1.md"
}
```

Defaults: `production_url` derived from git remote or project context. `deploy_wait_seconds` defaults to 90.

## Quality bar

Verification is correct if:

- Every changed asset is curled and content-type-checked
- Every component-level change is bundle-grepped to confirm presence
- A FAIL result names the specific failed check and a specific fix path
- A PASS result means the change is genuinely live for end users (not just deployed-not-cached)

## Anthropic best-practice notes

- Production verification is a non-optional step in any serious deploy pipeline. Without it, you ship by hope.
- The 90-second wait is calibrated to typical CDN deploy times. Adjust per platform if needed.
- This skill chains with `session-close` — verification result feeds the STATUS.md "last verified" line.
