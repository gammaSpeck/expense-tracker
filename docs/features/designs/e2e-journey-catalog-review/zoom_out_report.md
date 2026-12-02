# Goldfish Review Report: Stage 5 (Initial Zoom Out)

**Target:** `docs/features/designs/e2e-journey-catalog.md` (lines 1–749, full file)
**Standard:** `zoom-out-standard.md`

## Reviewer Status

| Reviewer                 | Status    |
| ------------------------ | --------- |
| `egm-zoom-out`           | completed |
| `egm-inventive-catalyst` | completed |

## Prioritized Findings

### Z1. The staging result reimplements GitHub's own check display - Severity: Major

- **Reviewer Lens:** `egm-zoom-out`
- **Affected Scope:** Goal 5, CUJ 2–3, Technical Plan §4 (226–240), items 22, 23, 31.
- **Discrepancy Description:** `e2e/staging` needs a pending post, an error post, a `report` job, `statuses: write` and a `sha` input. A push-triggered run already attaches each job (`deploy`, `staging-suite (chromium|webkit)`, `google-real`) as a check on the pushed commit, with pass/fail/cancelled and a link. A failed deploy is already distinguishable by job name, and `github.sha` in a reusable workflow is the caller's commit.
- **Rationale & Recommendation:** Drop the status posts, the `report` job, the `sha` input and `statuses: write`; rely on the run's own checks. CUJ 3 works unchanged.

### Z2. Full suite on both engines against staging duplicates the PR run - Severity: Major

- **Reviewer Lens:** `egm-zoom-out`
- **Affected Scope:** Goal 5, §4 diagram (228), 242, item 25, Alternative G.
- **Discrepancy Description:** The same code already passed both engines on its PR. Deploying adds only headers, redirects, branch env vars and the CDN. Item 25 is an open-ended fix-up for mock-based tests. Alternative G conflates "deploy every commit" (justified) with "full suite there" (not argued).
- **Rationale & Recommendation:** Run `--grep @smoke` on staging (includes `security-headers`), reusing the existing `deployed` job; drop item 25.

### Z3. The phone project automates a short manual check at the design's highest risk - Severity: Major

- **Reviewer Lens:** `egm-zoom-out`
- **Affected Scope:** Goal 8, CUJ 5, §7, PR 6 (items 34–39), item 36.
- **Discrepancy Description:** Never runs in CI; a person must unlock, connect and open the app first; the only journey is launch → FAB → add expense. Costs a CDP fixture, guard, CDP storage clearing, `adb` script, runbook, a two-flag change in shared `installed-pwa.ts`, and a `grepInvert` registry entry. It is the only part that drives a profile holding production data.
- **Rationale & Recommendation:** Replace PR 6 with a one-line manual pre-release step. Revisit if phone-only bugs appear.

### Z4. Real Google decides `e2e/staging` on every merge but tests little the manual check misses - Severity: Major

- **Reviewer Lens:** `egm-zoom-out`
- **Affected Scope:** Problem 4 (41), Goal 6, §5, items 31–32, line 230.
- **Discrepancy Description:** Auth page and code exchange are intercepted (278), so consent, redirect URI and code exchange are untested; the manual personal-account check covers them. Remaining value: Drive API contract and client-secret validity. In `report`'s `needs`, an expired token, rate limit or Google outage fails a correct commit.
- **Rationale & Recommendation:** Keep it local/on demand (`test:e2e:google`), or a separate manual dispatch that doesn't affect staging's result; drop CI secret wiring and the shared concurrency group.

### IC1. The release gate was only tried at merge time - Severity: Major

- **Reviewer Lens:** `egm-inventive-catalyst`
- **Affected Scope:** Alternative H (354–358), Non-Goals (75), CUJ 3, `.github/workflows/update-release.yml`.
- **Discrepancy Description:** Production only moves when `update-release.yml` force-pushes `release` on a `v*` tag (`update-release.yml:24-28`). Gating there was never considered.
- **Rationale & Recommendation:** Before `git push -f origin release`, read the staging result on the tag commit's parent; refuse to push unless it passed. No polling, no ruleset, no dummy PR job. Liabilities: a refused promotion leaves a tag/GitHub release with production on the old version until re-run; release timing couples to staging time.

### IC2. One shared staging URL forces cancellation and lets branch runs clobber `main`'s result - Severity: Major

- **Reviewer Lens:** `egm-inventive-catalyst`
- **Affected Scope:** §4 Trigger (236), item 22 (641), README dispatch (663).
- **Discrepancy Description:** Every run deploys to and tests the one `stage--` alias, which is why `cancel-in-progress` and "cancelled run leaves pending" are needed. A manual branch dispatch shares the group and cancels an in-flight `main` run.
- **Rationale & Recommendation:** Test against the unique per-deploy URL (`<deploy_id>--gamma-expense-tracker.netlify.app`) from `netlify deploy --json`, via `E2E_BASE_URL` (already honoured, `tests/support/env.ts:14`); key concurrency by ref. The alias then serves only the phone and humans. [INFERENCE: exact JSON field names]

