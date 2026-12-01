---
id: 496e5442-755a-4b0c-ab01-596637d596b2
subject: "Admin console structure and auth in apps/www and apps/api"
basis: ["commit:ca8270f", "test:packages/domain/tests/event-beers.test.ts", "test:apps/www/tests/lib/session-crypto.test.ts"]
verified_at: 2026-12-01
anchors: ["apps/www/src/lib/admin/server-fn.ts", "apps/www/src/components/admin/nav.ts", "apps/www/src/routes/admin/route.tsx", "apps/www/src/routes/__root.tsx", "apps/www/src/lib/admin/beers.ts", "apps/www/src/routes/admin/events.tsx", "apps/www/src/lib/env.server.ts", "apps/www/src/lib/session.server.ts", "apps/api/src/routes/admin/index.ts", "packages/domain/src/commands/add-beer-to-event.ts"]
---

# Admin console structure and auth

## Two separate auth layers

- **Browser → www**: Google OAuth restricted to a single `ALLOWED_EMAIL`.
  The session is an HMAC-SHA256 signed cookie built on Web Crypto, with no
  native modules. The root route's `beforeLoad` puts `{auth}` into the
  context. `routes/admin/route.tsx` redirects to `/auth/login` once, and
  every `/admin/*` child route inherits that guard. `lib/env.server.ts`
  validates the OAuth and session env with Zod: `GOOGLE_CALLBACK_URL` must
  match the redirect URI registered in Google Cloud, and `SESSION_SECRET`
  must be at least 32 characters.
- **www → API**: a bearer key. `adminFetch`/`adminFetchRaw` read
  `ADMIN_API_KEY` (falling back to `API_KEY`) from `process.env` and run only
  inside `createServerFn` handlers, which keeps the key out of the client
  bundle. Never import `lib/constants.ts` into these modules, because it
  exposes values through `import.meta.env`. On the API side, the bearer
  middleware is applied once on the aggregated `adminRoutes` router, which
  is mounted at `/admin`. Sub-routers add no auth of their own.

## Per-entity layout (built for parallel tasks)

Each entity owns `lib/admin/<entity>.ts`, which holds its server functions
and a local copy of the API's row types, and `routes/admin/<entity>.tsx`,
which holds DataTable, EntityForm and ConfirmDelete. `styles.ts` is the
simplest template. There is no shared client file, and apps/www does not
depend on `domain`. These rules exist so parallel entity tasks never touch a
shared file.

`NAV_ITEMS` in `components/admin/nav.ts` already declares every entity
route. Entity tasks must not edit it. A route 404s until its page lands, and
that is intentional.

Entities with foreign-key selects (beers) fill them from the sibling list
endpoints (`/admin/breweries`, `/admin/styles`). There is no combined
endpoint.

## Events

The per-event beer manager is a modal ("Manage beers" row action) inside
`routes/admin/events.tsx`. It has no nested route. The event date is a plain
text field (`YYYY-MM-DD`) because EntityForm has no date type, and an update
always sends both name and date because the schema rejects a partial update.
`addBeerToEvent` is idempotent: re-adding a linked beer returns 200 and
inserts no duplicate.
