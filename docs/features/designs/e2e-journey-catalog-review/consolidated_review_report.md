# Consolidated Review Report

**Target:** `docs/features/designs/e2e-journey-catalog.md` (749 lines; FeatureRange 1–509, DetailedRange 510–749)
**Mode:** Uninterrupted full flow (Stages 5–9), run 2026-12-02. The document was not edited between stages.
**Reviewer context:** the brief, five saved source pages (`sources/`), CI workflows, Playwright config, test support files, Drive auth/API, release notes, `AGENTS.md`.

## Stage reports

| Stage                      | Reviewers                                                           | Report                                                                       | Blocker | Major | Nit |
| -------------------------- | ------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ------: | ----: | --: |
| 5 Initial Zoom Out         | `egm-zoom-out`, `egm-inventive-catalyst`                            | [`zoom_out_report.md`](./zoom_out_report.md)                                 |       0 |     7 |   7 |
| 6 Comprehension            | `egm-comprehension`                                                 | [`comprehension_report.md`](./comprehension_report.md)                       |       0 |     4 |   9 |
| 7 Critic                   | `egm-design`, `egm-structural`, `egm-style`                         | [`critic_report.md`](./critic_report.md)                                     |       0 |    14 |  11 |
| 8 Intermediate Zoom Out    | `egm-zoom-out`                                                      | [`intermediate_zoom_out_report.md`](./intermediate_zoom_out_report.md)       |       0 |     7 |   2 |
| 9 Implementation Readiness | `egm-implementation-readiness`, `egm-codebase-details`, `egm-style` | [`implementation_readiness_report.md`](./implementation_readiness_report.md) |       2 |    10 |  11 |

Every reviewer completed. None was retried.

## The main tension

Stage 5 (Z1–Z4) and Stage 8 recommend **cutting** four things you chose while drafting:

- the custom `e2e/staging` commit status;
- the full suite on staging (it would run `@smoke` only);
- the phone project (replaced by a manual check);
- real Google in CI (it would run locally only).

Stage 7 recommends **hardening** those same four things (D1–D7, IC1–IC7). Stage 8's verdict: most hardening findings disappear if you accept the cuts. That makes A3–A6 your decisions, not fixes. Each one has a "keep" path and a "cut" path below.

## Consolidated action items

### 🔴 Blocker

**A1. Rename the installed-app WebKit tag so it can't match `@webkit-skip`.**

- `/@webkit/` (the grep for `webkit-mobile-pwa`) and the `@webkit` alternative inside `chromium-mobile`'s `grepInvert` both also match `@webkit-skip`.
- Result: a skipped test leaves `chromium-mobile` and lands in a project that defaults to Chromium. The WebKit-only job then fails because Chromium isn't installed there.
- Fix: use `@webkit-pwa`, and add a per-project `--list` check to PR 3's verification. _(IR1)_

**A2. Make PR 0 describe the branch as it is.**

- The branch carries `4b9a318` (graft → CodeGraph: `AGENTS.md` −43 lines, a `pr-checks.yml` edit) and `a7ae909` (EGM artifact path), neither listed.
- `6607b66` already commits both design files.
- The branch is 2 commits ahead of `origin`.
- Fix: list every commit, or move the unrelated ones off the branch first. _(CD1)_

### 🟡 Major: decisions for the author

**A3. How a staging result is recorded.**

- **Cut (Z1):** drop `e2e/staging`, the `report` job, the `sha` input and `statuses: write`. Every job in the push-triggered run already shows as a check on the commit, with its name and a link.
- **Keep:** the plan must add:
  - `statuses: write` on `report`, plus `GH_TOKEN`;
  - the exact `gh api` calls for pending, error and result;
  - permission for `pr-checks.yml`'s call, because a called workflow's job permissions are checked even when the job is skipped [INFERENCE];
  - mapping a cancelled run to `error`.

_(Z1, D5, IR5/CD2, IC4)_

**A4. What runs against staging.**

- **Cut (Z2):** `--grep @smoke`, reusing the existing `deployed` job. Item 25 goes away.
- **Keep (your earlier choice):** the full suite. The fixes for tests that fail against staging then have to land before PR 4 merges, using `gh workflow run update-staging.yml --ref <branch>`.

_(Z2, IR4)_

**A5. The phone project.**

