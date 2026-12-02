# Comprehension Report: Stage 6

**Target:** `docs/features/designs/e2e-journey-catalog.md` — FeatureRange 1–509, DetailedRange 510–749
**Reviewer:** `egm-comprehension` (completed; read the document alone)

## What this proposes

The design makes ExTrack's Playwright suite the app's working specification. Each test becomes a user journey titled `user can <goal>`. Every release note must be covered by a passing test, by a `test.fixme` placeholder, or by an entry on an untested list with a reason. A Vitest test checks this by reading the spec files as text. The design also:

- records more evidence when tests run;
- moves the PR suite to phone size on both Chromium (Pixel 5) and WebKit (iPhone 14), run as parallel CI jobs;
- deploys staging from GitHub with the Netlify CLI on every merge to `main` except the release commit, then runs the suite there and posts an `e2e/staging` commit status;
- adds two projects that load only when an environment variable asks for them: `google-real`, where Node holds the real token and the browser sees only `rt-fake`, and `device`, which attaches over CDP to the staging PWA on an Android phone and is locked to the staging origin.

The work ships as seven PRs (PR 0–6) covering 39 file changes.

## How the existing system works, per this document

ExTrack is a local-first React and Vite PWA that stores data in Dexie/IndexedDB and can upload encrypted backups to Google Drive. It has 23 Playwright specs, almost all running at desktop size, and every Google call is mocked with `page.route`. Staging is deployed by force-pushing `main` to a `staging` branch, but only for `feat`/`fix` commits, and no tests run after that deploy. A branch that is not merged yet already adds a PR filter and a lint guard that stops specs from reading storage directly.

## Findings

### C1. The `vp` tool is never explained - Severity: Major

- **Affected Scope:** Lines 121, 147, 554, 618, 623, 642.
- **Discrepancy Description & Rationale:** The commands `vp test`, `vp exec playwright …` and the action `voidzero-dev/setup-vp` are used but never explained. Other parts of the document use `bun run test`, `bunx` and `npx`. A new reader cannot tell what `vp` is, how it relates to `bun`, or which command to run locally. For example, CUJ 6 says `vp test`, while the Verification Plan says `bun run test`.

### C2. How `pr-checks.yml` and `e2e.yml` connect is never stated - Severity: Major

- **Affected Scope:** Lines 26, 92, 206, 240, 619–623.
- **Discrepancy Description & Rationale:** CUJ 1 says "PR Checks runs" and two engine jobs start. The matrix, however, is defined in the `local` job of `e2e.yml`. The document never says that `pr-checks.yml` calls `e2e.yml`, or how it does so. It also never lists the allowed values of `inputs.environment`; `staging` and `production` appear, and `local` is implied. A reader cannot follow a PR run from start to finish.

### C3. `installHarness` is undefined, and its signature changes without a plan entry - Severity: Major

- **Affected Scope:** Lines 42, 296, 677, 709.
- **Discrepancy Description & Rationale:** The document never says what the "harness" installs. Line 42 says only that it "writes settings" into every page.
  - Today's helper takes a context (`installHarness(context)`), but section 7 and file 34 call `installHarness(page)`.
  - No file in the plan creates or changes that signature.
  - File 28 uses it on a fresh context.

  It is unclear whether there will be two variants, or which PR adds the page-level one. This also matters for safety, because the phone's protection depends on page-level use only.

### C4. Goal 7 is unclear on whether `@desktop` tests also run at phone size - Severity: Major

- **Affected Scope:** Line 61 vs lines 175–177.
- **Discrepancy Description & Rationale:** Goal 7 says the `@desktop` set "also runs at 1280×720". "Also" suggests these tests run at phone size as well. The project tree, though, excludes `@desktop` from both `chromium-mobile` and `webkit-mobile`. The reader cannot tell which one is intended. It is also never said outright that `@desktop` tests never run on WebKit.

### C5. The document contradicts itself about waiting for staging - Severity: Nit

- **Affected Scope:** Line 45 vs lines 59 and 233.
- **Discrepancy Description & Rationale:** The one-paragraph solution says "wait until staging serves that commit". Goal 5 and section 4 say the deploy command returning means the deploy is live, with no polling. A reader may expect a polling step that does not exist.

### C6. "WebKit installed-app journey" overclaims - Severity: Nit

- **Affected Scope:** Lines 92, 179, 297–299 vs line 74.
- **Discrepancy Description & Rationale:** CUJ 1 talks about a "WebKit installed-app journey". The Non-Goals say `webkit-mobile-pwa` runs "in a normal tab only". The document should state plainly that this is the shared journey running in a tab, with standalone mode not expected.

### C7. Test helpers are used without a definition - Severity: Nit

- **Affected Scope:** Lines 69, 201, 501, 603.
- **Discrepancy Description & Rationale:** `gotoApp`, `seedExpenses`, the "readiness wait/poll", and the "presets" in Non-Goals are used without a one-line definition. The WebKit seeding failure analysis depends on knowing what `gotoApp`'s readiness poll checks.

### C8. Environment switches are never defined - Severity: Nit

- **Affected Scope:** Lines 62, 189, 242, 658.
- **Discrepancy Description & Rationale:** `E2E_ENV`, `E2E_BASE_URL` and `isDeployed` are never defined. Line 189 suggests that `E2E_ENV` both chooses the base URL and turns off `webServer`, but the mapping (`local`/`staging`/`production` to a URL) is never shown. `E2E_BASE_URL` appears only once.

### C9. The document never explains why the OAuth client must match the build - Severity: Nit

- **Affected Scope:** Line 279, file 33.
- **Discrepancy Description & Rationale:** Every Drive call uses an access token that Node mints. The document says the client ID and secret "must belong to the OAuth client used by the build under test", but does not explain why the build's own client matters. It also does not say which client a local `bun run test:e2e:google` build uses: one from a local `.env`, or something else.

### C10. Manual staging steps differ between sections - Severity: Nit

- **Affected Scope:** Line 235 vs line 665 vs line 489.
- **Discrepancy Description & Rationale:**
  - Line 235 includes "add repository secrets `NETLIFY_*`". The Non-Functional Requirements say they were already added on 2026-11-30.
  - Line 665 adds a "confirm Netlify variables" step that line 235 does not have.
  - Rollback says the manual steps "come last", but they happen after PR 4, before PR 5 and PR 6.

### C11. One test is given two titles - Severity: Nit

- **Affected Scope:** Line 203 vs line 613.
- **Discrepancy Description & Rationale:** The receipt-photo test is called "a photo that fits only at 1200 px…" in one place and "Photo that fits only at the floor…" in the other. "The floor" is never defined.

### C12. The commit plan for `design_draft.md` is unclear - Severity: Nit

- **Affected Scope:** Line 521.
- **Discrepancy Description & Rationale:** The text says it is "committed with the finished design, not in this PR", but never says which PR commits it, or whether it is this document.

### C13. Small undefined terms - Severity: Nit

- **Affected Scope:** Lines 188, 265, 267, 294, 734.
- **Discrepancy Description & Rationale:**
  - "PostHog proxy" (line 294) is never explained.
  - "backup folders" (lines 265 and 267): what folder the app creates on Drive is never stated.
  - Running `adb` is assumed to be installed (lines 188 and 734); the phone runbook does not list it.
