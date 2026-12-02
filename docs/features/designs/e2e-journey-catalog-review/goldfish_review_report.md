Status: resolved (R1–R13 applied 2026-12-02; author decisions applied 2026-12-02: D-A Keep, with the status posted from `update-staging.yml` so `e2e.yml` and `pr-checks.yml` need no new permission; D-B full suite; D-C keep, hardened; D-D local only; D-E gate adopted; X1–X2 declined)

# Goldfish Annotated Review Report

**Target:** `docs/features/designs/e2e-journey-catalog.md` (full file, 1–749)
**Findings source:** [`consolidated_review_report.md`](./consolidated_review_report.md), action items A1–A18. Raw finding IDs are listed under each item.

**Categories:**

- **PROPOSE FIX:** the critique is valid, and the edit is given.
- **AUTHOR DECISION:** the reviewers want to reverse a choice the author made while drafting. Both options are given; the author picks.
- **CONTEST:** the critique is wrong; evidence is cited.
- **DECLINE:** a Nit that is recorded but not fixed.

## Author decisions (need your choice)

### [D-A] A3: How a staging result is recorded [`egm-zoom-out`, `egm-design`, `egm-implementation-readiness`, `egm-codebase-details`] - Severity: Major

- **Affected Scope:** Goal 5, CUJ 2–3, Technical Plan §4, items 22–23. Raw findings: Z1, D5, IR5, CD2, IC4.
- **Discrepancy Description:** The custom `e2e/staging` status needs several things the plan doesn't give:
  - `statuses: write` on a job inside `e2e.yml`, which is limited to `contents: read` (`e2e.yml:18-19`);
  - a `GH_TOKEN`;
  - three `gh api` calls (pending, error, result);
  - a grant in `pr-checks.yml`, because GitHub checks a called workflow's permissions before it runs;
  - a rule for cancelled runs.

  A push-triggered run already shows each of its jobs as a check on the commit.

- **Option Keep:** write out the permissions, token and calls, grant `statuses: write` in both callers, and map a cancelled run to `error` "superseded". About 25 lines of YAML.
- **Option Cut:** drop the status, the `report` job, the `sha` input and `statuses: write`. Before a release, CUJ 3 reads the `update-staging` run's job checks on the base commit: `deploy`, `staging (chromium)`, `staging (webkit)`, `google-real`.
- **Reviewer split:** Stages 5 and 8 recommend Cut. Stages 7 and 9 only show what Keep costs.

### [D-B] A4: What runs against staging [`egm-zoom-out`, `egm-implementation-readiness`] - Severity: Major

- **Affected Scope:** Goal 5, §4, item 25, Alternative G. Raw findings: Z2, IR4.
- **Discrepancy Description:** The same code has already passed the full suite on both engines in its PR. Item 25 fixes tests that fail on staging only after PR 4 merges, so `main` shows red until a later PR.
- **Option Keep full suite (your earlier choice):** before merging PR 4, run `gh workflow run update-staging.yml --ref <pr4-branch>` and fix the staging failures in PR 4 itself.
- **Option `@smoke` only:** reuse the existing `deployed` job (`e2e.yml:45-62`) and delete item 25. The deploy-only checks still run: `security-headers`, boot, and the auth URL.

### [D-C] A5: The phone project [`egm-zoom-out`, `egm-inventive-catalyst`, `egm-design`] - Severity: Major

- **Affected Scope:** Goal 8, CUJ 5, §7, PR 6. Raw findings: Z3, IC3, D3, D4, IZ7, STD5, IR9, CD8, CD6.
- **Discrepancy Description:** It is the only part of the design that drives a browser profile holding production data. Its route guard misses navigations served by a service worker (Playwright types, `page.route`). If the guard misses one, `installHarness`'s init script writes `reminderSchedule: "never"` into production. The `adb forward` port also stays open after the run.
- **Option Keep (your earlier choice):**
  - Select the page by exact origin.
  - The init script returns early unless `location.origin === STAGING_ORIGIN`.
  - Drop the route guard.
  - `trap 'adb forward --remove tcp:9222' EXIT` in the script.
  - A worker-scoped `devicePage`, a defined match rule, and the exact error text.
  - Default `E2E_DEVICE_CDP_URL` of `http://127.0.0.1:9222`.
  - Update the `isWebkit` comments, including `pwa-webkit-mobile.spec.ts:8`.
- **Option Cut:** replace PR 6 with a one-line manual pre-release step: "on the staging PWA from Brave, add an expense with the floating button". Items 34–39 go away.

