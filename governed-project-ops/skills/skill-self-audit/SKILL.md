---
name: skill-self-audit
description: Reviews the user's available skills (personal plugin skills, project-scoped skills, and installed third-party plugin skills) for effectiveness, drift, redundancy, gaps, and alignment with current Anthropic skill design best practices. Produces a structured audit report with concrete recommendations. Use on-demand ("audit my skills", "review my skills") or schedule quarterly. Generic across users.
---

# skill-self-audit

**Purpose.** Skills decay silently. Descriptions stop matching reality, output formats diverge from current best practice, redundant skills proliferate, and gaps emerge as workflows evolve. Top-tier operators audit their skill set on a cadence to stay sharp. This skill runs that audit.

**When to run.**

- User asks: "audit my skills", "review my skills", "are my skills still useful", "skill check"
- Quarterly (recommended schedule via Cowork scheduled tasks)
- After any major change to the user's workflow that might affect what skills are useful
- Before adding a new skill (audit catches "do you already have one that does this?")

## What this skill does

1. **Inventory all available skills.** Use Cowork's skill listing to enumerate:
   - User's personal plugin skills (e.g., from `~/.claude/plugins/<plugin-name>/skills/`)
   - Project-scoped skills (in any `04_SYSTEMS/skills/` or equivalent)
   - Installed third-party plugin skills (Anthropic-managed and other plugin authors)

2. **For each skill, evaluate against five dimensions:**

   **a. Description quality** — does the description clearly state when the skill should fire? Per Anthropic best practice, descriptions must be specific (e.g., "Opens every project session with a 60-second status briefing pulled from STATUS.md and Decision_Log") not vague (e.g., "Helps with sessions"). Vague descriptions cause the skill to either over-fire or never fire.

   **b. Body coherence** — is the skill body internally consistent? Does it specify clear when-to-run / when-NOT-to-run boundaries? Does it have a quality bar?

   **c. Format consistency** — does the skill output a predictable, formatted result, or does it vary every invocation? Top-tier skills produce the same shape every time.

   **d. Drift / staleness** — references to deprecated tools, old conventions, or stale file paths? Skills written months ago often reference things that have moved or been renamed.

   **e. Redundancy / gaps** — is this skill the only one handling its pattern, or do two skills overlap? Is there a workflow gap a new skill should cover?

3. **Cross-check against the user's stated workflows.** Read project STATUS.md, recent Decision_Log entries, and recent session activity to identify the top 5-10 workflows the user actually runs. For each workflow, confirm a skill exists. Flag workflows without a skill as gaps.

4. **Cross-check against current Anthropic skill design best practices.** The reference standard:
   - Skill name uses lowercase-with-hyphens
   - Frontmatter has both `name` and `description`
   - Description includes specific trigger language and use cases
   - Body has clear sections (Purpose, When to run, When NOT to run, What this skill does, Quality bar)
   - Skills are focused (single coherent purpose, not multi-tool grab bags)
   - Skills don't reinvent functionality already in core Claude tools

5. **Produce an audit report in this exact format:**

```markdown
# Skill Self-Audit — YYYY-MM-DD

**Skills inventoried:** N total (X personal + Y project + Z third-party plugin)

## Top recommendations (ranked by leverage)

1. **<action> — <skill name>**
   - Issue: <one line>
   - Recommended fix: <one line>
   - Effort: <low / medium / high>

## Personal plugin skills

### <skill name> — STATUS: keep as-is | update | retire | merge with X
- Description quality: <PASS / weak / missing>
- Body coherence: <PASS / issue>
- Drift detected: <none / specific items>
- Recommended action: <none / specific edits>

(repeat for each personal skill)

## Project-scoped skills (if any)

(same format)

## Third-party plugin skills — observations

Skills from third-party plugins can't be edited directly, but can be:
- **Replaced** with a personal plugin skill if the third-party version isn't matching the user's needs
- **Adapted** by writing a personal skill that wraps or extends the third-party skill
- **Reported** as feedback to the plugin author

(list any third-party skills with notable issues + recommended user response)

## Workflow gaps

Workflows the user runs that have no skill coverage:
- <workflow> — recommended skill: <name + one-line spec>

## Effectiveness signals (if available)

If skill usage history is accessible:
- Most-fired skills (likely highest value)
- Never-fired skills (candidates for retirement)
- Skills that fired but produced unhelpful output (drift signal)

## Next audit due

YYYY-MM-DD (3 months from this audit)
```

6. **Surface the report in the chat.** Do not silently write the report to a file unless the user asks. Surface a concise summary with the top 3-5 recommendations and the file path of the full report.

7. **Persist the report** to `04_SYSTEMS/SKILL_AUDIT_YYYY-MM-DD.md` (in the user's active project) for future reference and trend-tracking across audits.

## Quality bar

The audit is correct if:
- Every skill in the inventory is evaluated against all five dimensions
- Every recommendation names a specific skill, a specific issue, and a specific fix
- Workflow gaps reference real workflows from the user's recent work, not hypothetical ones
- The report stays under 1500 words for a typical 20-skill inventory
- The user's first follow-up question is "let's do recommendation #1" or "any others I missed?", not "what does this mean?"

## Anthropic best-practice notes

- Skill descriptions are the single most important quality lever. A great skill with a vague description never fires. A mediocre skill with a sharp description fires reliably.
- Auditing on a cadence (quarterly) catches drift before it compounds. Auditing only when something breaks is reactive — top tier is proactive.
- Personal skills should match how the user actually works, not how they think they should work. Cross-checking against recent Decision_Log entries and STATUS.md grounds the audit in reality.
- This skill exists because Anthropic publishes skill design principles that evolve over time. New best practices emerge. The audit catches when the user's skills lag those updates.

## Configuration

If the user has `04_SYSTEMS/SKILL_AUDIT_CONFIG.json`, read it for overrides:

```json
{
  "personal_plugin_path": "~/.claude/plugins/governed-project-ops/",
  "project_skills_glob": "04_SYSTEMS/skills/",
  "audit_archive_path": "04_SYSTEMS/SKILL_AUDIT_*.md",
  "max_recommendations_in_summary": 5
}
```

Defaults match these conventions.

## Failure modes

- **Skills not enumerable.** If Cowork doesn't expose skill listing, fall back to scanning known plugin paths via filesystem reads. If even that fails, audit only the personal plugin's skills and note the limitation.
- **No prior workflow signal.** If STATUS.md and Decision_Log are empty, the audit can only evaluate skills against generic best practice — workflow-fit evaluation gets skipped with a note.
- **Skill output history not available.** Cowork may not expose per-skill firing history. If unavailable, skip the "effectiveness signals" section and note it.
