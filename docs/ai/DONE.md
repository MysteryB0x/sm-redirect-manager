# Done
_Archive — newest on top. Move tasks here when finished._

## 2027-01-01 — Working memory setup
Set up agent working memory: verified repo state (8 commits, no open PRs/issues), wrote `AGENTS.md` project briefing (stack, structure, commands, deploy, conventions, config, gotchas), created `docs/ai/PROGRESS.md` + this archive. Robin confirmed: live test site is https://seomarketeer.eu, no local lint/test setup.
Key files: `AGENTS.md`, `docs/ai/PROGRESS.md`, `docs/ai/DONE.md`

## 2027-01-01 — Autoload agent context (PR #1, commit 336aec2)
Wired agent sessions to repo context via CLAUDE.md and opencode.json.
Key files: `CLAUDE.md`, `opencode.json`

## 2026-09-29 — Release 1.0.2: clean release package (commit d5bcd2d)
Finalized the shipped package (dist build via .distignore).
Key files: `.distignore`, `sm-redirect-manager.php`, `readme.txt`

## 2026-09-29 — Release 1.0.1: WP.org artwork, screenshots, table layout fixes (commit 1921d40)
Key files: `.wordpress-org/`, `readme.txt`, `src/Admin/*ListTable.php`

## 2026-09-29 — Automated deploy to WordPress.org (commits 00cca93, d6007ea)
Deploy workflow: version-verify → dist build → Plugin Check → WP.org SVN + tag + GitHub Release; assets-only updates via separate workflow.
Key files: `.github/workflows/deploy.yml`, `.github/workflows/assets.yml`

## 2026-09-28 — Initial release 1.0.0 (commit de27751)
Full plugin: redirect engine (exact/wildcard/regex), slug-change auto-redirects, 404 logging with GDPR IP anonymisation, CSV import/export, admin UI, multisite support.
Key files: `sm-redirect-manager.php`, `src/**`, `assets/**`, `uninstall.php`
