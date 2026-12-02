# Goldfish Review Report: Stage 9 (Implementation Readiness)

**Target:** `docs/features/designs/e2e-journey-catalog.md` (`510-749`, DetailedRange)
**Standards:** `implementation-readiness-standard.md` (`egm-implementation-readiness`, `egm-codebase-details`); none (`egm-style`)

## Reviewer Status

| Reviewer                       | Status    |
| ------------------------------ | --------- |
| `egm-implementation-readiness` | completed |
| `egm-codebase-details`         | completed |
| `egm-style`                    | completed |

## Prioritized Findings (Blockers -> Major -> Nits)

### IR1. The `@webkit` pattern also matches `@webkit-skip`, so CI fails in PR 3 - Severity: Blocker

- **Reviewer Lens:** `egm-implementation-readiness`
- **Affected Scope:** Items 11, 12, 16 and 17 (583–613); the verification line at 741.
- **Discrepancy Description:** The regular expressions `/@webkit/` (the `grep` for `webkit-mobile-pwa`) and `/…|@webkit|…/` (the `grepInvert` for `chromium-mobile`) both match `@webkit-skip`. A test tagged under item 16 or item 17 would therefore:
  1. disappear from `chromium-mobile`;
  2. be picked up by `webkit-mobile-pwa`, which has no `browserName` set and so defaults to Chromium (`playwright.config.ts:28`);
  3. run in the `webkit` job, which installs only WebKit, and fail.
- **Rationale & Recommendation:** Give the installed-app tag a name that no other tag contains, for example `@webkit-pwa`. Add a `--list` check per project to the PR 3 verification.

### CD1. PR 0's description of the branch is wrong - Severity: Blocker

- **Reviewer Lens:** `egm-codebase-details`
- **Affected Scope:** 514, 521
- **Discrepancy Description:** Commit `6607b66` already adds both design files. Commits `4b9a318` (replace graft with CodeGraph: −43 lines of `AGENTS.md`, plus a `pr-checks.yml` edit) and `a7ae909` (the EGM artifact path) are on the branch but not listed. The branch is 2 commits ahead of `origin`, so "already pushed" is not true.
- **Rationale & Recommendation:** List every commit PR 0 contains, or move the unrelated ones to another branch first. Then rewrite line 521.

### IR5 / CD2. Posting the commit status has no permission, no token and no command - Severity: Major

- **Reviewer Lens:** `egm-implementation-readiness`, `egm-codebase-details` (separate from Stage 7 D5)
- **Affected Scope:** Items 22 and 23 (637–648)
- **Discrepancy Description:** `e2e.yml` sets `permissions: contents: read` (`e2e.yml:18-19`), and `report` doesn't raise it to `statuses: write`. The plan sets no `GH_TOKEN`, gives no command for the `pending` and `error` posts, and doesn't map `NETLIFY_*` from `secrets` to `env`. As written, the post fails with HTTP 403.
- **Rationale & Recommendation:** Write out the exact `permissions` and `env` blocks and the `gh api … -f state= -f context=e2e/staging -f target_url= -f description=` call for all three posts. Or drop the custom status (Stage 5 Z1).

### IR2 / STD2 / STD4. Which test proves each release note is left to the implementer - Severity: Major

- **Reviewer Lens:** `egm-implementation-readiness`, `egm-style`
- **Affected Scope:** Items 7, 8 and 9 (555–571)
- **Discrepancy Description:** About 23 note ids have no named proving test and no new title. Line 571 ("any further gaps") hands over the call between tested and untested. Read literally, "each of the 33 entries" conflicts with items 6 and 9: annotating every note would make the item 7 check fail. Item 7 gives no regular expression, no path base and no export name (`RELEASE_NOTES`).
- **Rationale & Recommendation:** Add a table mapping each id to its spec file, current title, new title, or `fixme`/untested status. State the rule: behavior a user can trigger becomes a `fixme`; speed, layout and hardware notes go in the untested list. Fix the regular expression, resolve paths from `import.meta.dirname`, and say `annotation` goes into the existing `{ tag }` object.

### IR3. PR 3 contains open investigations with no fixed set of files - Severity: Major

- **Reviewer Lens:** `egm-implementation-readiness`
- **Affected Scope:** Items 14, 15 and 17 (595–613)
- **Discrepancy Description:**
  - Three items end in "find why", "and/or" or "possibly `src/`", so their files can't be named in advance.
  - "Next patch version" is wrong: the next unreleased version is 1.10.0 (`releaseNotes.ts:9-10`).
  - A new release note would also need an annotation, or the PR 2 check fails.
