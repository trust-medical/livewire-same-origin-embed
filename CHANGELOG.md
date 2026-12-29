# Changelog

## 0.2.4 - 2026-12-29

- **Security:** raised the minimum Livewire version to 4.4.14 (`livewire/livewire` `^4.4.14`). Livewire 4.3.2 through 4.4.13 is affected by GHSA-cj62-77f8-5j8p (critical, unauthenticated remote code execution via components using `WithPagination`). This package does not use `WithPagination` itself, but consuming applications may register paginated components with the bridge, and the previous constraint allowed vulnerable versions. There is no workaround other than upgrading.
- Consuming applications must run `composer update trust-medical/same-origin-livewire-bridge livewire/livewire` and confirm that `composer show livewire/livewire` reports 4.4.14 or later. If you believe an application was targeted before upgrading, rotate `APP_KEY` and any credentials stored in its configuration after upgrading.
- Updated the development lock files to resolve the remaining `composer audit` / `npm audit` advisories (including `laravel/framework`, `laravel/pint`, `guzzlehttp/*`, `symfony/*`, `vlucas/phpdotenv`, `cross-spawn`, `ws`, `minimatch`, `parse5`). Dev constraint raised to `jsdom` `^29.1.1`, which requires Node.js 20.19+, 22.13+, or 24+ for running the JS tests.
- No runtime code changed. `dist/` is unchanged.

## 0.2.3 - 2026-11-25

- Raised the minimum Livewire version to 4.4.8 (`livewire/livewire` `^4.4.8`). Livewire 4.3.x is affected by GHSA-mhf7-xp6r-6qrc (authorization bypass in `#[Authorize]`) with no 4.3 backport, so 4.3 is no longer supported. Consuming applications on Livewire 4.3 must run `composer update livewire/livewire` (to 4.4.8 or later) when updating this package.
- CI matrix now tests Livewire 4.4 (PHP 8.3/8.4, Laravel 12/13).
- Updated the development lock files to resolve Dependabot / `composer audit` / `npm audit` advisories: `laravel/framework`, `livewire/livewire`, `symfony/*` (`http-foundation`, `http-kernel`, `mime`, `routing`, `yaml`), `league/commonmark`, `league/flysystem`, `guzzlehttp/guzzle`, and dev tooling (`vite`, `vitest`, `source-map-js`, `minimatch` via `@typescript-eslint`). Dev constraints raised to `vite` `^8.1.6` and `vitest` `^4.1.12`.
- No runtime code changed. `dist/livewire-bridge.js` is byte-identical; only `dist/livewire-bridge.js.map` changed (the newer Vite now emits the `names` field).

## 0.2.2 - 2026-10-05

- Added Laravel 13 support alongside Laravel 12 (`illuminate/*` `^12.0|^13.0`; tested with Testbench 10 and 11, PHP 8.3/8.4, Livewire 4.3).
- The default `render_middleware` and the route fallback now use `PreventRequestForgery` when available (Laravel 13) and `ValidateCsrfToken` otherwise (Laravel 12). A published config naming `ValidateCsrfToken` continues to work. Config keys are unchanged.
- Added `Sec-Fetch-Site` tests (`same-origin`, `same-site`, `cross-site`, `none`, absent, plus `useOriginOnly` / `allowSameSite`). Bridge endpoints are not rejected by Laravel 13's origin verification with default settings. No runtime behaviour changed.
- CI matrix now covers Laravel 12 and 13. Dev constraint for PHPUnit widened to `^11.5|^12.0` (required by Testbench 11).

## 0.2.1 - 2026-07-28

- Pinned the transitive `brace-expansion` dependency to `5.0.8` via npm `overrides` to resolve a high-severity DoS advisory (GHSA-mh99-v99m-4gvg) flagged by `npm audit` in CI. No runtime code changed; `dist/livewire-bridge.js` is unaffected.

## 0.2.0 - 2026-07-28

- The bridge startup sequence (`GET /livewire-bridge/session` → `POST /livewire-bridge/render`) now recovers from an expired CSRF token/session (HTTP 419) instead of dead-ending on a generic error: it shows a `confirm()` dialog and reloads the page if the visitor accepts, matching Livewire's own session-expired recovery. Shown at most once per page load.
- Added `session_expired_message` and `confirm_on_session_expired` to `config/livewire-bridge.php`, returned to the client via the session endpoint so the message can be localized server-side without editing the host page. Overridable per host page via `data-session-expired-message` / `data-confirm-on-session-expired` on the bridge `<script>` tag.
- After updating, republish the config (`php artisan vendor:publish --tag=livewire-bridge-config --force` or reapply local overrides) to pick up the two new keys, and run `composer update trust-medical/same-origin-livewire-bridge` in consuming applications.

## 0.1.0 - 2026-07-20

- Initial implementation of the same-origin-only Livewire bridge package.
- Added Laravel routes, config publishing, Origin validation, component registry, render/session controllers, TypeScript client, CSS, tests, CI, and documentation.
- Added official support for PHP 8.3 alongside PHP 8.4.
