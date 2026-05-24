---
name: session-close
description: Last action of any session that touched governance state. Updates STATUS.md at project root with current state, top priorities, and what's blocking what. Replaces dated handoff files. Generic across governed projects.
---

# session-close

**Purpose.** Persist current state in one canonical file (STATUS.md) at the end of every session that changed anything material. Eliminates the multi-file handoff convention (NEXT_SESSION_PICKUP_*.md, REENTRY_DASHBOARD.md, etc.) that creates location drift and reading overhead.

**When to run.** Last action of any session where one or more of the following happened:

- A decision was added to Decision_Log
- A file in `02_SITE_WORKING/` was modified
- A production deploy ran
- A status changed (PASS → FAIL or vice versa)
- An open loop was identified or closed
- The user explicitly asks for a session close

**When NOT to run.**

- Conversational chats that didn't touch governance, code, or production
- Aborted sessions where no commits or decisions happened
- The user explicitly says "don't update status"

## What this skill does

1. **Review what changed in the session.** Track these from the conversation context:
   - New Decision_Log entries (D-N numbers)
   - Files created, modified, archived, or deleted
   - Production deploys (push commands run, deploy verification results)
   - Open loops surfaced (questions raised, blockers found)
   - Open loops closed (decisions made, blockers resolved)

2. **Read current `STATUS.md` if it exists** at project root. Treat it as the prior state.

3. **Write a new STATUS.md** that REPLACES the old one (not appends). Three sections, in this exact order:

```markdown
# Project Status — <Project Name>

**Last verified:** YYYY-MM-DD <one-line summary of last verified state>

## Top 3 priorities

1. <priority one — single line, with deadline if applicable>
2. <priority two — single line, with deadline if applicable>
3. <priority three — single line, with deadline if applicable>

## What's blocking what

| Item | Blocker | Action needed | Owner |
|---|---|---|---|
| <item> | <blocker> | <action> | <user / claude / external> |

---

*Last updated: YYYY-MM-DD HH:MM by session-close skill. Decision_Log tail: D-N most recent.*
```

4. **Output a one-line confirmation** to the user — e.g., "STATUS.md updated. Most recent decision logged: D-33."

## Format rules

- STATUS.md stays under 50 lines total.
- Replace, don't append. STATUS.md is current-state only — Decision_Log carries history.
- "Last verified" line gets the absolute date and a one-line summary, nothing more.
- "Top 3 priorities" is exactly 3, in priority order. If fewer than 3 are active, say "(no other active priorities)".
- Blockers table only includes items that are actually blocked. Skip if everything is unblocked.
- Footer line carries the timestamp + last decision number for traceability.

## Quality bar

STATUS.md is correct if:

- Reading STATUS.md alone tells the next session exactly where to start
- A reader unfamiliar with the project can identify top priorities and blockers in under 30 seconds
- No information critical to the next session is buried in source files only

## Anthropic best-practice notes

- The end-of-session ritual is a known reliability pattern for governed work — reduces re-entry time, eliminates the "what was the latest?" question class.
- File replacement (not append) keeps STATUS.md a state file rather than a journal. History lives in Decision_Log; current state lives here.
- Pair this skill with `session-brief` for end-to-end session bookending.
