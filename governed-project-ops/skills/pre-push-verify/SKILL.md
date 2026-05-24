---
name: pre-push-verify
description: Mandatory automated pre-push verification gate. Runs before any commit-and-push recommendation across any project. Catches concurrent-workstream collisions (other Cowork chats editing the same repo), remote-ahead conditions, stale Git lock files, script drift, and incomplete edit sets BEFORE the push lands. Sibling to image-audit and site-content-audit. Closes the manual-detection gap in GIT_MULTI_WORKSTREAM_SAFETY by automating the checks.
type: cross-project-skill
version: v1.0
sourcesVerified: 2026-05-24
nextVerify: 2026-08-24
---

# pre-push-verify (v1.0)

**Status:** ACTIVE cross-project standard. Mandatory before any commit-and-push recommendation.

**Origin:** 2026-05-24 — Jess flagged that the existing `GIT_MULTI_WORKSTREAM_SAFETY_v1.md` (D-42) covers the manual pattern for detecting concurrent-chat collisions but doesn't automate the check. Top-tier 1% standard requires automated verification, not manual diligence. This skill closes that gap by codifying five filesystem-observable signals that get checked before every push recommendation.

**Source base:** Git command semantics (`git status`, `git fetch`, `git log`, lock-file conventions) and the existing `GIT_MULTI_WORKSTREAM_SAFETY_v1.md`. No external citations needed — entirely filesystem-observable.

---

## When this skill fires

**Mandatory** before any recommendation to run `commit-and-push.sh` or any equivalent push operation. Triggers include:

- About to tell the user "STEP 1 Open Terminal / STEP 2 bash commit-and-push.sh"
- About to provide path-scoped git commands per `GIT_MULTI_WORKSTREAM_SAFETY_v1.md`
- About to suggest any other git operation that writes to the remote (force-push, branch push, tag push)

Skipping this skill produces the failure mode it exists to prevent: the user pushes, only to discover another chat had concurrent edits or the remote moved underneath them.

---

## Output contract (every run)

Single block in chat, exact shape:

```
PRE-PUSH VERIFICATION — [scope description, e.g., "News page fix push"]
Gate 1 (Working-tree integrity):  PASS | FAIL — rationale
Gate 2 (Remote-ahead check):       PASS | FAIL — rationale
Gate 3 (Lock-file check):          PASS | FAIL — rationale
Gate 4 (Script-integrity):         PASS | FAIL — rationale
Gate 5 (Edit-list completeness):   PASS | FAIL — rationale
Net: SAFE TO PUSH | DO NOT PUSH
```

FAIL on any gate blocks the push recommendation. SAFE TO PUSH is the green light to surface the commit-and-push commands.

---

## Gate 1 — Working-tree integrity (MUST PASS)

Run `git status --short` on the repo. Compare the list of modified, added, and deleted files against the list of files this session edited.

