---
name: verify-fidelidade
description: Build/launch/drive recipe for verifying Vale Desconto (apps/fidelidade-api + apps/fidelidade-web) end-to-end on a local dev instance. Use for the loyalty-card SaaS, NOT for Kaneo — for Kaneo use the `verify` skill instead.
---

# Verifying Vale Desconto changes

Vale Desconto is the loyalty-card SaaS in `apps/fidelidade-api` and
`apps/fidelidade-web`. It shares this monorepo with Kaneo and **nothing else**:
different ports, different database, different auth.

> Using the `verify` skill here sends you to ports 1337/5173 and the `kaneo`
> database, which is the wrong product. This file is the Vale Desconto one.

| | Vale Desconto | (Kaneo, for contrast) |
|---|---|---|
| API | **1338** | 1337 |
| Web | **5174** | 5173 |
| DB | `fidelidade` | `kaneo` |
| Packages | `@fidelidade/api`, `@fidelidade/web` | `@kaneo/api`, `@kaneo/web` |

## Does the environment exist yet?

Cloud containers are recreated often and come back with no dependencies and no
running Postgres. Check before assuming anything is broken:

```bash
ls node_modules/.bin/vitest >/dev/null 2>&1 && echo deps-ok || pnpm install --frozen-lockfile
pg_isready -h localhost || service postgresql start
```

First time on a fresh container, Postgres also needs its password and the four
databases (Kaneo's are needed because `pnpm test` at the root runs both suites):

```bash
su postgres -c "psql -tAc \"ALTER USER postgres WITH PASSWORD 'postgres';\""
for db in fidelidade fidelidade_test kaneo kaneo_test; do su postgres -c "createdb $db"; done
```

## Tests — no `.env` required

The integration setup sets every variable it needs and defaults to
`postgresql://postgres:postgres@localhost:5432/fidelidade_test`, so the suites
run on a bare container once Postgres is up. It also **refuses to run** against
a database whose name does not end in `_test`, which is the guard that keeps a
suite from truncating your dev data.

```bash
pnpm --filter @fidelidade/api test              # unit
pnpm --filter @fidelidade/api test:integration  # integration, needs Postgres
pnpm --filter @fidelidade/web test              # web unit/component
pnpm --filter @fidelidade/api --filter @fidelidade/web typecheck
npx biome ci .                                  # repo-wide; exits 0 with pre-existing warnings
```

**Run `typecheck` — it is not implied by anything else.** `vite build` does not
check types. A console once shipped navigating to routes that did not exist
with CI fully green, which is why the CI `typecheck` job exists at all. Scope it
to the two fidelidade packages: the Kaneo packages carry pre-existing type
errors from upstream.

Test files live outside the apps, in `tests/fidelidade-api/` (unit) and
`tests/fidelidade-api-integration/` (integration), reached by the vitest
configs' `include`. Looking for them under `apps/fidelidade-api/` finds nothing.

## Launching

`.env` at the repo root is shared by both products and is gitignored. The API
**refuses to boot** without `FIDELIDADE_AUTH_SECRET` (min 32 chars) — the crash
is a bare stack trace, so check this first when the API dies on startup.

```bash
pnpm --filter @fidelidade/api dev    # 1338, tsx watch
pnpm --filter @fidelidade/web dev    # 5174, vite
curl -s http://localhost:1338/api/health   # {"status":"ok"} — note the /api prefix
```

Health is at `/api/health`, not `/health`: the whole router mounts under `/api`.

### Gotchas that cost real time

- **Orphaned watchers.** `pkill -f "tsx watch src/index.ts"` does **not** match;
  the real cmdline is `node …/tsx/dist/cli.mjs watch src/index.ts`. Use
  `pkill -f "tsx/dist/cli.mjs watch"`. A missed watcher keeps port 1338, the new
  process dies with `EADDRINUSE` *in the log you are not reading*, and you spend
  twenty minutes wondering why your fix has no effect.
- **After `git stash`/`checkout` of a watched file**, restart the API rather than
  trusting the watcher. Restoring a file with `cp` may not retrigger it, and the
  server keeps serving the old code.
- Migrations run on API startup; a failed migration exits the process and the
  port goes dead.

## Driving it

Chromium and Playwright are preinstalled; `chromium.launch({ args: ['--no-sandbox'] })`
needs no other options. Sign in by posting to Better Auth, then drive the UI:

```js
await page.goto('http://localhost:5174/auth/entrar');
await page.fill('input[type="email"]', 'dono@local.test');
await page.fill('input[type="password"]', 'senha-dev-12345');
await page.click('button[type="submit"]');
```

Or with curl, keeping the cookie jar:

```bash
curl -s -X POST http://localhost:1338/api/auth/sign-up/email \
  -H 'Content-Type: application/json' -H 'Origin: http://localhost:5174' \
  -d '{"email":"dono@local.test","password":"senha-dev-12345","name":"Dono"}'
```

Always send `-H 'Origin: http://localhost:5174'`: CORS uses an allowlist built
from `FIDELIDADE_CLIENT_URL`.

**Signing in lands on `/onboarding`** when the account owns no shop. That is
correct, not a failure — and `/admin` still works from there, because the
console sits outside the `_app` layout on purpose.

### The admin console

Set `FIDELIDADE_PLATFORM_ADMIN_EMAIL` in `.env`, create that account, then
**restart the API** — the bootstrap runs at startup and is a no-op once any live
grant exists. It logs `promovido a administrador da plataforma`. The grant lives
in the `platform_admins` table and the middleware reads it per request, so a
stale server still honours a grant written after it booted.

A non-admin gets **404, never 403**, on every `/api/admin/*` route. Getting a
404 while testing may mean the grant is missing, not that the route is wrong.
Reads of end-customer data additionally require an `X-Admin-Reason` header
(3–280 chars) or answer 422.

### Checking a screen honestly

- Screenshot at `deviceScaleFactor: 2` for anything a person will look at.
- Collect `console` and `pageerror` events and report them; "it rendered" is not
  the same as "it rendered without errors".
- Check phone width too. Measure rather than eyeball:
  `document.documentElement.scrollWidth - document.documentElement.clientWidth`
  should be `0`.
- **Zeros hide bugs.** An empty database renders every tile as `0`, which looks
  fine and proves nothing. Seed data before believing a metrics screen — a
  disagreement between two neighbouring numbers is how the paying-accounts bug
  was found.

## Database access

```bash
PGPASSWORD=postgres psql -h localhost -U postgres -d fidelidade
```

Timestamps are `timestamptz`. Platform-wide metrics bucket days in
`America/Sao_Paulo` (one clock for a total), while the lojista's painel buckets
by each store's own `timezone` — so the two legitimately disagree, and matching
them by hand means picking the right clock first.

## Before you call it done

`biome ci .` · `typecheck` · the three suites · the screens actually open. The
pre-commit hook runs `biome ci .` plus a **full monorepo build**, so commits are
slow; if you bypass it with `--no-verify`, run `pnpm run build` yourself instead
of skipping it.