### [D-D] A6: Real Google in CI [`egm-zoom-out`, `egm-design`, `egm-inventive-catalyst`, `egm-implementation-readiness`] - Severity: Major

- **Affected Scope:** Problem 4, Goal 6, §5, PR 5. Raw findings: Z4, D7, D12, IC5, IC6, IR6, IR7, CD9, IZ6.
- **Discrepancy Description:** In CI, an expired token, a rate limit or a Google outage marks a correct commit red. Running it in CI also needs:
  - three secrets, with a rule that they match Netlify;
  - masking the access token in logs;
  - a step that adds the secrets before merge;
  - a token minted on `localhost` that only works if the local and staging OAuth clients are the same.
- **Option Keep (your earlier choice):**
  - run it as its own job with its own check, separate from the suite (or report `invalid_grant` as `error`);
  - `::add-mask::` every access token;
  - in CI turn off only `trace`;
  - a step before PR 5 merges that adds the secrets;
  - a named error for missing variables;
  - an env block, setup inputs and an artifact name;
  - document that the local client must be the staging client.
- **Option Local only:**
  - Node reads `VITE_GOOGLE_CLOUD_DRIVE_OAUTH2_CLIENT_ID` and `_SECRET` from `.env`, the same values the local build uses, plus `E2E_GOOGLE_REFRESH_TOKEN`;
  - no CI secrets, and no rule that values match;
  - items 31–32 go away.
- **Applies to both options** (PROPOSE FIX):
  - Delete `deleteBackupFolders()` and journey step 1. The per-run marker already makes a stale file fail loudly. This also removes D2's risk of deleting real backups with a wrong token (IZ4, D2, IC7).
  - Spread `devices["Pixel 5"]` into the second context (CD9).
  - Add `expect(url.searchParams.get("client_id")).toBeTruthy()` to the existing `@smoke` auth-URL test in `drive-oauth.spec.ts` (IZ5, D6).

### [D-E] IC1: Gate production promotion in `update-release.yml` [`egm-inventive-catalyst`] - Severity: Major

- **Affected Scope:** Alternative H, Non-Goals. Raw findings: IC1, IZ8.
- **Discrepancy Description:** Before `git push -f origin release`, the gate reads staging's result on the tag commit's parent and refuses unless it passed. No polling, no ruleset.
- **Option Reject:** record it as an alternative. A refusal leaves a published tag and GitHub release while production stays on the old version, so a manual rerun is needed. Stage 8 recommends this.
- **Option Adopt:** about 10 lines in `update-release.yml`. Under D-A Cut, it reads the job checks of the `update-staging` run, not a status.

## Proposed fixes

### [R1] A1 + A12: Select project-only specs by file name; keep three tags [`egm-implementation-readiness`, `egm-style`, `egm-codebase-details`, `egm-zoom-out`] - Severity: Blocker

- **Affected Scope:** §3, items 11, 12, 29, 37. Raw findings: IR1, STD1, CD7, Z6.
- **Discrepancy Description:** `/@webkit/` also matches `@webkit-skip`. The `grepInvert` lists conflict across items 11, 29 and 37.
- **AI Suggestion:** PROPOSE FIX
- **Justification:** The four project-only specs are already separate files (`pwa-standalone-brave`, `pwa-webkit-mobile`, `pwa-device`, `drive-backup-real`). Selecting them by file name removes `@standalone`, `@webkit`, `@device`, `@google-real` and `@chromium-skip`. Only `@smoke`, `@desktop` and `@webkit-skip` remain, and no tag is a prefix of another. That removes the Blocker and the registry Z6 objects to.
- **Proposed Edit:** §3 tree and item 11 become one final table, with `PROJECT_SPECS = /(pwa-standalone-brave|pwa-webkit-mobile|pwa-device|drive-backup-real)\.spec\.ts/`:

  | Project             | Device         | Selection                                                           | When                |
  | ------------------- | -------------- | ------------------------------------------------------------------- | ------------------- |
  | `chromium-mobile`   | Pixel 5        | `testIgnore: PROJECT_SPECS`, `grepInvert: /@desktop/`               | always              |
  | `webkit-mobile`     | iPhone 14      | `testIgnore: PROJECT_SPECS`, `grepInvert: /@desktop\|@webkit-skip/` | always              |
  | `chromium-desktop`  | Desktop Chrome | `testIgnore: PROJECT_SPECS`, `grep: /@desktop/`                     | always              |
  | `brave-mobile-pwa`  | Brave `--app`  | `testMatch: /pwa-standalone-brave\.spec\.ts/`                       | always              |
  | `webkit-mobile-pwa` | iPhone 14      | `testMatch: /pwa-webkit-mobile\.spec\.ts/`                          | always              |
  | `google-real`       | Pixel 5        | `testMatch: /drive-backup-real\.spec\.ts/`, `workers: 1`            | `E2E_GOOGLE_REAL=1` |
  | `device`            | phone          | `testMatch: /pwa-device\.spec\.ts/`, `workers: 1`                   | `E2E_DEVICE=1`      |

  Delete item 12 and the `grepInvert` additions in items 29 and 37. Drop `--workers=1` from the scripts (ST1). PR 3 verification: `playwright test --list` per project shows every `@webkit-skip` test under `chromium-mobile` only.