- Every file in `git status` should either be:
  - A file this session edited (matches the session's edit log)
  - A pre-known carry-forward (e.g., the two `_tmp_*` deletions from a prior Finder cleanup, documented in the latest pickup file)
- Any other modified/added/deleted file = possible concurrent workstream from another Cowork chat editing the same repo.

PASS criteria: zero unexpected files in `git status`. Every modified file is accounted for.

FAIL response: name the unexpected file, surface to user, ask whether they want to (a) inspect the file before push, (b) include it intentionally, (c) check with the other chat, or (d) switch to path-scoped commands per `GIT_MULTI_WORKSTREAM_SAFETY`.

---

## Gate 2 — Remote-ahead check (MUST PASS)

Run `git fetch origin <branch>` then `git log HEAD..origin/<branch> --oneline`. Count of commits behind remote should be 0.

- If `git log HEAD..origin/<branch>` returns one or more commits = someone else pushed to remote since this session last pulled.
- This is the highest-risk concurrent-workstream signal. The user's local script `git pull origin main --rebase` would attempt to rebase the user's local commits onto the remote ones — clean if no conflicts, but can produce surprising merges or fail outright.

PASS criteria: remote is at or behind local HEAD. Zero unexpected commits on remote.

FAIL response: list the unexpected remote commits with hash + message + author. Surface to user. Recommend (a) pull and review what landed, (b) coordinate with the other chat, (c) switch to path-scoped commands.

---

## Gate 3 — Lock-file check (MUST PASS)

Check for the presence of these files in the repo:
- `.git/index.lock`
- `.git/objects/maintenance.lock`
- `.git/HEAD.lock`
- `.git/refs/heads/<branch>.lock`

Presence of any lock file = another git process is currently running (could be another chat's `git add` in flight, an interrupted operation, or a stale lock from a crashed process).

PASS criteria: zero lock files present.

FAIL response: list the lock files. If they're stale (older than 5 minutes, no active git process), surface the `APPROVED: REMOVE GIT LOCK <path>` phrase per `GIT_MULTI_WORKSTREAM_SAFETY`. If recent, wait and re-check.

---

## Gate 4 — Script integrity (MUST PASS)

Verify the commit-and-push.sh script on disk matches the canonical version recorded in `LOCAL_GITHUB_PUSH_WORKFLOW_v1.md`. Drift indicates either an intentional user edit or a tampering signal.

How: read the user's script (path varies per project; for Kurrus it's `~/Desktop/Jeff-Automation/commit-and-push.sh`). Diff against the canonical version. Any difference = report it.

PASS criteria: script matches canonical OR the user has explicitly approved the deviation.

FAIL response: show the diff. Ask the user whether the change is intentional. If yes, update the canonical reference. If no, recommend restoring the canonical version before push.

For projects where the canonical script isn't documented yet, treat this gate as N/A (and recommend documenting it).

---

## Gate 5 — Edit-list completeness (MUST PASS)

Verify every file the chat session intended to edit is actually staged or modified in `git status`. Catches:
- File-save failures (rare but possible)
- Files I edited in a different working copy than the user's local
- Files referenced in chat output but never actually written

PASS criteria: every file in my session's edit-intent log is present in `git status` with the expected change type (M for modified, A for added, D for deleted).

FAIL response: name the missing file. Surface "I said I edited <file> but `git status` doesn't show it. Let me re-verify."

---

## How to run the gate

Sandbox-side (this is run by Claude before recommending the push):

```bash
cd <repo-root>

# Gate 1
git status --short
# Compare output against session edit log

# Gate 2
git fetch origin <branch> 2>&1
git log HEAD..origin/<branch> --oneline 2>&1

# Gate 3
ls .git/index.lock .git/objects/maintenance.lock .git/HEAD.lock 2>&1

# Gate 4
diff <path-to-user-script> <canonical-script-reference> 2>&1

# Gate 5
# In-memory comparison against session edit log; no shell command
```

Bundle the five gate outputs into the single output block. Decide SAFE TO PUSH or DO NOT PUSH.

---

## What this skill does NOT cover

- Detecting non-filesystem concurrent activity (e.g., another chat browsing the repo read-only — no signal)
- Cross-repo coordination (each repo audited independently)
- Build-time errors at the deploy provider (Cloudflare Pages, Vercel, etc.) — that's `web-deploy-verify`'s job, post-push
- Content quality (`site-content-audit` covers that)
- Image quality (`image-audit` covers that)

The full pre-push gate is: `image-audit` (if images touched) + `site-content-audit` (if content touched) + `pre-push-verify` (always, before the push command lands).

---

## Cross-references

- `GIT_MULTI_WORKSTREAM_SAFETY_v1.md` — the manual pattern this skill automates
- `LOCAL_GITHUB_PUSH_WORKFLOW_v1.md` — the canonical script this skill checks against
- `image-audit` skill — sibling pre-delivery gate for images
- `site-content-audit` skill — sibling pre-delivery gate for content
- Kurrus Decision_Log D-42 (multi-workstream safety locked manually), D-47 (this skill automates the check)

---

## Version history

- **v1.0 (2026-05-24)** — Initial five-gate standard. Origin: Jess flagged that the existing manual safety doc needed automation.