- **Cut (Z3):** a one-line manual pre-release step, and PR 6 goes away.
- **Keep (your earlier choice):**
  - Make the harness init script do nothing unless the page is on `STAGING_ORIGIN`. The route guard misses navigations served by a service worker, per Playwright's typings, and the init script writes `reminderSchedule: "never"`. _(IC3, D3)_
  - Remove the `adb forward` when the run exits. _(D4)_
  - Define the page-matching rule and the exact error text, make `devicePage` worker-scoped, and state the default `E2E_DEVICE_CDP_URL`. _(STD5, IR9, CD8)_
  - Update the `isWebkit` comments and `pwa-webkit-mobile.spec.ts`. _(CD6)_
  - Stage 8 adds: drop the route guard and keep only the exact-origin page pick plus the init-script check. _(IZ7)_

**A6. Real Google in CI.**

- **Cut (Z4):** local, on demand only.
  - Node reads the app's existing `VITE_GOOGLE_CLOUD_DRIVE_OAUTH2_*` keys, so the refresh token is the only new secret.
  - This resolves the client-mismatch and two-places problems.

  _(IZ6, IR7, C9, IC6)_

- **Keep:**
  - report it separately from the suite, or report `invalid_grant` as `error` _(D7)_;
  - mask the access token in CI logs _(D12)_;
  - keep failure video, since only traces carry headers _(IC5)_;
  - add a step to set the secrets before merging, define the error for a missing variable, and add the env, setup inputs and artifact name _(IR6)_;
  - spread Pixel 5 into the second context _(CD9)_.
- **Either way:**
  - Delete `deleteBackupFolders()` (the run-unique marker already catches a stale file), or guard it with a hard-coded test-account email. _(IZ4, D2, IC7)_
  - Add a non-empty `client_id` assertion to the existing `@smoke` auth-URL test. _(IZ5, D6)_

### 🟡 Major: fixes

**A7. Test the deploy's own URL.**

- Run `netlify deploy --json` and pass the returned deploy URL as `E2E_BASE_URL`. `tests/support/env.ts:14` already reads it.
- Key `concurrency` by ref.
- This removes the unsourced claim that the deploy is "live when the command returns", and the race on the shared alias.
- Fix line 45 to match. _(IC2, D8, IZ2, C5, ST5)_

**A8. Keep the Netlify token away from build-time code.**

- Try `netlify deploy --remote` first, which builds on Netlify. [INFERENCE: whether it honours `--alias` and `--context`; verify in PR 4.]
- Otherwise build without the token, then deploy with `--no-build`.
- Pin the exact `netlify-cli` version. _(D1, IZ3)_

**A9. Make the release-note catalog mechanical.**

- Add a table: note id → spec file → current title → new title, or `fixme`, or untested.
- Rule for gaps: behavior a user can trigger gets a `fixme`; speed, layout and hardware notes go on the untested list.
- Specify the regex, resolve paths from `import.meta.dirname`, import `RELEASE_NOTES` from `vite-plus/test`, and put `annotation` inside the existing `{ tag }` object.
- Reword Goal 2 and CUJ 6 to say "listed in the catalog", and list the scanner's blind spots: comments, `test.skip`, tests that only run on demand.
- Fix the title examples that break the `user can …` rule.

_(IR2, STD2, STD4, CD3, Z5, ST2, D9, STD3)_

**A10. Settle PR 3's open investigations.**

- Investigate the bulk-add timeout, the WebKit seeding error, cleared time and the 1200 px photo before finalizing, and write the causes and files into the plan. Otherwise split PR 3 into 3a (fixes) and 3b (projects and matrix).
- Any new release note is version 1.10.0 and type `"fixed"`, with an annotation.
- Drop the impossible commit-timing hypothesis.
- Refer to tests by their post-PR-2 titles.

_(IR3, CD4, CD5, IR8)_

**A11. Load `.env` only for the Google run.**

- The local `.env` holds `NETLIFY_AUTH_TOKEN`. Loading it in `playwright.config.ts` would put that token into every test process and into the build.
- Load it only inside `real-google.ts`, or only when `E2E_GOOGLE_REAL` is set. _(CD10)_

**A12. One set of project regexes.**

- Write the final `grep` and `grepInvert` for each project in item 11, and drop the later additions in items 29 and 37.
- Consider `@chromium-skip`, which nothing uses yet, and keeping file-name `testMatch` for project-specific specs. _(STD1, CD7, Z6)_

**A13. Add Risks & Mitigations and fill Open Questions.**

- Add a short Risks section: Netlify token, Google run collisions, the phone if kept, the manual release check, and the release commit changing What's New (D10).
- Change Open Questions to name items 14–17 and the first CI timing. _(D11, S2, IZ9, S4, D10)_

**A14. Give every rejected alternative a reason.**