### IC3. The phone navigation guard has a documented blind spot - Severity: Major

- **Reviewer Lens:** `egm-inventive-catalyst`
- **Affected Scope:** §7 Guard (294), Alternative Y (468–472), item 34.
- **Discrepancy Description:** Playwright's types state `page.route` "will not intercept requests intercepted by Service Worker" (`playwright-core/types/types.d.ts:4415-4419`). The production PWA's service worker lives in the same Brave profile; a navigation served by it could bypass the guard, and `installHarness`'s page init script would then write `localStorage` on production [INFERENCE].
- **Rationale & Recommendation:** The init script exits unless `location.origin === STAGING_ORIGIN`; a `framenavigated` listener fails the run on any other main-frame origin; keep the route as a second layer.

### Z5. The release-note gate is satisfied by an empty placeholder - Severity: Nit

- **Reviewer Lens:** `egm-zoom-out`
- **Affected Scope:** Goal 2, CUJ 6, item 10.
- **Discrepancy Description:** `test.fixme(..., async () => {})` satisfies the check, so it enforces "listed", not "tested". CUJ 6's title overclaims. A commented-out annotated test also counts (IC note), so "never a false pass" in §2 is too strong.
- **Rationale & Recommendation:** Rename the goal to "every release note is listed in the catalog", or reject new `fixme` ids for the current release.

### Z6. `@chromium-skip` and the move from file matching to tags are speculative churn - Severity: Nit

- **Reviewer Lens:** `egm-zoom-out`
- **Affected Scope:** §3 (175–176, 184, 205); items 12, 37.
- **Discrepancy Description:** `@chromium-skip` has no user. Tags turn every project's `grepInvert` into a registry edited per new project.
- **Rationale & Recommendation:** Drop `@chromium-skip`; keep file-name `testMatch`/`testIgnore` for project-specific specs.

### Z7. Implementation detail in the architecture section - Severity: Nit

- **Reviewer Lens:** `egm-zoom-out`
- **Affected Scope:** §3 (191–203), §5 (262–265), item 19.
- **Discrepancy Description:** Per-test triage (repeats items 13–17), token-cache timing and inline matrix YAML sit in the Technical Plan.
- **Rationale & Recommendation:** Move them to the Detailed Implementation Plan.

### IC4. Cancelled run posts `failure`, not `pending` - Severity: Nit

- **Reviewer Lens:** `egm-inventive-catalyst`
- **Affected Scope:** 236 vs item 23 (648).
- **Discrepancy Description:** `report` runs on `always()` and posts `failure` unless all needed jobs succeeded; cancelling during tests yields `failure` [INFERENCE].
- **Rationale & Recommendation:** Map cancelled to `error` "superseded", or drop custom statuses (Z1).

### IC5. Real-Google CI disables video along with trace - Severity: Nit

- **Reviewer Lens:** `egm-inventive-catalyst`
- **Affected Scope:** §5 Report hygiene (277), item 29.
- **Discrepancy Description:** Only the trace records request headers; video and screenshots are pixels.
- **Rationale & Recommendation:** In CI turn off only `trace`; keep `video: retain-on-failure`.

### IC6. OAuth client ID and secret stored in two places - Severity: Nit

- **Reviewer Lens:** `egm-inventive-catalyst`
- **Affected Scope:** §5 Secrets (279), README (702), NFR Secrets.
- **Discrepancy Description:** Both values are already in the shipped bundle (`src/lib/driveAuth.ts:29-32`) and in every intercepted `/token` request.
- **Rationale & Recommendation:** Read `client_id`/`client_secret` from the intercepted code-exchange request; keep only the refresh token secret. Requires moving `deleteBackupFolders()` after Connect.

### IC7. A Drive clash between runs looks like an app bug - Severity: Nit

- **Reviewer Lens:** `egm-inventive-catalyst`
- **Affected Scope:** §5 Data hygiene (280), journey step 1.
- **Discrepancy Description:** Same-date filenames overwrite (`src/lib/backup.ts:256`, `driveApi.ts:158`) and step 1 deletes all folders, so a concurrent local run yields "marker not found".
- **Rationale & Recommendation:** Check the folder and file `modifiedTime` before import; fail with "test account used by another run".

### Minor (zoom-out, no ID)

- `update-staging.yml` deploys docs-only merges that PR Checks skips; a `paths` filter avoids wasted builds.
- `src/content/releaseNotes.test.ts` makes `src/` depend on `tests/e2e/`; it fits better under `tests/`.

## Combined effect if Z1–Z4 are accepted

PR 6 becomes a manual step; PR 4 shrinks to the CLI deploy, trigger change and existing `@smoke` job; PR 5 becomes local-only. About 15 of 39 items go, plus `statuses: write` and CI Google secrets. Note the tension with IC1 and IC2, which assume the staging result and staging suite stay.