### [R2] A2: PR 0 lists the wrong commits [`egm-codebase-details`] - Severity: Blocker

- **Affected Scope:** PR 0 (514–521). Raw finding: CD1.
- **Discrepancy Description:** The branch carries `4b9a318` (graft → CodeGraph) and `a7ae909`. `6607b66` already commits the design. The branch is 2 commits ahead of `origin`.
- **AI Suggestion:** PROPOSE FIX, plus one git action.
- **Justification:** `4b9a318` is a copy of `9a9b3a8`, which is already pushed on `chore/replace-graft-with-codegraph`. The copy adds one edit: it removes `^graft/` from `pr-checks.yml`. That edit is only valid once graft is gone, and it does no harm before then.
- **Proposed Edit:**
  - **Git (needs your approval):** drop `4b9a318` from this branch. It is local-only, so no pushed history changes. The `^graft/` pattern stays until the CodeGraph PR lands; whichever PR merges second removes it.
  - **Doc:** PR 0 lists its commits: `a14b6e3`, `bf080ae`, `49137da` (e2e tooling); `717c91f`, `6607b66` (brief and design); `a7ae909` (EGM path in `AGENTS.md`); `187b7d4`, `e7c7d44`, `d21ec6b` (receipt-photo fix and backup test/docs). Delete the `design_draft.md` sentence.

### [R3] A7: Test the deploy's own URL [`egm-inventive-catalyst`, `egm-design`, `egm-zoom-out`, `egm-comprehension`, `egm-style`] - Severity: Major

