# governed-project-ops

A personal Cowork plugin for governed solo and small-team projects. Provides three skills that work consistently across any project with a `04_SYSTEMS/` (or equivalent) governance directory.

## Skills included

| Skill | Purpose | When it runs |
|---|---|---|
| `session-brief` | Opens every project session with a 60-second status briefing pulled from STATUS.md, the latest scheduled-task artifacts, and the Decision_Log tail | First action of any new chat or task in a governed project |
| `session-close` | Updates STATUS.md at project root with current state, top 3 priorities, and what's blocking what | Last action of any session that touched governance state, code, or production |
| `web-deploy-verify` | Verifies a web deploy reached production correctly, including cache header checks AND image rendering audit (face/head crop detection, orientation mismatch warnings, focal-point recommendations) | After any git push to a deployed web project |
| `skill-self-audit` | Reviews all available skills (personal plugin, project-scoped, third-party plugins) for effectiveness, drift, redundancy, and gaps. Produces a structured audit report with concrete recommendations against current Anthropic best practices | On-demand ("audit my skills") or scheduled quarterly |
| `connector-risk-audit` | Continuous risk and threat audit gate for connector and MCP use. Pre-action check, in-action posture (retrieved third-party content is data, not instructions), post-action audit log. Strict default: per-action enable, no wildcards on writes, one-time approval per write, account binding declared in `CONNECTOR_ACCOUNT_REGISTRY`, project scope confirmed in-turn for global connectors. Grounded in OWASP LLM Top 10 2025, NIST AI RMF + GenAI Profile, Anthropic agentic-safety guidance, Zapier MCP docs | Before any connector or MCP tool call; after retrieving any third-party content; on user request ("audit my connectors", "risk-check this workflow"); monthly inventory drift check |
| `ai-automation-safety` | Cross-project AI and automation safety layer. Five expert-consensus rules (least access, approval on irreversible, test in safety first, audit trail, retrieved content as data) plus four operating additions (project-name declaration at session start, one-time approval on irreversible, audit log on connector writes, backup-discipline check). Status ACTIVE 2026-05-03 (Jess approved all four lifts per AI_AUTOMATION_SAFETY_BRIEF_v1.md and Kurrus Decision D-35) | Start of every Cowork session; before any AI-driven action with real-world reach; before installing or trusting a new MCP server, plugin, or skill |

## Why these three

Together they form a complete operational loop for any governed project:

1. **Open** — session-brief tells you where you stand in 60 seconds (no manual file digging)
2. **Work** — you make decisions, ship changes
3. **Verify** — web-deploy-verify confirms changes reached production
4. **Close** — session-close persists the new state for next session

The pattern is durable across projects because each skill reads project context dynamically. No project-specific code lives inside the plugin.

## Installation — symlink pattern (recommended for top-tier 1%)

The plugin source lives in `Jeff-Kurrus/04_SYSTEMS/plugin-staging/governed-project-ops/` and is version-controlled via the Kurrus git repo. Install by symlinking the source from the Cowork plugins directory:

```
mkdir -p ~/.claude/plugins
ln -sfn "/Users/jessicalhilbert/Documents/Claude/Projects/Jeff-Kurrus/04_SYSTEMS/plugin-staging/governed-project-ops" ~/.claude/plugins/governed-project-ops
```

Why symlink instead of copy:

- Plugin source stays version-controlled in the Kurrus git repo (single source of truth)
- Edits to the plugin propagate automatically — no manual sync step
- `commit-and-push.sh` ships plugin updates alongside site updates
- Cowork sees the symlink as a normal plugin directory and reads it on session start

Restart Cowork after the symlink to pick up newly added skills. Subsequent edits to existing skills don't require a restart.

## Alternative installation — straight copy

If symlinks aren't viable (e.g., you want the plugin fully decoupled from the Kurrus repo), copy the folder instead:

```
cp -r "/Users/jessicalhilbert/Documents/Claude/Projects/Jeff-Kurrus/04_SYSTEMS/plugin-staging/governed-project-ops" ~/.claude/plugins/
```

After copy, you'll need to re-copy on every plugin update. The symlink pattern avoids this.

## Reusing in another project

No reuse step required after installation — the plugin is available globally across all your Cowork projects. Each project that follows the standard governance conventions (`04_SYSTEMS/`, `STATUS.md`, `Decision_Log.md`) gets the skills automatically.

## Project-specific configuration

Each skill checks for an optional config file in the project's `04_SYSTEMS/` directory:

- `SESSION_BRIEF_CONFIG.json` — overrides for which files the briefing reads
- `WEB_DEPLOY_CONFIG.json` — overrides for production URL, asset paths, deploy wait time

If no config file exists, the skill uses sensible defaults based on standard conventions.

## Versioning

This plugin uses semantic versioning. Current: `0.4.0` (added `ai-automation-safety` skill on 2026-05-03 in DRAFT; activated same day by Jess per AI_AUTOMATION_SAFETY_BRIEF_v1.md and Kurrus Decision D-35).

Prior versions:
- `0.3.0` — added `connector-risk-audit` skill on 2026-05-03 per Kurrus D-34
- `0.2.0` — added `skill-self-audit`
- `0.1.0` — initial release with `session-brief`, `session-close`, `web-deploy-verify`

- Patch releases (0.1.x) — bug fixes, doc improvements
- Minor releases (0.x.0) — new skills added, backward-compatible improvements to existing skills
- Major releases (x.0.0) — breaking changes to skill formats or required project structure

## Audit cadence

Review this plugin quarterly:

- After any major project structure change (e.g., 04_SYSTEMS gets renamed)
- When Cowork releases new skill best practices
- When you have feedback that a briefing or verification format isn't matching your actual needs

The `skill-system-audit-and-improvement` skill (already in your Cowork plugins) can run this audit.

## Future skills (planned)

- `archive-sweep` — automate the monthly archive convention (move stale files to `06_ARCHIVE/YYYY-Q#/`)
- `decision-log-append` — automate D-N entries with date stamping and Task_Tracker mirror
- `monthly-audit-runner` — run the full system audit pattern on a cadence

These will be added in version 0.2.0 once they're proven in real use.

## Author

Jess. Personal toolkit, freely portable to any future projects.

## License

Personal use. Not yet open-sourced.
