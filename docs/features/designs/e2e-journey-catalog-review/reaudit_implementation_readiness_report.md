# Goldfish Review Report: Re-audit Stage 9 (Implementation Readiness)

**Target:** `docs/features/designs/e2e-journey-catalog.md`, DetailedRange (lines 591–920)
**Standard:** `implementation-readiness-standard.md`

## Reviewer Status

| Reviewer                       | Status    |
| ------------------------------ | --------- |
| `egm-implementation-readiness` | completed |
| `egm-codebase-details`         | completed |
| style (`agents/style.md`)      | completed |

## Orchestrator spot checks

| Finding    | Check                                                                                                                                                    | Result                                                                    |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| CD1        | `.github/workflows/e2e.yml:30-31` sets only `E2E_ENV`. No `VITE_*` value appears anywhere under `.github/`. `src/config/index.ts:21` falls back to `""`. | Confirmed                                                                 |
| CD2        | `installed-pwa.ts:101,106` call `.tap()`. `hasTouch: true` is set only in the local Chromium context (line 22).                                          | Confirmed in the repo; the Playwright internals are cited by the reviewer |
| CD5        | `bun --print "Boolean(process.env.NETLIFY_AUTH_TOKEN)"` prints `true`; `node -e` prints `false`. Bun has a `--no-env-file` flag.                         | Confirmed for the Bun runtime                                             |
| IR-3 / CD3 | `tests/support/env.ts:14` uses `??`.                                                                                                                     | Confirmed                                                                 |

## Findings

### CD1. The new `client_id` assertion fails on every PR - Severity: Blocker

- **Affected Scope:** item 26 (820).
- **Discrepancy:** The CI `local` build has no `VITE_GOOGLE_CLOUD_DRIVE_OAUTH2_CLIENT_ID`, so `driveAuth` sends `client_id=`. An unconditional `toBeTruthy()` therefore fails in both mobile projects.
- **Recommendation:** Assert only when `isDeployed`. Staging and production builds have the value, and that is where a missing client actually matters.

### IR-1 / IR-2 / CD4. A release commit cancels the parent's staging run; `report` marks every release commit red - Severity: Major

- **Affected Scope:** items 22 and 24; §4 (255); item 28.
- **Discrepancy:** Item 22 does not say which jobs carry the release-commit condition. It is the same defect as Z1, C1 and D1.
- **Recommendation:**
  - Give release commits their own concurrency group, for example `group: ${{ startsWith(github.event.head_commit.message, 'chore(main): release') && github.sha || format('update-staging-{0}', github.ref) }}`.
  - Add the same condition to `report`'s `if`.
  - Write the two-step recovery in item 28.

### IR-3 / CD3. A manual `e2e.yml` staging dispatch gets `E2E_BASE_URL=""` - Severity: Major

- **Affected Scope:** items 23 and 25.
- **Recommendation:** In item 25, change `??` to `||` in `env.ts:14`.

### IR-4. `deploy_url` is probably the shared alias [INFERENCE] - Severity: Major

- **Affected Scope:** item 22, step 4; Open Questions.
- **Recommendation:** Build the URL as `https://$(jq -re .deploy_id deploy.json)--gamma-expense-tracker.netlify.app`.

### CD2. The phone journey throws at its first `tap()` - Severity: Major

- **Affected Scope:** items 35–37.
- **Discrepancy:** The default context from `connectOverCDP` has no `hasTouch`, so `locator.tap()` throws "The page does not support tap".
- **Recommendation:** Add a handle flag that switches the device run to `click()`. Also name the CDP session call: `devicePage.context().newCDPSession(devicePage)`.

### CD5. `bun run` loads `.env` into `process.env` - Severity: Major

- **Affected Scope:** items 29, 32 and 39; §5 (283); NFR Secrets (554).
- **Discrepancy:** Bun loads `.env` automatically, which was confirmed above. So `E2E_GOOGLE_REFRESH_TOKEN` and `NETLIFY_AUTH_TOKEN` reach Playwright, its workers and the build, whatever `real-google.ts` does. This also applies to today's `bun run test:e2e`.
- **Recommendation:** Run the on-demand scripts with `bun --no-env-file run …` and keep `util.parseEnv`. Otherwise, drop the "untouched" claim and document the local exposure. Same as D3.

### IR-5 / CD6. `deploy` has no `runs-on` or `timeout-minutes`; `staging-suite` has no timeout - Severity: Nit

- **Recommendation:** Use `ubuntu-latest`, with a 10-minute timeout for `deploy` and 30 minutes for the suite, matching `local`.

### IR-6. Brave's DevTools socket name is not recorded as checked - Severity: Nit

- **Recommendation:** Add `adb shell cat /proc/net/unix | grep devtools_remote` to the item 40 runbook.

### IR-7. Item 20 hardcodes 1.10.0 - Severity: Nit

- **Recommendation:** Say "next unreleased version (1.10.0 while `package.json` is 1.9.1)".

### CD7. `package.json:25` and `README.md:122` still describe a `@smoke`-only staging run - Severity: Nit

- **Recommendation:** Update both in PR 4.

### CD8. PR 0 names one review commit; there are two (`549a253`, `7740839`) - Severity: Nit

### CD9. `git diff | grep -n "@webkit-skip"` can't show the comment above each tag - Severity: Nit

- **Recommendation:** Use `-B1`, or remove the check if Z5 drops the tag.

### CD10. Item 7 cites `backup.test.ts` but uses `import.meta.dirname` - Severity: Nit

- **Recommendation:** Use the working-directory pattern the cited test already uses (`"tests/e2e"`).

## Style (DetailedRange)

### SD-01. "CI matrix" is used before PR 3 creates it - Severity: Major

- **Affected Scope:** lines 593 and 911.
- **Recommendation:** Write "PR Checks passes" for PRs 0–2.

### SD-03. Item 8's Status column has no legend; "test + fixme" has no routing rule - Severity: Major

- **Recommendation:** Add a legend that covers all four values. Same as C2.

### SD-04. "Each failure measured on 2026-11-28 is fixed" gives no count or mapping - Severity: Major

- **Affected Scope:** line 714.
- **Recommendation:** State the total and which item fixes each group.

### SD-05. "Under load" and "stressed WebKit runs" are not defined - Severity: Major

- **Affected Scope:** item 12.
- **Recommendation:** Give the `--repeat-each` and worker values.

### SD-06. Confirmation results use mixed units - Severity: Major

- **Affected Scope:** items 14, 15 and 17.
- **Recommendation:** Use one format everywhere: the command, how many times it was repeated, and passes per engine.

### SD-08. The 1.9× figure doesn't match the gray-noise numbers given (about 1.5×); "K" is ambiguous - Severity: Major

- **Affected Scope:** item 17.

### SD-11. Item 27 is one overloaded sentence - Severity: Major

- **Recommendation:** Split it into three steps. Say "manual dispatch posts no status" once.

### SD-02, SD-07, SD-09, SD-10, SD-12, SD-13 - Severity: Nit

- **SD-02:** a commit is referenced without a hash.
- **SD-07:** two claims need `[INFERENCE]` or evidence (lines 735, 742).
- **SD-09:** move the inline YAML and shell into fenced blocks (lines 765, 792, 794, 810).
- **SD-10:** write "run cancelled" instead of "superseded", and state that the first matching rule wins.
- **SD-12:** define "the production check" and give the consent-and-revoke steps (lines 830, 861).
- **SD-13:** split the Verification bullets by PR, and name the lint rule.
