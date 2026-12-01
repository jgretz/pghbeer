---
id: 9d4cca28-e0f6-41bc-8bf6-2e04618adf12
subject: "Admin safe-delete: domain union, API 409, www parse and ConfirmDelete"
basis: ["commit:ca8270f", "test:apps/api/tests/admin-routes.test.ts", "test:apps/www/tests/lib/admin/styles.test.ts", "test:apps/www/tests/lib/admin/events.test.ts"]
verified_at: 2026-12-01
anchors: ["packages/domain/src/commands/delete-brewery.ts", "packages/domain/src/commands/delete-style.ts", "packages/domain/src/commands/delete-beer.ts", "packages/domain/src/commands/delete-event.ts", "apps/api/src/routes/admin/breweries.ts", "apps/api/src/routes/admin/events.ts", "apps/www/src/lib/admin/server-fn.ts", "apps/www/src/lib/admin/styles.ts", "apps/www/src/lib/admin/events.ts", "apps/www/src/components/admin/ConfirmDelete.tsx"]
---

# Admin safe-delete

Admin deletes never cascade and never throw for "in use". The contract runs
through three layers:

- **Domain** (`deleteBrewery`, `deleteStyle`, `deleteBeer`, `deleteEvent`)
  returns `{ok: true}` or `{ok: false, dependents: {...counts}}`. Dependent
  keys: breweries and styles report `beers`; beers and events report `stats`
  and `eventLinks`.
- **API**: every entity's DELETE route (including events and maps) maps
  `ok: false` to **HTTP 409** with `{error: 'has dependents', dependents}`.
  Success is 200 `{ok: true}`. Events do not have their own status scheme.
- **www**: `adminFetch` throws on any non-2xx and drops the body, so delete
  server functions must not use it. Use `adminFetchRaw`
  (`lib/admin/server-fn.ts`) and branch on the status: 409 becomes
  `{ok: false, dependents}`, and any other non-2xx throws. Never turn an
  unexpected status into an empty-dependents block, because the UI would
  then fail silently.

## Keep the status mapping pure

Each entity lib exports a pure mapper (`parseDeleteResult` in styles, beers
and breweries; `parseDeleteResponse` in events) so the mapping can be tested
in `apps/www/tests/lib/admin/` without the Start runtime. Follow this pattern
for a new entity.

`events.ts` and `breweries.ts` still repeat the env and URL resolution
inline with a bare `fetch` instead of calling `adminFetchRaw`. Prefer
`adminFetchRaw` in new code.

## Rendering

`ConfirmDelete` accepts any `Record<string, number>` of dependents and
formats it generically through `formatDependents` (singularizes `-ies`/`-s`,
drops zero counts). A new entity's dependents need no message code. A
non-empty block hides the Delete button and shows "Can't delete — used by…".
