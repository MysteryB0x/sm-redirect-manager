# Progress
_Last updated: 2027-01-01 by Qwen3.8-abliterated (ollama)_

## Current task
None — ask Robin. (Repo state is clean: on branch `ai-memory`, only untracked working-memory files; no open PRs or issues; no TODO/FIXME in code.)

## Plan
- [x] Commit `AGENTS.md` + `docs/ai/` on `ai-memory`, push, open PR against `main`
- [ ] Optionally delete stale local branch `ai-autoload` (already merged as PR #1) — confirm with Robin

## Done (current task)
- Wrote `AGENTS.md` (project briefing, verified against source files, workflows, git log)
- Created `docs/ai/PROGRESS.md`, `docs/ai/DONE.md`
- Robin confirmed: manual testing on https://seomarketeer.eu; no local lint/test setup; answers folded into AGENTS.md
- Committed all working-memory files, pushed `ai-memory`, opened PR #2 against `main`

## Decisions
- AGENTS.md config section documents WordPress options (no `.env` exists in repo)
- Manual testing = live site seomarketeer.eu (no local dev env committed)
- Keep `AGENTS.md` in repo root; CLAUDE.md and opencode.json already point to it

## Open questions
- Any feature or fix Robin wants next, or is the plugin "done" until user feedback from WP.org?

## Next step
None — ask Robin which task is next (see Open questions).

## Recent context
- 2027-01-01: "Autoload agent context" merged (PR #1) — CLAUDE.md/opencode.json wiring for agent sessions
- 2026-09-29: Released 1.0.1 (WP.org artwork/screenshots/table fixes) and 1.0.2 (clean release package)
- 2026-09-29: Added auto-release workflow (main with untagged version → deploy) and tag-push deploy
- 2026-09-28: Initial release 1.0.0; removed Plugin URI; renamed to "SEOmarketeer Redirect Manager"