- **Affected Scope:** §4, line 45, item 22. Raw findings: IC2, D8, IZ2, C5, ST5.
- **AI Suggestion:** PROPOSE FIX
- **Justification:** Tests run against the shared alias. A branch dispatch can re-point the alias in the middle of a run. "Live when the command returns" has no source.
- **Proposed Edit:**
  - `deploy` runs with `--json` and exposes `deploy_url` as a job output [INFERENCE: field name; PR 4's first run prints the JSON keys to confirm].
  - `e2e.yml` takes input `base_url` in place of `sha` and passes it as `E2E_BASE_URL` (already read at `tests/support/env.ts:14`).
  - Concurrency becomes `update-staging-${{ github.ref }}` with `cancel-in-progress: true`.
  - Line 45 becomes "deploy staging with the Netlify CLI, then test the URL that deploy returns".

### [R4] A8: Keep the Netlify token out of the build [`egm-design`, `egm-zoom-out`] - Severity: Major

- **Affected Scope:** §4 (233–235), item 22, NFR Secrets. Raw findings: D1, IZ3.
- **AI Suggestion:** PROPOSE FIX
- **Justification:** `--build` runs every dependency's build code next to a token that can also deploy production. `--remote` might avoid that, but it is unverified with `--alias`, and the plan would then be left with a choice for the implementer. Splitting the build from the deploy is deterministic. It also matches your stated wish to see the whole deploy in GitHub and make leaving Netlify easier.
- **Proposed Edit:**
  - The `deploy` job gets a GitHub Environment `staging`. It holds variables `VITE_ENV=staging`, `VITE_GOOGLE_CLOUD_DRIVE_OAUTH2_CLIENT_ID` and `VITE_POSTHOG_KEY`, and the secret `VITE_GOOGLE_CLOUD_DRIVE_OAUTH2_CLIENT_SECRET`.
  - Step 1: `bun run build` with only those values and no Netlify token.
  - Step 2: `npx -y netlify-cli@27.20.1 deploy --no-build --dir dist --alias stage --json`, with `NETLIFY_AUTH_TOKEN` and `NETLIFY_SITE_ID` in that step's `env` only.
  - Remove `--context branch:staging`.
  - The manual step "confirm Netlify staging variables" becomes "copy them into the GitHub `staging` environment". Losing the `staging` branch's Netlify variables is no longer a risk.

### [R5] A9: Make the release-note catalog mechanical [`egm-implementation-readiness`, `egm-style`, `egm-codebase-details`, `egm-zoom-out`, `egm-design`] - Severity: Major

- **Affected Scope:** Goal 2, CUJ 6, §2, items 6–10. Raw findings: IR2, STD2, STD3, STD4, CD3, Z5, ST2, D9.
- **AI Suggestion:** PROPOSE FIX
- **Proposed Edit:**
  - **New table** in item 8, one row per release-note id: spec file → current title → new `user can …` title, or `fixme`, or untested. I build it by reading every spec. It is the largest single edit.
  - **Rule for gaps:** behavior a user can trigger gets a `fixme`; speed, layout-only and hardware-only notes go in the untested list.
  - **Item 7:**
    - import from `vite-plus/test`;
    - read `RELEASE_NOTES`;
    - paths from `import.meta.dirname`;
    - regex `/type:\s*"release-note",\s*description:\s*"([^"]+)"/g`;
    - `annotation` sits inside the existing `{ tag }` object.
  - **Goal 2 and CUJ 6** say "listed in the catalog". §2 names the blind spots: comments, `test.skip`, and on-demand specs.
  - **Title rule** becomes `user can …` or `user can't …`. "User is reminded weekly/monthly" becomes "user can get a weekly/monthly backup reminder".

### [R6] A10: Settle PR 3's investigations before the plan is final [`egm-implementation-readiness`, `egm-codebase-details`] - Severity: Major

- **Affected Scope:** items 14, 15, 17, §3 triage. Raw findings: IR3, CD4, CD5, IR8, Z7.
- **AI Suggestion:** PROPOSE FIX
- **Justification:** The readiness standard requires exact files. Four tests are still unexplained:
  - bulk-add timeout on Pixel 5;
  - WebKit seeding (9 tests);
  - cleared time on WebKit;
  - 1200 px photo on WebKit.

  All four can be reproduced locally with traces. Nothing in production changes.

- **Proposed Edit:**
  - Run them now, then write each cause and the file to change into items 14, 15 and 17.
  - Move the triage list out of §3 into those items.
  - Any app fix gets a release note with `version: "1.10.0"` and `type: "fixed"`, plus its annotation.
  - Drop the commit-timing hypothesis.
  - Refer to tests by their post-PR 2 titles.
  - If a cause can't be found, split PR 3 into 3a (fixes) and 3b (projects and matrix).

### [R7] A11: Read only the needed `.env` keys [`egm-codebase-details`] - Severity: Major

- **Affected Scope:** items 27, 29. Raw finding: CD10.
- **AI Suggestion:** PROPOSE FIX
- **Justification:** The local `.env` holds `NETLIFY_AUTH_TOKEN`. `process.loadEnvFile` in the config would put it into every test process and into the build. [INFERENCE: `bun run` may already inject `.env` into scripts; noted as a risk.]
- **Proposed Edit:** Remove `process.loadEnvFile` from item 29. `real-google.ts` calls Node 24's `util.parseEnv(readFileSync(".env", "utf8"))` and reads only its keys; `process.env` stays untouched. Missing keys throw "set <KEY> in .env".

### [R8] A13: Add Risks & Mitigations and fill Open Questions [`egm-design`, `egm-structural`, `egm-zoom-out`] - Severity: Major

- **Affected Scope:** new `## Risks & Mitigations`; Open Questions; Alternative F. Raw findings: D11, S2, IZ9, S4, D10.
- **AI Suggestion:** PROPOSE FIX
- **Proposed Edit:**
  - **New section, sized to D-A…D-E.** Each row: risk, mitigation, or "accepted". Rows:
    - Netlify token;
    - Google run collisions;
    - phone, if kept;
    - manual release check;
    - the release commit changes What's New behavior in production (`__APP_VERSION__`, `whatsNew.ts:36-37`): run the manual production `@smoke` after release;
    - first CI WebKit timing unknown.
  - **Open Questions:** first CI timing of the `webkit` job. The rest is closed by R6.
  - **Alternative F:** correct its Cons line.

### [R9] A14: Every rejection states its reason [`egm-structural`, `egm-style`] - Severity: Major

- **Affected Scope:** Alternatives. Raw findings: S3, ST8.
- **AI Suggestion:** PROPOSE FIX
- **Proposed Edit:**
  - One sentence opens the section: "All alternatives below were decided by the author; the brainstorm brief records the review rounds."
  - Each Reason starts with the deciding trade-off. Reasons for F, K, M, O, P and Q are taken from their Cons.
  - Re-letter I2 to the next free letter.
  - Order the groups to follow the Technical Plan.

### [R10] A15: Define what a new reader can't infer [`egm-comprehension`] - Severity: Major

- **Affected Scope:** Overview (new "Terms" list). Raw findings: C1, C2, C3, C4, C7, C8.
- **AI Suggestion:** PROPOSE FIX, with one CONTEST.
- **Justification:** C3 says `installHarness` changes signature without a plan entry. CONTEST that part: it already accepts `Page | BrowserContext` (`tests/support/app.ts:49`), so no change is needed. The definition gap is real.
- **Proposed Edit:** Add a short Terms list:
  - `vp`: the Vite+ CLI; `bun run test` calls `vp test`.
  - `pr-checks.yml` calls `e2e.yml` with `environment: local`. The values are `local`, `staging` and `production`.
  - `installHarness`: blocks analytics and fonts, and presets theme, currency and reminder in `localStorage`.
  - `gotoApp`: navigate, then wait until the default categories exist.
  - `seedExpenses`: writes rows to IndexedDB, then reloads.
  - `E2E_ENV` maps to a URL, and `E2E_BASE_URL` overrides it.
  - Goal 7: `@desktop` tests run only at desktop size on Chromium.

### [R11] A16: Calibrate claims [`egm-style`, `egm-implementation-readiness`] - Severity: Major

- **Affected Scope:** 16, 22, 34, 186, 201, 487–488. Raw findings: ST1, IR10, ST3, ST4, ST10.
- **AI Suggestion:** PROPOSE FIX
- **Proposed Edit:**
  - Delete the "no per-project worker count" sentence. `package.json` pins `^1.65.1` while `node_modules` holds 1.63.0; both support `workers` per project.
  - "53 s" becomes "53 s per engine locally for 128 tests on 2026-11-28, throwaway config, with 15 failures".
  - "Without any risk" becomes the named controls.
  - "Under 2 minutes (author-reported)".
  - "The tests check each listed journey".

### [R12] A17: Structure [`egm-structural`, `egm-comprehension`] - Severity: Nit

- **Raw findings:** S1, S5, C10, S6, S7, ST9, S8, ST6, S9, S10.
- **AI Suggestion:** PROPOSE FIX (cheap)
- **Proposed Edit:**
  - Additional Resources and Future Improvements become H2.
  - Netlify secrets: one place, marked done.
  - Overview says "the installed-app journey".
  - Delete the solution paragraph in the Problem section.
  - Non-Goals that repeat Future Improvements become one-line pointers.
  - Remove the drafting-history phrases and the "no deletions" bullet in §6.
  - Use `---` rules consistently.
  - Add the missing blank line after the matrix table.
  - Add a §2 note for Goal 10.

### [R13] A18: Wording [`egm-style`, `egm-comprehension`] - Severity: Nit

- **Raw findings:** ST7, C6, C11, STD6–STD11, IR9 (item 20), C12, C13.
- **AI Suggestion:** PROPOSE FIX (cheap)
- **Proposed Edit:**
  - Replace subjective words with the stated costs.
  - "WebKit journey in a normal tab".
  - One title for the photo test, with "the floor" defined as the last 1200 px step.
  - "Each PR merges only with the CI matrix green".
  - Delete the trivia and item 20.
  - Name the vague nouns, files and fields.
  - State the `{ tag: … }` form once.
  - List the GitHub environment variables (R4).
  - Make the two verification claims checkable: compare the production expense count before and after; `grep -n "@webkit-skip"` in the PR diff.
  - Define the PostHog proxy (`/xtk/*` in `public/_redirects`), the Drive folder "ExTrack Backups", and the `adb` prerequisite.

## Declined

### [X1] Stage 5 minor: `paths` filter on `update-staging.yml` - Severity: Nit

- **AI Suggestion:** DECLINE
- **Justification:** A docs-only merge would then never deploy. The release PR's base commit could be that docs commit, with no staging result, which breaks the manual check in CUJ 3.

### [X2] Stage 5 minor: move `releaseNotes.test.ts` under `tests/` - Severity: Nit

- **AI Suggestion:** DECLINE
- **Justification:** Vitest includes only `src/**/*.test.ts` (`vite.config.ts` `test.include`). Moving it means widening that glob for a single file.
