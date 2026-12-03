# Goldfish Review Report: Re-audit Stage 5 (Initial Zoom Out)

**Target:** `docs/features/designs/e2e-journey-catalog.md` (lines 1–920, full file)
**Standard:** `zoom-out-standard.md`
**Mode:** fresh-context re-audit. Reviewers were told not to read the round-1 reports and not to re-argue the author's decisions D-A to D-E unless the mechanism itself is defective.

## Reviewer Status

| Reviewer                 | Status                                                                        |
| ------------------------ | ----------------------------------------------------------------------------- |
| `egm-zoom-out`           | completed                                                                     |
| `egm-inventive-catalyst` | not run (429 rate limit, retry-after about 2.2 h); retry once, then leave out |

## Prioritized Findings

### Z1. The release commit's run cancels its parent's staging run and posts a false red status - Severity: Major

- **Reviewer Lens:** `egm-zoom-out`
- **Affected Scope:** §4 (252–255), item 22 (789, 796–800), CUJ 3 (115).
- **Discrepancy Description:** Release commits are skipped by a job-level `if`, which today is at `update-staging.yml:15`. The new `concurrency` group is set for the whole workflow with `cancel-in-progress: true`. So when the release PR is merged, the release commit's push still starts a run in `update-staging-refs/heads/main`. That run causes two problems:
  - It cancels the parent's run if that run is still going, and the parent then gets `error` "superseded".
  - `report` runs anyway because of `always()`. It sees `deploy` skipped (`skipped != 'success'`) and posts `error` "staging deploy failed" on the release commit, on every release.
- **Rationale & Recommendation:**
  - Keep release-commit runs out of the shared group, for example by using `github.run_id` as their group.
  - Add the same release-commit condition to `report`'s `if`, so those runs post no status.
  - Change the recovery text: the parent's staging run has to be rerun, because it will never turn green on its own.

### Z2. An empty `base_url` breaks manual staging runs - Severity: Major

- **Reviewer Lens:** `egm-zoom-out`
- **Affected Scope:** §4 (256), item 23 (805), item 25.
- **Discrepancy Description:** On a manual dispatch, `E2E_BASE_URL: ${{ inputs.base_url }}` is set to `""`. `tests/support/env.ts:14` uses `??`, so `BASE_URL` becomes `""`. Line 256 says manual runs "still test the `stage--` alias", but in fact they break.
- **Rationale & Recommendation:** Change `??` to `||` in `env.ts:14`.

### Z3. `deploy_url` is probably the shared alias URL, not a URL for this deploy [INFERENCE] - Severity: Major

- **Reviewer Lens:** `egm-zoom-out`
- **Affected Scope:** §4 (250), Open Questions (93), item 22 (794).
- **Discrepancy Description:** With `--alias`, the CLI probably reports the `https://stage--…` URL. If it does:
  - The claim that "tests never depend on the shared `stage--` alias" is false.
  - The concurrency group is per ref, so a branch dispatch can redeploy `stage` while `main`'s suite is running. The status would then be posted for code that was not the code tested.
- **Rationale & Recommendation:**
  - Build the URL from `deploy_id` instead: `https://<deploy_id>--gamma-expense-tracker.netlify.app`.
  - Use `jq -re`, so a missing key fails the deploy instead of testing the URL `"null"`.
  - Widen the open question from "what is the field name" to "is this URL unique to the deploy".

### Z4. `staging-suite` copies the `local` matrix job - Severity: Major

- **Reviewer Lens:** `egm-zoom-out`
- **Affected Scope:** §4 (259), item 23 (805).
- **Discrepancy Description:** The new job repeats the matrix, the `e2e-setup` inputs, the projects and the upload, and the plan itself says it must stay "the same as `local`". `env.ts` already decides from `E2E_ENV` whether to start the local server.
- **Rationale & Recommendation:** Reuse `local` with:
  - `if: inputs.environment != 'production'`
  - `E2E_ENV: ${{ inputs.environment }}`
  - `E2E_BASE_URL: ${{ inputs.base_url }}`
  - artifact `playwright-report-${{ inputs.environment }}-${{ matrix.engine }}`

  This leaves one job instead of two.

### Z5. The `@webkit-skip` tag duplicates `test.skip(condition, reason)` - Severity: Major

- **Reviewer Lens:** `egm-zoom-out`
- **Affected Scope:** §3 (186, 191, 211), Alternative 13 (406–410), item 16 (748–749), item 21, Verification Plan (911).
- **Discrepancy Description:** The suite already uses `test.skip(condition, reason)` (`drive-oauth.spec.ts:51`, `security-headers.spec.ts:24`). Only two tests need the WebKit skip.
- **Rationale & Recommendation:** Use `test.skip(browserName === "webkit", "Playwright WebKit: …")` in those two tests. The reason then shows in the report. This removes:
  - the tag;
  - the `@webkit-skip` half of the `webkit-mobile` filter;
  - the README rule;
  - the `git diff | grep` check;
  - the prefix-clash argument in Alternative 13.

### Z6. Small extras nobody needs yet - Severity: Nit

- **Reviewer Lens:** `egm-zoom-out`
- **Affected Scope:** §4 (230), §5 (284), §7 (313), items 22, 29, 35.
- **Rationale & Recommendation:**
  - **The `pending` status:** drop it. The gate already treats a missing status as a failure, and dropping it removes `statuses: write` from the job that holds the Netlify token step.
  - **The cache in `getAccessToken()`:** drop it. A short local run makes two or three token calls, and each token lasts an hour.
  - **`E2E_DEVICE_CDP_URL`:** hardcode it. The script always forwards port 9222.
  - **`jq 'keys'`:** remove it once the first run has confirmed the field name.

### Z7. The architecture sections repeat exact commands from the numbered items - Severity: Nit

- **Reviewer Lens:** `egm-zoom-out`
- **Affected Scope:** §4 (252–255), §7 (313–316), items 22, 24, 35.
- **Rationale & Recommendation:** The `gh api … --jq` call, the status post and `browser.contexts().flatMap(...)` each appear twice. Keep only the data flow and the invariants in §4 and §7, and keep the exact commands in the numbered items.
