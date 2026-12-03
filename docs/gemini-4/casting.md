# Cross-lab fleet casting (PAR-16194)

Rule: no single model plans, codes AND verifies the same work.

| Role | Model | Notes |
|---|---|---|
| Planner / Reviewer | Gemini 4 Neon, effort high | xhigh only for stuck debugging |
| Bulk implementation | ~50% Gemini 4 Hydrogen (Ultra sub), ~50% Claude Sonnet 5.5 (Claude sub) | splits load, ends 84-97% weekly Claude pauses |
| Verification | Claude reviews Gemini-authored PRs; Gemini 4 Neon (high) reviews Claude-authored PRs | reviewer lab != author lab |
| Aux (compress/title) | gemini-4-hydrogen, fallback tencent/hy4-flash:free | |

Pilot: Ada + Sam + one reviewer seat. Success: no new run failures vs prior week, first-pass review rate not below baseline (Cockpit), cache hit visible. Then roll out in waves of ~5 seats.

Rollout steps per seat: render slim AGENTS.md from template (< 3 KB), move removed content into skills, switch the seat's Hermes profile to geminisub, run one real ticket, compare.

Smoke test for geminisub (after OAuth): `hermes -p geminisub chat -q "reply OK"` returns OK; one tool call (read_file) works; one compression run (`/compress`) uses gemini-4-hydrogen.

Status 2026-12-03: template, skill-index split rules, staged config done. Blocked: provider OAuth.
