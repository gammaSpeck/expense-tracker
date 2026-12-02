# Goldfish Review Report: Stage 8 (Intermediate Zoom Out)

**Target:** `docs/features/designs/e2e-journey-catalog.md` (lines 1–749, full file, not edited since Stage 5)
**Inputs:** `zoom_out_report.md`, `comprehension_report.md`, `critic_report.md`
**Standard:** `zoom-out-standard.md`

## Reviewer Status

| Reviewer       | Status    |
| -------------- | --------- |
| `egm-zoom-out` | completed |

## Prioritized Findings

### IZ1. Most of the proposed mitigations protect things Stage 5 suggests deleting - Severity: Major

- **Reviewer Lens:** `egm-zoom-out`
- **Affected Scope:** §4, §5 and §7. Findings D3–D5, D7, D12, IC3–IC6, ST4, C9 and C13.
- **Discrepancy Description:** Stage 7 adds layers to machinery that Stage 5 recommends deleting:
  - Without the custom commit status (Z1), D5, D7 and IC4 no longer apply.
  - Without the phone project (Z3), D3/IC3, D4, ST4, S6 and C13 no longer apply.
  - Without CI Google runs (Z4), D7, D12, IC5, IC6, the CI secrets and the concurrency group no longer apply.
- **Rationale & Recommendation:** Decide the cuts first, then add mitigations. Some mitigations bring failure modes of their own. D5, for example, is a permission change that could break every PR run.

### IZ2. The staging run can reuse the existing `deployed` job, and the deploy URL can replace the `sha` input - Severity: Major

- **Reviewer Lens:** `egm-zoom-out`
- **Affected Scope:** §4 diagram, items 22, 23 and 25. Findings D8 and IC2.
- **Discrepancy Description:** Under Z2, the existing `deployed` job (`e2e.yml:45-62`, `--grep @smoke`) already runs every always-on project, so the staging run needs no matrix. D8 and IC2 are the same fix: test the deploy-specific URL returned by `netlify deploy --json`.
- **Rationale & Recommendation:** Accept D8 and IC2 as one change. Replace the `sha` input with a `base_url` input; `env.ts:14` already honours it. This change:
  - removes the unsourced claim that the deploy is live when the command returns;
  - removes the race on the shared alias;
  - removes the need for the "cancelled run leaves pending" behaviour.

  The `deploy_url` field name is [INFERENCE].

### IZ3. D1's fix moves config into a second place; try `--remote` first - Severity: Major

- **Reviewer Lens:** `egm-zoom-out`
- **Affected Scope:** §4 (233–234). Finding D1.
- **Discrepancy Description:** Splitting the build from the deploy forces the `VITE_*` variables into GitHub, which reverses line 234.
- **Rationale & Recommendation:** Try `netlify deploy --remote` first (`sources/netlify-cli-deploy.md:47`). Netlify builds the site on its servers, so no dependency code runs next to the token on the runner. [INFERENCE: whether `--remote` honours `--alias` and `--context branch:staging`; verify in PR 4.] Fall back to D1's split only if it doesn't. Pin the exact `netlify-cli` version.

### IZ4. Delete the Drive cleanup helper instead of guarding it - Severity: Major

- **Reviewer Lens:** `egm-zoom-out`
- **Affected Scope:** §5 journey step 1, item 27. Findings D2 and IC7.
- **Discrepancy Description:** `deleteBackupFolders()` is the only destructive step Node performs. The run-unique marker already makes a stale file fail loudly. Backups from the same day overwrite each other, so the test account grows by about one file per day.
- **Rationale & Recommendation:** Remove the cleanup step and its helper. D2 then has nothing left to guard. If the helper stays, D2 becomes mandatory.

### IZ5. Check `client_id` in the existing `@smoke` auth-URL test - Severity: Major

- **Reviewer Lens:** `egm-zoom-out`
- **Affected Scope:** Problem 4 (41). Finding D6. `tests/e2e/drive-oauth.spec.ts:30-48`.
- **Discrepancy Description:** "Auth URL construction" already captures the real auth URL on deployed sites. It checks `redirect_uri`, PKCE, `access_type` and `scope`, but not `client_id`.
- **Rationale & Recommendation:** Add one assertion that `client_id` is non-empty. It runs on every staging deploy under Z2 and needs no CI Google secrets. Don't add D6's equality check inside the `google-real` routes.

