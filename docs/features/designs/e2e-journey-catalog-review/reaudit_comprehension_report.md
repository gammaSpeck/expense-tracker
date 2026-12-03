# Goldfish Review Report: Re-audit Stage 6 (Comprehension)

**Target:** `docs/features/designs/e2e-journey-catalog.md` (lines 1–920, document only)
**Reviewer:** `egm-comprehension` (completed)

## What this proposes

The design turns ExTrack's Playwright suite into a list of user journeys, each titled `user can …` or `user can't …`. A Vitest check makes sure every release-note id has one of three things: an annotated test, a `test.fixme`, or an entry in a list of notes that can't be tested.

The suite moves to phone size, on Chromium (Pixel 5) and WebKit (iPhone 14), as two parallel CI jobs. A small `@desktop` set keeps the sidebar covered.

Every push to `main` except the release commit goes through the same sequence:

1. GitHub builds it.
2. The Netlify CLI deploys it to the `stage--` alias.
3. The full suite runs against the URL the deploy returns.
4. `update-staging.yml` posts an `e2e/staging` commit status.

`update-release.yml` moves `release` only when that status on the release commit's parent is `success`.

Two journeys run only on demand:

- **Real Google Drive.** The browser only ever sees `rt-fake`, never the real refresh token.
- **The Brave-installed staging PWA on an Android phone.** It acts only on the exact staging origin.

## How the existing system works, per this document

- **Specs:** 23 spec files. 128 of the 130 tests run at 1280×720 in `chromium-desktop`, so they only see the sidebar layout. All Drive tests are mocked with `page.route`.
- **Staging:**
  - It is deployed only for `feat`/`fix` commits.
  - The workflow force-pushes to a `staging` branch and Netlify builds that branch.
  - GitHub never learns when the deploy finishes.
  - The `deployed` job runs `@smoke`, and only when started by hand.
- **Traces:** recorded only on retry, and local runs have no retries.
- **Production:** whatever Netlify builds from `release`, which `update-release.yml` points at each tag.

## Findings

### C1. A release push may cancel its parent's staging run - Severity: Major

- **Affected Scope:** lines 115, 252, 255, 789.
- **Discrepancy:** The document doesn't say whether the "not a release commit" condition is at the workflow level or the job level, and `concurrency` is set for the whole workflow. If the release commit's push still starts a run, that run joins the group and cancels the parent's run. The parent is then marked `error` "superseded", and no later staging run covers it. CUJ 3's "once staging is green, rerun" never succeeds.
- **Recommendation:**
  - Say where the condition lives.
  - Give the recovery for this case: rerun the cancelled parent run.
- **Same defect as re-audit Z1.**

### C2. "Exactly one way" contradicts the "test + fixme" rows - Severity: Major

- **Affected Scope:** lines 58–63, 160, 657–666.
- **Discrepancy:** Goal 2 says each note is listed in exactly one of three ways, but item 8 has `test + fixme` rows. Item 8's routing sentence says where "untested" and "fixme" rows go, but not "test + fixme" rows.
- **Recommendation:**
  - State the rule as "annotated (test or fixme) xor untested".
  - Say that `test + fixme` rows go into both item 8 and item 9.

### C3. Nobody can tell which build the `stage--` alias holds - Severity: Major

- **Affected Scope:** lines 252, 256, 825, 830, 832.
- **Discrepancy:** Four things use the alias:
  1. `main` deploys;
  2. branch dispatches of `update-staging.yml`;
  3. direct `e2e.yml` dispatches;
  4. the phone PWA.

  The concurrency group is per ref, so a branch dispatch and a `main` run can both deploy to the alias at the same time. A reader can't tell whether the phone or a manual `e2e.yml` run is testing `main` or a branch. There are also two ways to run staging by hand (line 256 and item 28), and only one of them is documented in the README.

### C4. New release notes go under 1.10.0 without saying whether 1.10.0 has shipped - Severity: Major

- **Affected Scope:** lines 770–772.
- **Discrepancy:** What's New filters notes by `__APP_VERSION__`. If 1.10.0 has already shipped, users would not see these notes. "The authoring date" is not given.
- **Recommendation:** State that 1.10.0 is unreleased (`package.json` is 1.9.1), or target the next version.

### C5. "environment" means three different things - Severity: Nit

- **Affected Scope:** lines 35–36, 228, 235, 249.
- **Discrepancy:** The word is used for three separate things:
  - the GitHub Environment `staging`;
  - the `e2e.yml` `environment` input;
  - `E2E_ENV`.

  In the diagram, "(job environment: staging)" and "e2e.yml (environment: staging …)" look the same, which suggests the test jobs get the staging secrets.

- **Recommendation:** Give each one a distinct name.

### C6. The phone journey depends on `BASE_URL` - Severity: Nit

- **Affected Scope:** lines 71, 318.
- **Discrepancy:** Goal 9 says the phone run ignores `E2E_ENV`/`E2E_BASE_URL`, but the journey compares the page against `BASE_URL`. A stray `E2E_BASE_URL` in the shell would make the run fail. That is safe, but it doesn't match the goal.
- **Recommendation:** Clarify that Goal 9's "whatever … say" covers only which page is selected, not the whole run.

### C7. The untested-list rule doesn't cover superseded notes - Severity: Nit

- **Affected Scope:** lines 61, 638, 705.
- **Discrepancy:** `1.5.0-encrypted-backups` is listed as "replaced by …", which is not the same as "cannot be tested". The rule only covers notes about speed, layout, or hardware.
- **Recommendation:** Add superseded notes to the rule, or give this entry a different reason.

### C8. Terms that are never defined - Severity: Nit

- **Undefined terms:**
  - `isCodeChanged` (line 103).
  - `tests/support/fixtures.ts` (line 846).
  - `runInstalledPwaJourney`, `InstalledPwaHandle` and `launchChromiumInstalledPwa`: there is no one-line description of what the journey does.
  - "merge" as an import mode (line 293).
  - "EGM" (lines 601, 920).
  - "these resolutions" (line 600).
- **Unclear instruction:** which run id goes to `gh run rerun` (lines 115, 255).

### C9. The catalog promise depends on a non-goal - Severity: Nit

- **Affected Scope:** lines 57, 77.
- **Discrepancy:** Goal 1 says `--list` prints the feature list. But rewording titles and moving tests into area files are deferred until each file is next touched.
- **Recommendation:** Say what `--list` shows after PR 6.
