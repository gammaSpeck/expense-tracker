# Goldfish Review Report: Re-audit Stage 8 (Intermediate Zoom Out)

**Target:** `docs/features/designs/e2e-journey-catalog.md` (full) plus the re-audit reports for Stages 5–7
**Standard:** `zoom-out-standard.md`
**Reviewer:** `egm-zoom-out` (completed)

### IZ1. One change closes the release-commit / concurrency / alias cluster - Severity: Major

- **Affected Scope:** §4 (252–255), item 22 (789, 796–800), CUJ 3, Risks row 565. This covers Z1, Z3, C1, D1, D2, IR-1, IR-2, IR-4 and CD4.
- **Discrepancy:** The reports from Stages 5–7 all add more machinery: a `run_id` group, a release-commit condition repeated in three places, and two-step recovery text. They miss that `e2e.yml:21-23` already has workflow-level concurrency, `e2e-${{ github.ref }}-${{ github.event_name }}` with `cancel-in-progress`. [INFERENCE] A called workflow evaluates that group with the caller's `github` context, so a newer `main` push already cancels a suite that has been superseded.
- **Recommendation:**
  1. Delete the new `concurrency` block in `update-staging.yml`. The release commit's run skips `deploy`, so its `e2e` call never starts, and nothing cancels the parent's run.
  2. Change `report`'s `if` to `always() && github.event_name == 'push' && needs.deploy.result != 'skipped'`.
  3. Test the per-deploy URL `https://<deploy_id>--gamma-expense-tracker.netlify.app`, read with `jq -re`.
  4. Leave the CUJ 3 recovery text as it is; it becomes true again.

  Decline the `run_id` group, and decline "branch dispatch without alias". The phone needs the alias.

### IZ2. Z4 depends on Z2 - Severity: Major

- **Affected Scope:** item 23; `tests/support/env.ts:14`.
- **Discrepancy:** If the `local` job is reused with `E2E_BASE_URL: ${{ inputs.base_url }}`, every PR run gets `""`. With `??`, that breaks PRs, not only manual runs.
- **Recommendation:** Apply Z2 (`??` → `||`) and Z4 together, in the same PR.

### IZ3. Delete the `.env` parsing instead of defending it - Severity: Major

- **Affected Scope:** §5 (283), item 29, NFR Secrets. This covers D3 and CD5.
- **Discrepancy:** Bun loads `.env` into `process.env`. This was confirmed for the Bun runtime in the Stage 9 spot check. So `util.parseEnv` plus the "`process.env` untouched" claim is extra machinery, and the claim is false.
- **Recommendation:** Read the three keys from `process.env` and drop the claim.

### IZ4. Accept these deletions as written - Severity: Nit

- **Z5:** use `test.skip(browserName === "webkit", …)` in place of the `@webkit-skip` tag.
- **Z6:** drop the `pending` status, the token cache and `E2E_DEVICE_CDP_URL`.
- **Z7:** keep the exact commands in the numbered items only.
- **C4:** confirm 1.10.0 is unreleased.
- **D4:** state the OAuth consent status.

Optional: collapse the final states to `success` and `failure`, with the reason in the description.

### IZ5. Decline or shrink these - Severity: Nit

- **D5:** decline. Item 39 already chains with `&&`, so a failed `adb forward` stops the run. Also decline the user-agent check, because selecting the page by exact origin already covers it.
- **C5:** don't rename the `environment` input. Only fix the diagram label.
- **C3:** one README sentence is enough: "`stage--` holds whichever deploy finished last; CI never tests it."
- **S8:** a one-line query reference is enough.
- **ST10:** rewrite line 328 only.

### IZ6. §2 states the same rule twice (also resolves C2) - Severity: Nit

- **Affected Scope:** lines 58–63, 160–162.
- **Recommendation:** Keep two rules:
  - Each id is either annotated (by a test or a `fixme`) or on the untested list, and never both.
  - No annotation names an unknown id.

  A `test + fixme` row counts as annotated.

**New over-build:** IZ3 is the only one.
