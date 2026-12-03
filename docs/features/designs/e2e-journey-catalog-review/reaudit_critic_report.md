# Goldfish Review Report: Re-audit Stage 7 (Design, Structure, Style)

**Target:** `docs/features/designs/e2e-journey-catalog.md`, FeatureRange (lines 1–590)
**Standard:** `feature-spec-standard.md` (structural)

## Reviewer Status

| Reviewer                  | Status    |
| ------------------------- | --------- |
| `egm-design`              | completed |
| `egm-structural`          | completed |
| style (`agents/style.md`) | completed |

## Design

### D1. A release merge cancels its parent's staging run, and the recovery never finishes - Severity: Major

- **Affected Scope:** §4 Trigger (252), `report` (253–254), CUJ 3 (115), Risks row 3 (565).
- **Discrepancy:** Workflow-level `concurrency` is applied when a run is queued, before any job's `if` is checked. So the release commit's run joins `update-staging-refs/heads/main` and cancels the parent's run if it is still going. The parent is then marked `error` "superseded". The gate reads that parent, so rerunning `update-release.yml` fails every time. On the release run itself, `report` posts `error` "staging deploy failed".
- **Recommendation:**
  - Keep release commits out of the shared group.
  - Exclude release commits in `report`'s `if`.
  - Write the recovery as two steps: rerun the parent's `update-staging` run, then rerun `update-release`.
- **Same defect as Z1, C1, IR-1 and IR-2.**

### D2. `deploy_url` from an `--alias` deploy is likely the shared alias [INFERENCE] - Severity: Major

- **Affected Scope:** §4 (250, 252).
- **Discrepancy:** If the URL is `stage--…`, a manual branch dispatch, or a rerun of an older commit's run, can re-point the alias while a `main` run is testing it. A `main` SHA could then get `success` for code that was never that SHA, and the release gate trusts that status.
- **Recommendation:**
  - Test `https://<deploy_id>--gamma-expense-tracker.netlify.app`.
  - Optionally, have branch dispatches deploy with no alias, so `stage--` only ever holds `main`.
  - Have PR 4's first run confirm the URL is unique to each deploy.
- **Same as Z3 and IR-4.**

### D3. The claim that `process.env` stays untouched may be wrong under `bun run` [INFERENCE] - Severity: Nit

- **Affected Scope:** §5 (283), NFR Secrets (554).
- **Discrepancy:** Bun loads `.env` automatically for `bun run` scripts. That would put `E2E_GOOGLE_REFRESH_TOKEN` into the runner's environment, which makes reading it through `util.parseEnv` pointless. The exposure is local only.
- **Recommendation:** Either remove the claim, or keep `.env` out of the run and check which keys reach a worker.

### D4. Lifetime of the stored refresh token is not stated - Severity: Nit

- **Affected Scope:** §5, CUJ 4, Risks row 6 (568).
- **Discrepancy:** If the consent screen is in "Testing" status, Google expires refresh tokens after 7 days.
- **Recommendation:**
  - State the OAuth client's publishing status.
  - Add a short procedure for making a new token.

### D5. A port clash on 9222 could attach the run to a desktop browser - Severity: Nit

- **Affected Scope:** §7 (313, 321).
- **Recommendation:**
  - Run the device script with `set -e`, so a failed `adb forward` stops it.
  - Optionally, check that the user agent says Android before picking a page.

## Structure

### S1. "§7" doesn't contain the full `test:e2e:device` script - Severity: Nit

Line 199 points to §7, but the full script is only in item 39. Point to item 39.

### S2. The NFR "PR time" bullet cites a nonexistent Open Question - Severity: Nit

Line 556 cites Open Questions for `chromium-desktop` and installed-app timing, but Open Questions covers only `webkit`. Widen the question or remove the reference.

### S3. Section references use mixed styles - Severity: Nit

References appear as "§N", "Technical Plan §N", "section N" and "(section N)". Use "§N" everywhere.

### S4. No `---` before Risks & Mitigations / Additional Resources - Severity: Nit

Keep H2 for these sections, and add the rule before line 559 or before line 572.

### S5. Missing blank line after the table at line 217 - Severity: Nit

### S6. Bold lead-ins end with inconsistent punctuation; the glossary isn't a heading - Severity: Nit

Some lead-ins (lines 24, 32, 44, 46, 202, 311) end with a period and others with a colon. Pick one ending. Optionally make "Terms" an H3.

### S7. Security risks are described in both NFR and Risks - Severity: Nit

Lines 554–555 repeat lines 563 and 569. Keep the full text in Risks and point to it from NFR.

### S8. The PostHog numbers have no link or saved copy - Severity: Nit

Alternatives 7–11 rest on these numbers (line 575). Save the query result in `sources/`.

## Style

### ST1. "Spare phone" contradicts "primary device" - Severity: Major

Line 22 calls it spare; lines 52 and 542 say it is the primary device. Drop "spare".

### ST2. CI timing claims go beyond what was measured - Severity: Major

- Lines 44, 219, 361–362 and 392 state CI timings that were never measured.
- Line 556's "15 failures" is really 2 Chromium + 13 WebKit.

Mark these as expectations until PR 3's first run.

### ST3. "Installed-app journey" is used for a run in a normal tab - Severity: Major

Lines 44, 83, 103 and 318–320. Define the term once in Terms.

### ST4. `@desktop` has three different definitions - Severity: Major

Lines 70, 186 and 380 each describe the set differently. Define it once in §3.

### ST5. Goal 8 says "whole suite" - Severity: Major

Line 70. Write "every test not tagged `@desktop` (WebKit: nor `@webkit-skip`)".

### ST6. Alternative 22 calls build-then-deploy "fully specified" while `deploy_url` is still open - Severity: Major

Line 466. Qualify the claim.

### ST7. Goal 9's "whatever `E2E_ENV` or `E2E_BASE_URL` say" goes too far - Severity: Major

§7 compares the page against `BASE_URL`. Limit the claim to page selection (same as C6).

### ST8. "passes about 3 minutes" reads as test results - Severity: Nit

Lines 221, 567, 587. Use "exceeds".

### ST9. "No commit stays pending" claims too much - Severity: Nit

Line 254. A runner failure still leaves `pending`; the gate stays safe because it rejects `pending`.

### ST10. Some rejection reasons are fragments - Severity: Nit

Lines 328, 404, 474, 524. Write full sentences that weigh the cost against the benefit. Drop line 328.

### ST11. Drive growth claims are loose - Severity: Nit

Lines 296 and 516. "One file per run; same-day runs overwrite."

### ST12. Unmeasured or overstated capability claims - Severity: Nit

- Line 164's "under a second" was never measured.
- Line 311: the `brave-mobile-pwa` project also runs the real service worker.

### ST13. Units, counts, repetition and reference styles drift - Severity: Nit

Lines 373–391, 109, 249 and 448. Use "returning users" / "app opens", give exact counts, and keep one "readable in GitHub" sentence.
