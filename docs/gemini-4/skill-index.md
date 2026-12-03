# Skill index (1 line each, pasted into {{SKILL_INDEX}})

- paperclip: heartbeat, issue API, status/blocked rules, comments.
- pib-git-workflow: branching, commits, PR rules.
- pib-autonomy: what you may do alone vs escalate.
- pib-server-code-rules: shared installs, worktrees, server do/don't; never kill processes by name/pattern/port, kill only PIDs you started.
- pib-design-seo-gate: design, SEO and GEO gate before web builds.
- code-review: review checklist for a diff or PR.
- plugin-seo-pib-seo-sprint, plugin-crm-*, plugin-social-*, plugin-billing-*: domain workflows per plugin.
- research, grounded-citations: sourced answers.

# Split rules (what moves out of AGENTS.md into skills)
1. Per-domain workflows, CLI guides, runbooks (pib-root list, China2SA, staging, demo-publish, plugin-deploy-now): to a skill/refs file, loaded on demand.
2. Review and QA checklists: to code-review / dogfood skills.
3. Duplicate tool instructions and few-shot tool examples: delete (tool schemas already carry them).
4. Negative style bans ("never X, never Y"): replace with the Style line above.
5. Dated incident notes ("added 2026-11-03"): delete or move to wiki; keep only the rule.
6. Keep in AGENTS.md: identity, hard stops, non-obvious gotchas, done means. Budget: < 3,072 bytes rendered, check with:
   wc -c AGENTS.md
