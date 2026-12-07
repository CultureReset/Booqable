# Booqable

**What it is.** A prototype rebuild of the Booqable rental-business back office (web dashboard, a mobile/Android app, and a Postgres backend), using an invented demo company, "Northlight Rentals". It is a standalone app. It is not Booqable's own code and it is not part of the A NEXT GENT stack.

**What it does.** The web dashboard (`dashboard.html`), the "Android" app (`android.html`, a Material 3 web app) and an HTTP API share one domain model: order lifecycle, availability, tiered pricing, money, documents. The browser versions run on built-in demo data. The Node API runs the same rules in Postgres.

**Status.** Working prototype. Every commit is from a single burst on 2026-08-30 (5 commits). There is nothing since then and nothing since 2026-11-07. Last push to GitHub: 2026-09-30.

## Where it fits

Standalone. Nothing here mentions Ghost, Paperclip, approvals, SMS doors or the other A NEXT GENT services. It looks like a separate experiment in rebuilding a rental/booking back office; the owner may have been exploring it for booking or rental use cases (that part is a guess; the code does not say). The only link to the product line is the general area of booking/availability.

## How it works

1. `src/main.js` boots the web app: it registers every module and schema, starts `Store` over `MemoryAdapter` (the seed in `src/data/seed.js`), and `src/core/app.js` draws the shell and a hash router (`#/dashboard`, `#/orders`, ...).
2. Core knows no screen names. Each file in `src/modules/` registers itself with `src/core/registry.js` (modules, actions, field types, pricing strategies, availability rules, money steps, document types, settings panels). Navigation, actions and the "Blueprint" screen are generated from the registry.
3. The domain is data in `src/schema/`: `lifecycle.js` is the order state machine (Concept, Reserved, Picked up, Mixed, Returned, Archived, plus Cancel/Revert), `availability.js` the availability rule pipeline, `pricing.js` pricing strategies and the money pipeline, `entities.js` field schemas, `documents.js` and `settings.js`.
4. Storage is swappable. `src/core/adapters/memory.js` is the demo, `rest.js` targets the real Booqable REST API, `api.js` (`ApiAdapter`) targets this repo's own server. `Booqable.useApi({baseUrl, email, password})` from the console switches over.
5. The mobile app (`mobile/main.js`) imports the same `src/core` and `src/schema` files and adds its own screens, M3 components and flows.
6. Server: `server/index.js` is a plain `node:http` server. `server/lib/api.js` declares routes as data (method, path, capability, handler). `auth.js` handles scrypt passwords, hashed session tokens and role capabilities (owner, operator, warehouse, finance). `db.js` scopes each request to an account with `set_config('app.account_id', ...)`.
7. Business rules live in SQL (`002_logic.sql`): `available_qty`, `charge_units`, `order_totals`, `derive_status`, `reserve_order` (locks the order and its products to stop double booking), `fulfil_lines`. Row-level security is on every tenant table (`003_rls.sql`); sign-in uses two narrow SECURITY DEFINER functions (`004_auth_functions.sql`).
8. `build.mjs` is a zero-dependency bundler that inlines the ES modules and CSS into one HTML file with no html/head/body wrapper. The web page loads fonts from Google Fonts.

## What's inside

| Path | Contents |
|---|---|
| `src/core/` | registry, store, field types, DataTable/Form views, UI helpers, app shell/router; `adapters/` memory, rest (Booqable API), api (own backend) |
| `src/schema/` | lifecycle, availability, pricing, entities, documents, settings |
| `src/modules/` | 13 screens: dashboard, orders, calendar, documents, customers, products, storefront, reports, apps, settings, blueprint, pos, shell |
| `src/data/seed.js` | demo company data (AV/event equipment rental, Northlight Rentals) |
| `src/styles/` | 4 CSS files (tokens, shell, data, overlays) |
| `mobile/` | Android-style app: `main.js`, `store.js`, `flows.js`, `core/` (m3, nav), `screens/` (auth, today, orders, catalog, shop, more), `styles/` |
| `server/migrations/` | `001_schema.sql` (26 tables incl. accounts, users, sessions, products, stock_items, orders, order_lines, payments, documents, activity, api_keys, webhooks), `002_logic.sql`, `003_rls.sql`, `004_auth_functions.sql` |
| `server/lib/`, `server/index.js` | API routes, auth, DB pool/migrations, seed loader, server and CLI (`serve`, `migrate`, `seed`, `reset`) |
| `server/test.js`, `server/e2e.js` | integration tests (real Postgres) and a front-end-adapter e2e run |
| `build.mjs` | bundler |
| `dashboard.html`, `android.html` | built outputs (about 350 KB and 390 KB). Generated; edit `src/` and `mobile/` instead |
| `dev.html` | loads `src/` as native ES modules, no build |
| `ARCHITECTURE.md`, `ANDROID.md`, `BACKEND.md`, `DASHBOARD-MAP.md` | existing design docs: modularity, 39 screens, backend rules and the two bugs the DB caught, a map of every screen and rule |
| `package.json` | one dependency, `pg` |

## Run / deploy

```bash
npm run build                      # rebuild dashboard.html and android.html
open dashboard.html                # no server needed
python3 -m http.server 8080        # then open dev.html (unbundled)
npm run db:reset && npm run api    # Postgres backend, default port 4000
npm test                           # test:api (node --test server/test.js) + test:e2e
```

Env var names: `PORT`, `CORS_ORIGIN`, `PGHOST`, `PGPORT`, `PGDATABASE`, `PGUSER`, `PGPASSWORD`, `PGOWNER`, `PGOWNERPASS`. The seed creates a demo owner account; its dev login is documented in the old README and `BACKEND.md` (demo data only). I did not run the tests, which need a local Postgres. No Dockerfile, CI or hosting config is in the repo. The built page is meant to be publishable as a hosted page.

## Last month

No commits since 2026-11-07. The whole history is five commits on 2026-08-30: the first dashboard rebuild, the modular ES-module rewrite, a CSV export fix, the Android app (39 screens), and the Postgres backend with 35 tests. A second remote branch, `claude/repo-code-analysis-y4n1k7`, exists; I did not read it. The default branch is `claude/booqable-dashboard-rebuild-qzzmwt`.

## Gaps and risks

- All company data is invented; only the structure follows Booqable's public docs. The `RestAdapter` for a live Booqable account was not verified here.
- "Android app" is an HTML/JS app styled as Material 3, not a native Android project.
- Tests need Postgres and were not run for this README.
- A demo password is in the seed/docs (`BACKEND.md`, `server/index.js` output); fine for dev, must not be used in any deployment.
- `access-control-allow-origin` defaults to `*` unless `CORS_ORIGIN` is set.
- Built HTML files duplicate the source and can drift from it.