- **Rationale & Recommendation:** Run the three investigations before finalizing and write the causes and files into the plan. Otherwise, split PR 3 into 3a (fixes) and 3b (projects and matrix). Use 1.10.0, plus an annotation.

### IR4. PR 4 merges before the tests that fail on staging are fixed - Severity: Major

- **Reviewer Lens:** `egm-implementation-readiness`
- **Affected Scope:** Item 25 (655–658); 742
- **Discrepancy Description:** The fixes only happen after the first staging run on `main`, so `main` shows `failure` until a later PR.
- **Rationale & Recommendation:** Run `gh workflow run update-staging.yml --ref <pr4-branch>` before merging, and fix the failures in the same PR.

### IR6. PR 5 turns `e2e/staging` red if the secrets aren't set first - Severity: Major

- **Reviewer Lens:** `egm-implementation-readiness`
- **Affected Scope:** Items 27, 31 and 33 (669–702); 743
- **Discrepancy Description:** There's no step to add the secrets before merging. `getAccessToken()` has no defined behavior when variables are missing. The `env` mapping, the setup inputs and the artifact name are missing, even though line 743 asks you to `grep` an artifact.
- **Rationale & Recommendation:** Add the pre-merge secrets step. Specify the error thrown when a variable is missing. Write out the `env` block, `browsers: chromium`, `isBraveNeeded: "false"`, and the `upload-artifact` name.

### IR7. The token recipe only works if the local OAuth client is the staging client - Severity: Major

- **Reviewer Lens:** `egm-implementation-readiness`
- **Affected Scope:** Item 33 (702)
- **Discrepancy Description:** A refresh token minted on `localhost:3000` belongs to the local client. It works only with that same client. If the staging client is different, `getAccessToken()` fails.
- **Rationale & Recommendation:** State that the two clients must be the same, or mint the token against the staging client. Stage 8 IZ6 (reuse the `VITE_*` keys, local-only) removes this problem.

### CD10. Loading `.env` in `playwright.config.ts` leaks unrelated secrets into every run - Severity: Major

- **Reviewer Lens:** `egm-codebase-details`
- **Affected Scope:** Items 27 and 29 (672, 682)
- **Discrepancy Description:** `.env` exists, and its keys include `NETLIFY_AUTH_TOKEN` and `VITE_GOOGLE_CLOUD_DRIVE_OAUTH2_*`. Loading it in the config puts the Netlify token into every test process and into the `webServer` build. [INFERENCE] `bun run` already loads `.env` into script environments, so the load may also be redundant locally.
- **Rationale & Recommendation:** Load the file only inside `real-google.ts`, or only when `E2E_GOOGLE_REAL` is set.

### STD1 / CD7. The `grepInvert` contents disagree across items 11, 29 and 37 - Severity: Major

- **Reviewer Lens:** `egm-style`, `egm-codebase-details`
- **Affected Scope:** Items 11, 29 and 37 (583, 682, 724)
- **Discrepancy Description:** Technical Plan §3 already lists `@google-real` and `@device` in the PR 3 patterns, and items 29 and 37 add them again. Item 37 also adds a `grepInvert` to projects that only use `grep`.
- **Rationale & Recommendation:** Write the final regular expressions for each project in item 11 and remove the later additions.

### STD3. The title rule contradicts its own examples - Severity: Major

- **Reviewer Lens:** `egm-style`
- **Affected Scope:** Items 8, 9 and 10
- **Discrepancy Description:** The rule is `user can <goal>`, but the examples include "user can't save …" and "user is reminded weekly".
- **Rationale & Recommendation:** Either reword the examples to follow the rule, or widen the rule.

### STD5. The device fixture's page-matching rule and error text are undefined - Severity: Major

- **Reviewer Lens:** `egm-style`
- **Affected Scope:** Item 34 (709); 744
- **Discrepancy Description:** The verification expects an "Open the ExTrack PWA installed from …" error, but item 34 never states how a page is matched, what happens when nothing matches, or the exact text of the error.
- **Rationale & Recommendation:** State the matching rule, the error that is thrown, and its exact text.

### CD3. The unit test misses the repo's import rule and export name - Severity: Nit

- **Reviewer Lens:** `egm-codebase-details`
- **Affected Scope:** Item 7 (555)
- **Discrepancy Description:** `vite-plus/prefer-vite-plus-imports` is set to error (`vite.config.ts:113`). The existing precedent is `vite-plus/test` with `readFileSync` (`backup.test.ts:1,3,71`), and the export is named `RELEASE_NOTES`.
- **Rationale & Recommendation:** Name all three in the item.

### CD4. The release-note type is named wrongly - Severity: Nit