### IZ6. Local real-Google runs can reuse the app's own OAuth variables - Severity: Nit

- **Reviewer Lens:** `egm-zoom-out`
- **Affected Scope:** §5 Secrets, items 27 and 33. Findings C9 and IC6.
- **Discrepancy Description:** The app already reads `VITE_GOOGLE_CLOUD_DRIVE_OAUTH2_CLIENT_ID` and `..._SECRET` (`src/config/index.ts:21-22`). Local Drive already works, so those values are in local env files [INFERENCE: which file].
- **Rationale & Recommendation:** Under Z4, Node reads those variables. `E2E_GOOGLE_CLIENT_ID` and `E2E_GOOGLE_CLIENT_SECRET` go away, the client matches the build by construction (which closes C9), and the refresh token becomes the only new secret.

### IZ7. If the phone journey stays, drop the route guard - Severity: Major

- **Reviewer Lens:** `egm-zoom-out`
- **Affected Scope:** §7 Guard and Harness. Findings D3, D4, IC3 and C3.
- **Discrepancy Description:** The real protection is selecting the page by its exact origin. The journey never navigates off that origin, so the route guard and a `framenavigated` layer defend against a navigation nothing triggers.
- **Rationale & Recommendation:** If Z3 is overruled, keep:
  - selecting the page by exact origin;
  - a one-line origin check inside the init script;
  - removing the `adb forward` when the run exits (D4).

  Drop the route guard and the `framenavigated` listener. C3 is a wording fix only: `installHarness` already accepts `Page | BrowserContext` (`tests/support/app.ts:49`).

### IZ8. A gate at production promotion conflicts with Z1 and can leave a release half-done - Severity: Major

- **Reviewer Lens:** `egm-zoom-out`
- **Affected Scope:** IC1. Non-Goals (75). `update-release.yml`.
- **Discrepancy Description:** Without custom statuses, IC1 would have to look up check runs by job name. A refusal would leave the tag and the GitHub release published while production stays on the old version.
- **Rationale & Recommendation:** Reject IC1 and keep the manual check.

### IZ9. Size the added sections to what's left after the cuts - Severity: Nit

- **Reviewer Lens:** `egm-zoom-out`
- **Affected Scope:** Findings D11/S2, S4 and ST2/D9.
- **Discrepancy Description:** After the cuts, the accepted risks are the Netlify token, collisions between local Google runs, and the phone if it's kept. The proposed Open Questions repeat items 14–17.
- **Rationale & Recommendation:**
  - Add a short Risks section.
  - Make Open Questions one line that points to items 14–17 and the first CI timing.
  - For the release-note gate, take Z5's wording.
  - Reject ST2's optional comment stripping and its per-spec requirement.

## Recommended combination

- **Z1:** accept. This removes D5, D7, IC4 and `statuses: write`.
- **Z2:** accept, reusing the `deployed` job (IZ2).
- **Z3:** accept. If overruled, apply IZ7.
- **Z4:** accept, local and on demand only. This removes D7, D12, IC5 and the CI secrets.
- **Z5, Z6, Z7:** accept.
- **IC1:** reject (IZ8).
- **IC2 + D8:** merge and accept, with the deploy URL as the input (IZ2).
- **IC3 / D3:** moot under Z3. Otherwise keep only the init-script origin check (IZ7).
- **IC6:** replace with IZ6.
- **IC7:** moot under IZ4.
- **D1:** accept the concern. Try `--remote` first, fall back to the split, and pin the exact version (IZ3).
- **D2:** moot under IZ4, otherwise required.
- **D4:** moot under Z3, otherwise accept.
- **D6:** move into the `@smoke` auth-URL test as a non-empty check (IZ5).
- **D10:** accept, and add the manual production `@smoke` run to the release checklist.
- **D11/S2:** accept, short (IZ9).
- **S4:** reduce to pointers (IZ9).
- **ST1:** accept. Use project `workers: 1` and drop the `--workers=1` flags.
- **ST2/D9:** accept the wording fix and reject the extras.
- **C3:** wording only.
- **C9:** resolved by IZ6.
