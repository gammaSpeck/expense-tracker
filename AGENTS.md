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
