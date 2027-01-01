# AGENTS.md — SEOmarketeer Redirect Manager

## Project
- WordPress plugin: redirect management (301/302/307/308/410/451), auto-301 on slug change, 404 logging, CSV import/export.
- For site owners and SEOs running WordPress.
- Plugin page: https://wordpress.org/plugins/sm-redirect-manager/
- Repo: https://github.com/MysteryB0x/sm-redirect-manager
- Live site with the plugin installed (used for manual testing): https://seomarketeer.eu

## Stack
- PHP 8.1+ (CI matrix 8.1–8.4), WordPress 6.0+.
- No runtime PHP dependencies (composer.json is PSR-4 autoloading only).
- Admin UI is vanilla JS/CSS in `assets/` — no JS build step.
- Database: two custom tables created via `dbDelta` on activation: `{prefix}sm_redirects`, `{prefix}sm_404_logs`.

## Structure
- `sm-redirect-manager.php` — bootstrap: constants, PHP version gate, autoloading, activation/deactivation hooks, boots `Plugin` on `plugins_loaded`.
- `src/Plugin.php` — composition root: wires services, registers hooks, fires `sm_redirect_manager_booted`.
- `src/Engine/` — `RedirectEngine` (front-end redirect, loop protection), `RuleMatcher` (exact/wildcard/regex).
- `src/Hooks/` — `SlugMonitor` (auto-redirect on published slug change), `Tracker404` (404 logging, GDPR IP anonymisation).
- `src/Admin/` — `AdminController` (menu, quick add, settings, CSV), `RedirectsListTable`, `LogsListTable`.
- `src/Database/` — `Installer` (schema, cron, multisite lifecycle), `RedirectRepository`, `LogRepository`.
- `src/Service/` — `CsvService`, `RedirectValidator`.
- `src/Model/`, `src/Enum/`, `src/Contracts/`, `src/Support/` — DTOs, enums, interfaces, `Url`/`Settings` helpers.
- `assets/js/`, `assets/css/` — admin UI.
- `.wordpress-org/` — WP.org banner, icon, screenshots.
- `uninstall.php` — removes data only if the owner opted in via settings.

## Commands
- Dev dependencies (optional): `composer install` — without `vendor/`, the bundled `src/Autoloader.php` is used.
- Lint (same as CI): `find . -name '*.php' -not -path './vendor/*' -print0 | xargs -0 -n1 php -l`
- Tests: no test suite in the repo; CI = PHP lint + WordPress Plugin Check (`.github/workflows/ci.yml`). No local PHPCS/PHPUnit setup.
- Build (CI-mirror, applies `.distignore`): `mkdir -p /tmp/build/sm-redirect-manager && rsync -a --exclude-from=.distignore ./ /tmp/build/sm-redirect-manager/`
- Manual testing: done directly on https://seomarketeer.eu, where the plugin is installed (no local dev environment).

## Deploy
1. Bump the version in all three places in one commit: header `Version:` in `sm-redirect-manager.php`, `SM_REDIRECT_MANAGER_VERSION` constant, `Stable tag:` in `readme.txt`. They must match or deploy fails.
2. Merge to `main` → `.github/workflows/deploy.yml` runs automatically: version check → build with `.distignore` → Plugin Check → commit trunk + tag to WordPress.org SVN → create git tag + GitHub Release with installable zip.
3. Manual: push a tag `X.Y.Z` (must match the plugin version) or run `Deploy to WordPress.org` via workflow_dispatch.
4. Artwork/readme-only changes (`.wordpress-org/`, `readme.txt`) update the WP.org page without a release, but only if that version is already tagged — otherwise the release deploy publishes them.
5. Secrets (names only): `SVN_USERNAME`, `SVN_PASSWORD` (WordPress.org account).

## Conventions
- PHP: `declare(strict_types=1)` in every file; tabs; WordPress coding style (spaces inside parens).
- PHP 8.1+ features are fine (enums are used in `src/Enum/`); but `sm-redirect-manager.php` must stay parseable by older PHP.
- One class per file, `final` classes, `@package SEOmarketeer\RedirectManager` docblocks.
- DI via constructor in `Plugin::boot()`; services implement `HookableInterface::register()`.
- Translations: all user-facing strings through `__()`/`_e()` etc. with text domain `sm-redirect-manager` and a `translators:` comment.
- Branch from `main`, work on a feature branch, open a PR; CI runs on PRs and on `main`.
- Commit messages: imperative ("Release 1.0.2: …", "Rename display name to …").

## Config
- No `.env` file; configuration is WordPress options, not environment variables.
- Option `sm_redirect_manager_settings` keys: `enable_404_log`, `auto_slug_redirects`, `anonymize_ip`, `ignore_bots`, `log_retention_days`, `remove_data_on_uninstall`.
- Option `sm_redirect_manager_db_version` — stored schema version (triggers `Installer::install()` on mismatch).
- Constants (bootstrap only): `SM_REDIRECT_MANAGER_VERSION`, `SM_REDIRECT_MANAGER_DB_VERSION`, `SM_REDIRECT_MANAGER_MIN_PHP`, `SM_REDIRECT_MANAGER_FILE`, `SM_REDIRECT_MANAGER_PATH`, `SM_REDIRECT_MANAGER_URL`.
- Cron hook `sm_redirect_manager_purge_404_logs` (daily retention purge).
- Object cache group `sm_redirect_manager`.
- GitHub secrets: `SVN_USERNAME`, `SVN_PASSWORD`.

## Do not touch
- The three version strings — keep them in sync; change only in a release commit.
- `.wordpress-org/` artwork and `readme.txt` (drives the WP.org page).
- `dbDelta` SQL in `src/Database/Installer.php` — strict formatting rules: one column per line, two spaces after `PRIMARY KEY`, 191-char prefix indexes on long keys.
- `.distignore` / `.gitattributes` — control what ships to WordPress.org.
- `sm-redirect-manager.php` graceful-bail block (must show a notice, not a fatal, on old PHP).
- The absence of a `Plugin URI` header — WP.org requires it to differ from `Author URI`.
- `uninstall.php` opt-in behavior (safe default: keep data).
- `.github/workflows/*` deploy logic.

## Gotchas
- Version bump in 3 places; any mismatch fails the deploy job.
- Plugin Check runs against the dist build (after `.distignore`), not the repo tree — CI-only files are fine in the repo.
- Assets-only deploys are skipped for not-yet-released versions; release first, then push artwork.
- Multisite: per-site tables; use `switch_to_blog()`/`restore_current_blog()`, honor `wpmu_drop_tables`.
- utf8mb4 InnoDB key-length limit is why indexes use `(191)` prefixes.
- The plugin must keep working without `vendor/` (fallback autoloader).
- Object-cache aware: flush the cache group when redirect data changes.

## Working memory
- At the start of every session, read `docs/ai/PROGRESS.md`.
- For any task with more than 2 steps: write the plan as a checklist in `docs/ai/PROGRESS.md` first.
- After each finished step: tick it off, note decisions and changed files, write the next step.
- Keep PROGRESS.md short; move finished tasks to `docs/ai/DONE.md`.
- Work on a branch, never commit to main; open a PR.
- Use subagents for searching the codebase.
