<!-- graft:start -->

## Graft — repo context graph

This repo is indexed in `graft/`: small linked markdown nodes that explain each
system and carry exact file:line spans, kept in sync with the code through git.

For ANY task here — understanding how something works, finding where code lives,
or scoping a change — get context from the graph before grepping or opening
source files. Re-ask freely (it's cheap) and reuse literal identifiers you
already have (symbol, error string, file name) as the query. New to this repo?
Run `graft map` first — a token-budgeted orientation (dir clusters, hubs,
hotspots), no LLM, no key.

- Run `graft ask "<your question>" --source` → ranked nodes with the relevant
  code spans inlined (each hit's ≤8-line crux by default; `--full` for whole
  definitions when the crux isn't enough). Match the tool to the task shape:
  for understanding or editing, the top node IS the answer — cite its
  `covers:` file:line spans and edit straight from `--source`. For
  exhaustive tasks ("every occurrence / every caller of this pattern"), ranked
  results are top-N, not complete — run `graft grep "<literal>"` instead
  (exhaustive over indexed files, grouped by enclosing symbol), falling back
  to raw `grep -rn` only for unindexed files.
- `graft skeleton <file>` → every definition's signature + span, ~10× cheaper
  than reading the file; use it to skim an API surface.
- `graft callers <symbol>` gives precomputed, exact edges — who calls this.
  Add `--direction out` for what it calls, or `--depth N` to walk
  transitively for the full blast radius. For structural questions, skip
  ranking and use this directly.
- Or browse: `graft/INDEX.md` lists every node; follow the links.
- Monorepos and folders of multiple repos rank fairly across sub-projects —
  hits carry `[scope/]` labels naming which one they're from. Narrow with
  `graft ask "<task>" --in <scope>/` once you know where you're working.

If a returned span is truncated ("+N more lines"), open the file at that exact
range before finalizing. Only open source files when a node genuinely lacks a
needed detail, and then at the exact file:line the node points to — never
re-read whole files.

After big code changes, refresh the graph with `graft build` (deterministic,
no API key, $0).
<!-- graft:end -->

@RTK.md

# Release notes

**Mandatory**: every feature and every bug fix adds one entry to
`src/content/releaseNotes.ts` in the same change. Not done until the entry
exists.

- Chores are exempt: refactors, tests, tooling, dependency bumps, docs.
- Follow the authoring contract at the top of that file — user benefit, no
  mechanism, `title` <= 60 chars, `body` <= 160 chars.
- Set `version` to the next unreleased version (bump the minor for a feature,
  the patch for a fix, from the `version` in `package.json`).
- Never hand-edit `CHANGELOG.md`; release-please generates it from commits.

# EGM artifacts

EGM artifact directory: docs/features/designs

- Work in `docs/features/designs/<feature>-review/` while a design is drafted
  and reviewed. Commit only the brainstorm brief (`concepts_brief.md`) from
  that folder; drafts, reviewer reports, resolutions and saved sources stay
  uncommitted.
- The finished design document goes to `docs/features/designs/<feature>.md`.
- Never write EGM artifacts to the repository root. Pass the brief's path to
  `egm-draft`, which otherwise looks for `./concepts_brief.md`.

# Design system

After changing UI code, run `bun run lint` and fix every error. Design-system rules
(`shadcn/*`) are enforced; add a variant, size, or contract rather than overriding classes.

# Code style

Apply to every new or changed name; don't rename untouched code in the same change.

- Booleans (variables, props, fields) start with `is`: `isCompressionStreamAvailable`,
  `isLarge`, not `compress` or `large`.
- Function names start with a verb: `readEnvelopeVersion`, `markRestoreStarted`,
  `prepareReceiptPhoto`, not `envelopeVersion` or `restoreMarker`.
