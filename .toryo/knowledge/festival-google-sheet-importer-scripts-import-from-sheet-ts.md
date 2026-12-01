---
id: 8964cbdf-a37c-40b2-8e5f-108b890bf538
subject: "Festival Google Sheet importer (scripts/import-from-sheet.ts) and the google-sheets package"
basis: ["commit:3a63960", "commit:f1448ff", "commit:78bd8d0", "commit:ded1f5c", "test:tests/lib/parse-beers.test.ts", "test:tests/lib/plan.test.ts", "doc:docs/google-sheets-access.md"]
verified_at: 2026-12-01
anchors: ["scripts/import-from-sheet.ts", "scripts/lib/plan.ts", "scripts/lib/parse-beers.ts", "scripts/lib/persist.ts", "packages/google-sheets/src/env.ts", "package.json", "docs/2026-festival-import-plan.md"]
---

# Festival Google Sheet importer

`bun run import:sheet` reads the festival's Google Form responses and writes
straight to the database. An operator runs it repeatedly over the sign-up
window. Setup (service account, sharing, and the `GOOGLE_PRIVATE_KEY`
literal-`\n` rule) is documented in `docs/google-sheets-access.md`.

**`docs/2026-festival-import-plan.md` is stale.** It proposes writing
`scripts/data/2026/load.json` and feeding `bun run import`. The importer
does not do that, so do not follow the doc.

## What the importer does

- Two sources in `SOURCES`: the brewery form and a vendor form, with
  different column maps. Ledger row keys are namespaced per form
  (`vendor:` prefix) so that timestamps from the two forms cannot collide.
- A ledger (`scripts/.import-state.json`) holds a timestamp and content hash
  per row and skips unchanged rows. Rows that errored retry on the next run.
- Column K (the beer list) is parsed deterministically. Cells the parser
  cannot handle go to a batched runway Claude task. Missing style/abv go to
  a second batched web-lookup task, and its results are cached in the
  ledger.
- Columns M/N (the NA and special columns) are mostly logistics prose, but
  brewers sometimes misfile beers there. Noise cells are dropped. The rest
  go to the runway batch, which returns `[]` for non-beers. Extracted beers
  inherit the row's brewery and are deduplicated against K by normalized
  name (lowercase alphanumerics).
- A style that is still missing is stored as `"Unknown"`, and a missing abv
  as null, never 0. A git-ignored `.import-report.json` lists web-enriched
  values to spot-check and cells nothing could resolve.
- Hand-written overrides (`scripts/lib/beer-overrides.ts`) win over both
  parsers and bypass the ledger cache. Use them to pin a cell the parsers
  get wrong. `DRY_RUN=1` previews only the deterministic pass.

## Workspace packages

Package names have no scope (`google-sheets`, `database`, `env`, `domain`).
apps/api imports domain through the `@domain` path alias in the root
`tsconfig.json`. Root `scripts/` import `google-sheets`, so the root
`package.json` declares it as `workspace:*`. A new workspace package used by
`scripts/` needs the same declaration.

The `google-sheets` package uses `google-auth-library` and native `fetch`,
not `googleapis`, with a read-only scope. A non-2xx response throws with
the status and body.
