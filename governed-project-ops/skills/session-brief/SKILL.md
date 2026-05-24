---
name: session-brief
description: Opens every project session with a 60-second status briefing pulled from the project's governance files (STATUS.md, latest scheduled-task artifacts, Decision_Log tail, active to-do). Use as the FIRST action of any new chat or task in a governed project. Generic across projects — reads the project context from current working directory.
---

# session-brief

**Purpose.** Replace ad-hoc re-entry with a single consistent briefing pattern at the start of every new chat or task. The user never reads scheduled-task artifacts, audit reports, or stale handoff files. They read one briefing.

**When to run.** First action of any new chat or task in a governed project. A "governed project" has a `04_SYSTEMS/` directory (or equivalent governance folder) and at least one of: `STATUS.md`, `Decision_Log.md`, a numbered to-do file, or scheduled-task artifacts (e.g., `SITE_HEALTH_CHECK_*.md`, `SYSTEM_AUDIT_*.md`).

**When NOT to run.**

- One-off factual questions (e.g., "what time is it in NY?")
- Continuation of an existing chat where the briefing already happened this session
- The user explicitly says "skip the briefing" or immediately asks for a specific task

## What this skill does

1. **Detect project root.** Use the current working directory or any explicit project path the user named.

2. **Read these sources, in this order, only what exists:**

   a. `STATUS.md` at project root — the canonical current-state file. If present, this is the primary input.
   b. Latest scheduled-task artifacts in `04_SYSTEMS/`, by mtime: `SITE_HEALTH_CHECK_REPORT_*.md`, `SYSTEM_AUDIT_*.md`, `WEEKLY_DIGEST_*.md`, news refresh report, archive sweep report, etc. Read the most recent of each type.
   c. `04_SYSTEMS/Decision_Log.md` — last 50 lines via tail.
   d. Highest-numbered active to-do file in `04_SYSTEMS/` (e.g., `kurrus_todo_list_v4.md`) — top of file only (priorities and deadlines).
   e. `04_SYSTEMS/KURRUS_MASTER_BRIEF.md` or equivalent — only if STATUS.md is missing.

3. **Produce one briefing in this exact format, under 100 words total:**

```
**System health:** <one line — pass or specific issue with date>
**What changed since last session:** <2-3 bullets, only material changes>
**Top priority today:** <one line>
**Open questions for you:** <numbered, only if user input is required to proceed>
```

4. **Then await direction.** Do not run additional actions until the user responds.

## Format rules

- Under 100 words. If state is healthy and nothing changed, far fewer words.
- "What changed" is silent if nothing material changed.
- "Open questions" is silent if no user input is needed.
- No greetings, no apologies, no recap of past sessions.
- Dates use absolute format (2026-05-03), never relative (yesterday, last week).
- A claim with a specific date (last verified, deadline) attaches the date inline.

## Project-specific configuration

If the project has `04_SYSTEMS/SESSION_BRIEF_CONFIG.json`, read it for overrides:

```json
{
  "primary_state_file": "STATUS.md",
  "scheduled_artifacts_dir": "04_SYSTEMS/",
  "decision_log": "04_SYSTEMS/Decision_Log.md",
  "active_todo_glob": "04_SYSTEMS/*todo*v*.md",
  "include_master_brief_fallback": true
}
```

Defaults match the structure above. No config file means use defaults.

## Surface unsurfaced risks

If during the read you spot any of the following, append a one-line **Risk:** flag at the bottom of the briefing (still under 100 words total):

- Internal contradictions between active files (e.g., two files giving different statuses)
- Files past their stated retire date
- Decision Log gaps (e.g., D-N missing from Task_Tracker)
- Stale scheduled-task artifacts (no run in expected window)
- Deploy state mismatches (e.g., todo says shipped, production check disagrees)

## Quality bar

A briefing is correct if a session-restart from this briefing alone produces the same productive next action as a full re-read of all source files. If the user's first follow-up question is "what about X?" where X was in the source files, the briefing missed something material.

## Anthropic best-practice notes

- This skill exists because long-form re-entry destroys cognitive bandwidth. The briefing pattern is a known accessibility best practice for ADHD-affected operators and for anyone returning to complex governed work after time away.
- The skill is invoked by description match — the description above must clearly indicate when it fires (start of session in governed project).
- Skill output is plain markdown. No emojis. No padding. The format above is rigid by design — consistency over variety.