- **Reviewer Lens:** `egm-codebase-details`
- **Affected Scope:** Items 14 and 17
- **Discrepancy Description:** The plan says `fix`, but `ReleaseNoteType` is `"new" | "improved" | "fixed"` (`releaseNotes.ts:16`).
- **Rationale & Recommendation:** Use `type: "fixed"`.

### CD5. The first WebKit seeding hypothesis can't happen - Severity: Nit

- **Reviewer Lens:** `egm-codebase-details`
- **Affected Scope:** Item 15 (603)
- **Discrepancy Description:** `gotoApp` polls inside a readonly transaction, which only sees committed data. The error comes from `db.ts:62`, after an unversioned `indexedDB.open`.
- **Rationale & Recommendation:** Drop the commit-timing hypothesis and keep the lead that Dexie is upgrading or changing the version.

### CD6. The `isWebkit` rename leaves stale references - Severity: Nit

- **Reviewer Lens:** `egm-codebase-details`
- **Affected Scope:** Item 36 (719)
- **Discrepancy Description:** `isWebkit` is still mentioned in comments at `installed-pwa.ts:29,55,119-120` and in `pwa-webkit-mobile.spec.ts:8`.
- **Rationale & Recommendation:** Add the spec file to the item and list the comments to update.

### CD8. The device project repeats a URL the config already resolves - Severity: Nit

- **Reviewer Lens:** `egm-codebase-details`
- **Affected Scope:** Items 34, 37 and 38
- **Discrepancy Description:** `E2E_ENV=staging` already sets `baseURL`, and `runInstalledPwaJourney` compares URLs against `BASE_URL` (`installed-pwa.ts:108`). The default `E2E_DEVICE_CDP_URL` is missing from item 34.
- **Rationale & Recommendation:** Remove the `baseURL` override or import `STAGING_ORIGIN`, and state the default CDP endpoint.

### CD9. The Google test's second context runs at desktop size - Severity: Nit

- **Reviewer Lens:** `egm-codebase-details`
- **Affected Scope:** Item 28 (677)
- **Discrepancy Description:** `browser.newContext()` doesn't inherit the project's Pixel 5 settings.
- **Rationale & Recommendation:** Spread `devices["Pixel 5"]` into the new context.

### IR8. Titles and line numbers go stale after PR 2 - Severity: Nit

- **Reviewer Lens:** `egm-implementation-readiness`
- **Affected Scope:** Items 13, 14, 16 and 17
- **Discrepancy Description:** PR 2 renames tests and adds `fixme` entries, so PR 3's references to titles and `:188`/`:93`/`:12` go stale.
- **Rationale & Recommendation:** Refer to the tests by their titles after PR 2.

### IR9. Item 20 does nothing, and item 34's fixture scope is missing - Severity: Nit

- **Reviewer Lens:** `egm-implementation-readiness`
- **Affected Scope:** Items 20 and 34
- **Discrepancy Description:** Item 20 says "None expected". Item 34 doesn't state the fixture scope, while the brief decided routes are installed once per worker.
- **Rationale & Recommendation:** Delete item 20. Make `devicePage` worker-scoped.

### IR10 / ST1. Playwright version references are wrong - Severity: Nit

- **Reviewer Lens:** `egm-implementation-readiness` (cross-checked by the Elephant)
- **Affected Scope:** 186
- **Discrepancy Description:** `package.json` pins `@playwright/test ^1.65.1`, while the installed `node_modules` copy is 1.63.0 (checked 2026-12-02). Both versions support project-level `workers`.
- **Rationale & Recommendation:** Remove the version claim and use `workers: 1` on the project.

### STD6–STD11. Precision nits - Severity: Nit

- **Reviewer Lens:** `egm-style`
- **Affected Scope:** 512, 519, 533, 521, 588–608, 665, 741, 744; items 13, 14, 15, 17, 22, 35, 36
- **Discrepancy Description:**
  - "Each keeps CI green" reads as a prediction. Make it a merge rule.
  - Three bits of history trivia should be dropped.
  - Several verbs and nouns are too vague to act on: "a phone-size" test, "broken at phone size", "and/or", "the add-expense form", "secrets passed by name" (PR 4 needs none), "builds a handle", "returns `true, true`", and the PR line 521 refers to without naming it.
  - The `{ tag: … }` form is used inconsistently.
  - The Netlify variables are never named.
  - Two verification claims can't be checked: production data unchanged, and the `@webkit-skip` reason comment.
- **Rationale & Recommendation:** CALIBRATE each one. Name the file, the field values, the PR, the variables, and the check that proves each claim.

**Severity breakdown:** 2 Blocker, 10 Major, 11 Nit (after merging duplicates).
