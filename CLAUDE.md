# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A bespoke WordPress theme plus companion plugin for the ARL recreational hockey league site (arlhockey.ca),
running on SportsPress (Pro) and WooCommerce. WordPress 6.9+, PHP 8.3+ at runtime. Local dev needs PHP 8.4
(the plugin's PHPUnit 13), Composer and Node 22.

| Piece | Path | Owns |
|---|---|---|
| Theme | `themes/blueline/` | Presentation: templates, CSS/JS, the Appearance > Blueline settings panel, homepage modules, team flyout, My Account page *renderers*, WooCommerce/SportsPress template overrides |
| Plugin | `plugins/blueline-core/` | Data, URLs and behaviour that must survive a theme switch: player claim flow, photo upload, avatars, My Account endpoints/menu, mail wrapper, checkout fixes, SEO/social meta, security headers/CSP, search and privacy hardening |
| mu-plugin | `mu-plugins/arl-domain-router.php` | Serves Blueline on arlhockey.ca and the classic theme on rookiehockey.ca from one install (`docs/DOMAINS.md`) |

## Commands

```sh
# Theme (run in themes/blueline)
composer install && npm ci
npm run build        # compile assets/src -> assets/dist (dist is COMMITTED)
npm run check        # full gate: lint:css, lint:js, test:js, tokens:check, composer test, composer lint
composer test        # PHPUnit only
vendor/bin/phpunit --filter CurrentSeasonTest          # one test class/method
vendor/bin/phpunit --random-order-seed=<N>             # reproduce an order-dependent failure
node --test assets/src/js/team-flyout.test.mjs         # one JS test (tests are *.test.mjs next to source and in tools/)
npm run tokens:check # colour-contrast/token contract (tools/check-contrast.mjs)
npm run test:e2e     # Playwright against a disposable WP sandbox (CI runs it)

# Plugin (run in plugins/blueline-core)
composer install
composer test && composer lint

# Repo root
scripts/deploy-plugin.sh staging   # then scripts/deploy-theme.sh staging; both refuse production
scripts/check-template-versions.sh # template-override drift vs staging's plugin originals
php scripts/release/guard.php vX.Y.Z
```

Staging deploy is manual: merging to `main` deploys nothing. Production is never deployed from here; the owner
installs releases. `scripts/lib/hosts.env` (gitignored, copy from `.example`) holds the SSH hosts.

## Gates and conventions that CI enforces

- **`assets/dist/` must match a fresh build.** CI rebuilds and diffs. Any CSS/JS change means running
  `npm run build` and committing `assets/dist`. Two open PRs that both rebuild conflict on dist: merge `main` and
  rebuild, never hand-resolve generated files.
- PHPUnit (both suites) runs in **random order** and fails on warnings, risky tests and tests with no assertions.
- PHP follows WordPress Coding Standards via `phpcs.xml.dist`. Text domain `blueline` (theme) or `blueline-core`
  (plugin), global prefix `blueline`.
- Colours and spacing come from design tokens (`docs/DESIGN.md`, `tools/tokens.json`); contrast ratios are asserted
  by `tokens:check`. Don't hard-code new colour values.
- Add a line under `## [Unreleased]` in `themes/blueline/CHANGELOG.md` for user-visible changes.
- Conventional commits (`feat:`, `fix:`, `refactor:`, `chore:`, scope like `theme` / `blueline-core`).
- The repo is public: never commit real host names, IPs, member data or secrets. Test data must be obviously fake.
- Optional pre-commit hook (`git config core.hooksPath .githooks`) runs the theme gate when theme files are staged;
  it refuses to commit a staged file that also has unstaged edits. Run the plugin gate yourself.

## Theme architecture

- **`functions.php` is an explicit `require_once` chain** of everything in `inc/`, with ordering comments where one
  file calls another's functions at load. `tests/IncRequireCoverageTest.php` fails if any `inc/**/*.php` is not
  referenced from `functions.php`, so a new `inc/` file must be added there. `inc/cli/` is only required under WP-CLI.
- **Asset bundles:** a core bundle (`assets/src/js/index.js` + `assets/src/css/index.css`, the chrome on every page)
  plus feature bundles (sportspress, homepage, woocommerce, forms, account, occasions, announcement,
  floating-next-game, sponsors, …), each a webpack entry in `webpack.config.js`. `inc/enqueue.php`
  (`blueline_theme_bundles()`) loads each only where its markup can render. Feature CSS/JS goes in its feature
  bundle, not core. Asset versions come from webpack's `*.asset.php` hashes; `BLUELINE_VERSION` is only a fallback.
- **Settings:** one option, `blueline_settings`, managed under `inc/settings/` (defaults, sections, sanitize,
  import/export, snapshots, validation, Site Health, page cache purge) and exposed via `wp blueline settings …`.
- **Template overrides** in `woocommerce/` and `sportspress/` each record the original's path and `@version` in their
  header. After a vendor plugin update, run `scripts/check-template-versions.sh` and re-apply edits on DRIFT
  (procedure in `docs/OPERATIONS.md`).
- **Updater:** `inc/updater*.php` offers GitHub releases in wp-admin, verifying a signed `manifest.json` and the zip's
  sha256. Release flow and the four places the version must agree (`style.css`, `BLUELINE_VERSION`, `package.json`
  + `package-lock.json`, CHANGELOG heading) are in `docs/RELEASING.md`.
- **Tests** use WordPress/WooCommerce/SportsPress stubs from `tests/bootstrap.php`, not a real WordPress. Each test
  file `require_once`s the exact `inc/` files it exercises. `Blueline_Test_Isolation_Extension` resets request state
  between tests. `tests-browser/` is run by hand against a full local clone; `tests-e2e/` runs in CI.

## Plugin architecture (`plugins/blueline-core/README.md` has the full module guide)

- `blueline_core_boot()` runs on `after_setup_theme` priority 1 and requires each module in `includes/modules.php`
  in order (order pinned by `BootTest`). If a pre-1.1.0 Blueline theme is active, nothing loads. Missing module
  files are logged, shown to admins and reported in Site Health rather than fatal.
- Cross-module and theme calls go behind `function_exists()`; `blueline_core_module_loaded( 'slug' )` reports
  what's running.
- **The plugin never reads `blueline_settings`.** The theme feeds it through filters
  (`blueline_core_account_endpoint_enabled`, `blueline_core_email_brand`, etc.). The theme must also keep working
  without the plugin.
- Don't flush rewrite rules in modules: register endpoints on `init` (< 99) and let the plugin's one-time flush after
  activation/version bump handle it.
- Plugin tests reuse the theme's `tests/bootstrap.php`, then `tests/stubs-extra.php` and `tests/stubs/<slug>.php`.
  Put plugin-only stubs in the plugin, never in the theme bootstrap.
- New plugin-owned options go into `uninstall.php`. The plugin version lives in three places that must agree:
  `Version:` header, `BLUELINE_CORE_VERSION`, `readme.txt` Stable tag (checked by `scripts/release/plugin-guard.php`).
- **Current season** has one source of truth: `blueline_core_current_season_id()` in `includes/season/season.php`.
  The theme carries a byte-identical copy at `themes/blueline/inc/current-season-core.php`. Edit the plugin file and
  copy it over; both suites' `CurrentSeasonTest` check the copy.

## Further docs

`docs/OPERATIONS.md` (deploy order, rollback, hosting-specific code, CSP, season flip), `docs/RELEASING.md`,
`docs/DOMAINS.md`, `docs/DESIGN.md`, `docs/PRODUCT.md`. `docs/superpowers/` holds past specs and plans.
