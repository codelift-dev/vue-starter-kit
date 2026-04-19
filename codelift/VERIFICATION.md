# Verification log — laravel/vue-starter-kit

Docker-verified observation of upstream `laravel/vue-starter-kit`, and the
production-hardening gaps that motivate the commits on this fork's
`improvements` branch.

Laravel backend between vue-starter-kit and react-starter-kit is essentially
identical — same Fortify setup, same `AppServiceProvider`, same
`bootstrap/app.php`, same `config/logging.php`. So the finding set is parallel
to [codelift-dev/react-starter-kit](https://github.com/codelift-dev/react-starter-kit/tree/improvements).
Rather than hide that, this log records each finding independently and notes
where the fix differs from the React variant.

## Environment

All commands run inside `codelift/Dockerfile` (php:8.5-cli-bookworm + Node 22).
No language runtime is installed on the host (CodeLift spec §5-6).

| Item | Value |
|---|---|
| Verification date | 2026-04-19 |
| Upstream commit | `laravel/vue-starter-kit@1233a92` on `main` |
| Base image | `php:8.5-cli-bookworm` |
| PHP | 8.5.5 |
| Laravel Framework | 13.5.0 |
| Composer | 2.9.7 |
| Node / npm | 22.22.2 / 10.9.7 |
| Frontend | Vue 3 + Inertia |
| DB for tests | SQLite |

To reproduce:

```
docker compose -f codelift/docker-compose.yml build
docker compose -f codelift/docker-compose.yml run --rm app
```

## Baseline

Upstream `main`, no modifications: see the "Baseline result" block below,
updated after the first clean `docker compose run --rm app`.

## Issue catalogue

### A. Build fails with opaque error if `composer install` is skipped

**STATUS: valid.** Identical to the React variant. `@laravel/vite-plugin-wayfinder`
shells out to `php artisan wayfinder:generate` during Vite build; without
Composer dependencies, `artisan` cannot boot. The error does not mention
`composer install`.

**Fix**: Setup section in README calling out the composer-before-npm order.

### B. `.env.example` ships development defaults with no production hints

**STATUS: valid.** `APP_DEBUG=true`, `LOG_LEVEL=debug`, `SESSION_ENCRYPT=false`,
no `SESSION_SECURE_COOKIE`. Identical to the React variant.

**Fix**: inline production-override comments on the relevant keys.

### C. `config/app.php` hardcodes the timezone

**STATUS: valid.** `'timezone' => 'UTC'` at line 68, not env-driven.

**Fix**: `env('APP_TIMEZONE', 'UTC')`.

### D. No security response headers in the middleware stack

**STATUS: valid.** `bootstrap/app.php` appends only `HandleAppearance`,
`HandleInertiaRequests`, `AddLinkHeadersForPreloadedAssets`. No CSP / HSTS /
X-Content-Type-Options / X-Frame-Options / Referrer-Policy / Permissions-Policy.

**Fix**: new `SetSecurityHeaders` middleware, same shape as the React variant.
CSP still needs `'unsafe-inline'` in `script-src` because Inertia serializes
initial props into an inline `<script>` regardless of the frontend framework.

### E. No HTTPS scheme enforcement helper

**STATUS: valid.** No `forceScheme` / `forceHttps` / custom `TrustProxies` in
`app/` or `config/`.

**Fix**: `URL::forceScheme('https')` in `AppServiceProvider::configureDefaults`
guarded by `app()->isProduction()`.

### F. ~~Password rules~~

**STATUS: RESOLVED UPSTREAM.** `AppServiceProvider::configureDefaults` already
installs strong `Password::defaults` in production (min 12, mixed case, numbers,
symbols, `uncompromised()`). Identical to the React variant — already handled.

### G. Login throttle is per email+IP, no account lockout

**STATUS: valid.** `FortifyServiceProvider::configureRateLimiting` applies a
single `Limit::perMinute(5)->by($email.'|'.$ip)`. IP rotation bypasses.

**Fix**: layered `RateLimiter::for('login', ...)` returning an array — keep the
email+IP per-minute limit, add an email-only per-hour cumulative cap.

### H. 2FA available but not policy-enforced

**STATUS: design gap, not a defect.** Same as the React variant — 2FA is a
Fortify feature, available but opt-in, no admin-required policy.

### I. No separated logging channel for auth events

**STATUS: valid.** `config/logging.php` ships the default stack → single
channel. Auth events interleave with everything else.

**Fix**: add an `auth` daily channel (90-day retention) + `AuthActivitySubscriber`
listening to `Illuminate\Auth\Events\*` plus Fortify 2FA enable/disable.

### J. Settings endpoints: only password update is throttled

**STATUS: valid.** `settings/profile` PATCH and DELETE are un-throttled.

**Fix**: `throttle:10,1` on profile update, `throttle:3,1` on profile destroy.

## Upgrade plan

Each commit is standalone and cherry-pickable.

1. **A** — README Setup note
2. **B** — `.env.example` production-override comments
3. **C** — `config/app.php` env-driven timezone
4. **E** — `AppServiceProvider`: `URL::forceScheme('https')` in production
5. **D** — `SetSecurityHeaders` middleware + test
6. **G** — layered login rate limiter
7. **I** — `auth` log channel + `AuthActivitySubscriber` + test
8. **J** — throttle on profile update / destroy

Each must keep `docker compose run --rm app` green (baseline + any new tests).