- F, K, M, O, P and Q have no stated reason.
- State "rejected by the author" once, at the top.
- Decide IC1 (gate production promotion in `update-release.yml`). Stage 8 recommends rejecting it, because it can strand a published tag. _(S3, ST8, IC1, IZ8)_

**A15. Define what a new reader can't infer.**

- `vp`, and how it relates to `bun`.
- That `pr-checks.yml` calls `e2e.yml`, and the allowed `environment` values.
- What `installHarness` does, and that it already accepts `Page | BrowserContext`.
- That `@desktop` never runs at phone size or on WebKit.
- `gotoApp`, `seedExpenses`, the readiness poll, and the presets.
- `E2E_ENV` and `E2E_BASE_URL`, with the URL mapping.

_(C1, C2, C3, C4, C7, C8)_

**A16. Calibrate the claims.**

- Projects can set `workers: 1`. `package.json` pins `^1.65.1`, while 1.63.0 is installed. _(ST1, IR10)_
- "53 s" covered 128 tests, a throwaway config, and 15 failures. _(ST3)_
- Replace "without any risk" with the named controls. _(ST4)_
- Label "under 2 minutes" as author-reported. _(ST10)_
- Line 201's fix location is conditional. _(ST10)_

### 🟢 Nit

**A17. Structure.**

- Promote Additional Resources and Future Improvements to H2. _(S1)_
- Netlify secrets: state "done" in one place. _(S5, C10)_
- Overview: say "the installed-app journey". _(S6)_
- Move the solution paragraph out of the Problem, and make duplicated Non-Goals into pointers. _(S7, ST9)_
- Remove drafting-history phrasing. _(S8, ST6)_
- Fix the I2 lettering, the group order and the `---` rules. _(S9)_
- Add the `device` grep and the missing blank line, and add a Technical Plan note for Goal 10. _(S10)_
- Move per-test triage and the matrix YAML to the Detailed Plan. _(Z7)_

**A18. Wording.**

- Replace subjective words with costs. _(ST7)_
- Call the WebKit journey "in a tab". _(C6)_
- Use one title for the photo test, and define "the floor". _(C11)_
- Make "each PR merges only with CI green" a merge rule. _(STD6)_
- Drop the trivia and item 20. _(STD7, IR9)_
- Name the vague nouns. _(STD8)_
- Use one `{ tag }` form. _(STD9)_
- List the Netlify variables. _(STD10)_
- Make the verification claims checkable. _(STD11)_
- Say which PR commits `design_draft.md`. _(C12)_
- Define the PostHog proxy, the Drive folder, and the need for `adb`. _(C13)_

**Minor (Stage 5):**

- A `paths` filter on `update-staging.yml` avoids deploying docs-only merges.
- `releaseNotes.test.ts` fits better under `tests/` than `src/`.

## Traceability matrix

| Raw finding                                                                 | Stage      | Action |
| --------------------------------------------------------------------------- | ---------- | ------ |
| IR1                                                                         | 9          | A1     |
| CD1                                                                         | 9          | A2     |
| Z1, D5, IR5, CD2, IC4                                                       | 5, 7, 9    | A3     |
| Z2, IR4                                                                     | 5, 9       | A4     |
| Z3, IC3, D3, IZ7, D4, STD5, IR9 (scope), CD8, CD6                           | 5, 7, 8, 9 | A5     |
| Z4, IZ6, IR7, C9, IC6, D7, D12, IC5, IR6, CD9, IZ4, D2, IC7, IZ5, D6        | 5–9        | A6     |
| IC2, D8, IZ2, C5, ST5                                                       | 5–8        | A7     |
| D1, IZ3                                                                     | 7, 8       | A8     |
| IR2, STD2, STD4, CD3, Z5, ST2, D9, STD3                                     | 5, 7, 9    | A9     |
| IR3, CD4, CD5, IR8                                                          | 9          | A10    |
| CD10                                                                        | 9          | A11    |
| STD1, CD7, Z6                                                               | 5, 9       | A12    |
| D11, S2, IZ9, S4, D10                                                       | 7, 8       | A13    |
| S3, ST8, IC1, IZ8                                                           | 5, 7, 8    | A14    |
| C1, C2, C3, C4, C7, C8                                                      | 6          | A15    |
| ST1, IR10, ST3, ST4, ST10                                                   | 7, 9       | A16    |
| S1, S5, C10, S6, S7, ST9, S8, ST6, S9, S10, Z7                              | 5–7        | A17    |
| ST7, C6, C11, STD6, STD7, IR9 (item 20), STD8, STD9, STD10, STD11, C12, C13 | 6, 7, 9    | A18    |
| Stage 5 minor (paths filter, test location)                                 | 5          | Minor  |
