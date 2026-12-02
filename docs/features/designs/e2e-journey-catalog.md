# End-to-End Journey Catalog for ExTrack

- **Author:** gammaSpeck
- **Status:** Proposed
- **Date:** 2026-11-30

---

## Overview

ExTrack is a local-first expense tracker. It is a React 18 app built with Vite and installed as a PWA. Data lives in IndexedDB through Dexie, and the app can upload encrypted backups to Google Drive. One developer maintains it.

This design turns the Playwright end-to-end suite into the app's working specification: a list of user journeys, each named for what a user can do, each checked through what a user can see. The suite has two jobs:

1. **Guard upgrades.** A React upgrade, a major dependency bump or a refactor must not silently break a feature that shipped earlier.
2. **Ease a rebuild.** If the app later moves to another storage layer (for example SQLite) or becomes a native app, the journey list says what must still work, and the tests check each listed journey.

The design also adds three things the suite cannot do today:

- run against the deployed staging site after every merge, and record whether that commit passed;
- exercise real Google Drive with a dedicated test account, without the account's long-lived token ever reaching the browser or a test report;
- run the installed-app journey on demand against the ExTrack PWA installed from Brave on a spare Android phone, pinned to the staging origin (Technical Plan §7).

**Already built, not re-planned here.** Branch `chore/e2e-pr-filter-lint-guard` already contains:

- the PR filter (`.github/workflows/pr-checks.yml`, a `changes` job): end-to-end runs on every PR except release-please PRs and PRs that change only docs or non-E2E CI files;
- the lint guard (`vite.config.ts`): specs in `tests/e2e/**` may not use `indexedDB`, `localStorage`, `sessionStorage` or import `readExpenses`; 12 existing specs are exempt, and that list may only shrink;
- removal of the Chrome standalone spec, and the Safari spec renamed to `pwa-webkit-mobile.spec.ts` (project `webkit-mobile-pwa`).

The brainstorm brief, with both review rounds, is [`concepts_brief.md`](./e2e-journey-catalog-review/concepts_brief.md).

**Terms used below.**

- **`vp`**: the Vite+ command-line tool (`vite-plus`) that runs the build, Vitest, oxlint and the formatter. `bun run test` calls `vp test`; `bun run lint` calls `vp lint`.
- **`pr-checks.yml` and `e2e.yml`**: `pr-checks.yml` runs on every PR and calls `e2e.yml` as a reusable workflow with `environment: local`. `e2e.yml` accepts `local`, `staging` or `production`.
- **`E2E_ENV` and `E2E_BASE_URL`**: `tests/support/env.ts` maps `E2E_ENV` to a URL (`local` → `http://localhost:4173`, which also starts a local preview server; `staging` → the staging URL; `production` → `https://extrack.madhukm.com`). `E2E_BASE_URL` overrides that URL. `isDeployed` is true for any value other than `local`.
- **`installHarness`** (`tests/support/app.ts`): accepts a page or a browser context. It answers the analytics proxy (`/xtk/*`, which `public/_redirects` forwards to PostHog) and Google Fonts with empty responses, and adds an init script that presets theme (dark), currency (INR) and the backup reminder (never) in `localStorage`.
- **`gotoApp`** (`tests/support/app.ts`): navigates, then waits until IndexedDB holds the default categories.
- **`seedExpenses`** (`tests/support/db.ts`): writes expense rows straight into IndexedDB, then reloads the page.
- **Drive backup folder**: the app uploads backups to a Drive folder named `ExTrack Backups`.

## The Problem

**What exists today.** 23 Playwright spec files (130 tests) and 4 Vitest unit-test files. The full local suite runs on PRs in under 2 minutes (author-reported). Tests fake Google with `page.route` (`tests/support/mock-drive.ts`). Three projects run: `chromium-desktop`, `brave-mobile-pwa`, `webkit-mobile-pwa`. 128 of the 130 tests run in `chromium-desktop` at 1280×720. That is above the app's 1024 px mobile breakpoint (`src/hooks/use-mobile.tsx`), so they test the sidebar layout. Only the two installed-app journeys see the phone layout (floating Add button, bottom navigation).

**What is wrong with it:**

1. **Nobody can tell which features are covered.** Test titles describe code and test data ("fixes TagTab.tsx:17", "mixed5 tag usage counts"), not user behavior. Nothing links the 33 entries in `src/content/releaseNotes.ts` to tests. The brainstorm audit found at least five shipped features with no test, for example duplicate-save protection (`1.0.2-duplicate-save`) and weekly and monthly backup reminders (`1.5.0-backup-reminders`).
2. **Failures leave little to inspect.** `trace` is `on-first-retry`, and local runs have 0 retries, so a local failure never records a trace. The HTML report is produced only in CI. There is no switch for screenshots or video when the developer wants to look at a passing run before a release.
3. **The deployed site is never tested automatically.** `update-staging.yml` deploys staging only for commits whose message starts with `feat` or `fix`, so `refactor` and `chore(deps)` merges reach production without ever reaching staging. Nothing runs tests after a staging deploy. The existing `deployed` job in `e2e.yml` runs `@smoke` only, and only when started by hand. Before merging the release PR, the developer has no record of whether the code about to ship passed on staging.
4. **Real Google Drive is never exercised.** Every Drive test is mocked. If Google changes the Drive API contract, or the app's OAuth client configuration breaks, no test notices. A real-Google test that gives the browser the real token is dangerous: the app's Unlink button revokes the refresh token at Google (`src/hooks/useDriveConnection.ts:24`), and Playwright traces record request bodies, so one run could destroy the token or leak it into a CI artifact on a public repository.
5. **The real installed app is never exercised.** The `brave-mobile-pwa` project imitates an installed app on desktop. The phone check on 2026-11-28 proved that Playwright can attach to the PWA installed from Brave on Android over ADB and drive it. But that same connection exposes the production install holding the developer's real data, and the existing helper `installHarness(context)` writes settings into every page of a browser context, so reusing today's helpers on the phone could change production data.
6. **On-demand tests would leak into every run.** `playwright test` runs every project in the config. Listing Google or phone projects in `projects` unconditionally would make every PR run fail for lack of a token or a phone.

## Goals

1. **Catalog.** `playwright test --list --project chromium-mobile --project chromium-desktop` prints the feature list. Every new or reworded test title reads `user can …` or `user can't …`, with the area given by the file name.
2. **Release-note catalog.** Every entry in `src/content/releaseNotes.ts` is listed in the catalog in exactly one way:
   - a `release-note` annotation on a test that proves it;
   - a `test.fixme` placeholder carrying that annotation;
   - an entry in `tests/e2e/untested-release-notes.ts` with a reason it cannot be tested.

   A unit test fails when a release-note id is missing from all three. It checks that a note is listed, not that its test passes.

3. **Evidence.** Every failed test keeps a trace. `E2E_SHOTS=1` records a screenshot for every test and `E2E_VIDEO=1` a video. The HTML report is produced locally as well as in CI.
4. **Smaller suite, same coverage.** Delete `storage-persistence.spec.ts` and the "service worker registers" test; both are proven by other tests. The 15 filter journeys stay: `src/lib/transactionFilters.test.ts` covers only amount parsing, date-preset ranges and chip labels, not the matching rules the journeys check.
5. **Staging check.** Every push to `main` except release-please's release commit is built on a GitHub runner without any Netlify credential, then deployed to staging with the Netlify CLI at `https://stage--gamma-expense-tracker.netlify.app`. The workflow runs the full suite on both engines against the URL that the deploy command returns, and posts a commit status named `e2e/staging` on that commit: `success`, `failure`, `error` "staging deploy failed", or `error` "superseded by a newer commit".
6. **Release gate.** `update-release.yml` moves the `release` branch (which Netlify deploys to production) only if `e2e/staging` is `success` on the release commit's parent. Otherwise it fails with "staging tests did not pass for <sha>; production not updated".
7. **Real Google, locally.** One journey runs against real Google Drive with the test account: connect, set the passphrase, back up, download the file through the Drive API, import it in a fresh browser context, see the marker transaction, unlink. It runs only on the developer's machine, from `.env`. The real refresh token never enters the browser, a trace, a video or a report.
8. **Phone layout first, on both engines.** Every PR runs the whole suite at phone size twice: on Chromium with the Pixel 5 profile (`chromium-mobile`, the engine behind Android Chrome and Brave) and on WebKit with the iPhone 14 profile (`webkit-mobile`, the engine behind iOS Safari). The two engines run as parallel CI jobs. Tests tagged `@desktop` (sidebar navigation, layout above 1024 px, wide tables) run only at 1280×720 on Chromium in `chromium-desktop`, never at phone size and never on WebKit.
9. **Phone.** `bun run test:e2e:device` runs the installed-app journey (launch, add an expense with the floating button, see it in the list) against the staging PWA installed from Brave on the Android phone. It acts only on the page whose origin is exactly `https://stage--gamma-expense-tracker.netlify.app`, whatever `E2E_ENV` or `E2E_BASE_URL` say, and its harness writes nothing on any other origin.
10. **On-demand isolation.** A plain `bun run test:e2e`, and every CI run, never load the `google-real` or `device` projects.
11. **Rule for future work.** `AGENTS.md` requires that any change needing a release note also adds or updates a journey test carrying that note's annotation.

## Non-Goals

- **Rewriting existing specs into area files in one pass.** Area moves, title rewording, role/label locators and removal of storage assertions happen when a file is next touched. This design names the target areas (Technical Plan section 2); it does not schedule the moves.
- **One storage-aware test module.** See Future Improvements; `tests/support/db.ts` stays.
- **Pixel-by-pixel screenshot comparison.** The UI is expected to change in a rebuild.
- **Running the phone project in CI** or on a self-hosted runner.
- **Automating Google's sign-in and consent screens.** Checked by hand before releases with a second, personal Google account.
- **Starting the phone PWA from ADB.** A person opens it before a run.
- **iOS or Safari installed-app testing.** The `webkit-mobile-pwa` project tests Apple's engine in a normal tab only.
- **A required status check on the release PR.** The developer checks `e2e/staging` on the release PR's base commit by hand; the release gate (Goal 6) enforces it when the release is promoted.
- **Real Google in CI.** The `google-real` journey runs only locally.
- **Sharding.** See Future Improvements.
- **Restore from Google Drive as an app feature, and the token-refresh credential bug.** See Future Improvements.
- **Running anything against production on the phone.**

## Open Questions

- **CI timing of the `webkit` job.** Measured only on the developer's Mac. Resolved by the first PR 3 run.
- **The `deploy_url` field name** in `netlify deploy --json` output. Resolved by PR 4's first run, which prints the JSON keys.

## Critical User Journeys (CUJs)

The users here are the developer and the CI system.

### CUJ 1: A dependency bump PR is checked before merge

- **Given**: Dependabot opens a PR that changes `package.json` and `bun.lock`.
- **When**: PR Checks runs.
- **Then**: the `changes` job outputs `isCodeChanged=true`. Two jobs start in parallel. The `chromium` job runs the full suite in `chromium-mobile`, the `@desktop` set in `chromium-desktop`, and the Brave installed-app journey. The `webkit` job runs the full suite in `webkit-mobile` and the WebKit journey in a normal tab. Neither `google-real` nor `device` loads. Each job uploads its own HTML report, and a failure keeps a trace.

### CUJ 2: A merge to `main` is tested on staging

- **Given**: a `refactor:` commit lands on `main`.
- **When**: `update-staging.yml` runs.
- **Then**: it posts `e2e/staging: pending` on the commit, builds the app without any Netlify credential, and deploys `dist/` with `netlify deploy --no-build --alias stage --json`. It then runs the full suite on both engines against the deploy URL the command returned, and sets `e2e/staging` to `success` or `failure`. If the deploy itself fails, the status is `error` "staging deploy failed"; if a newer push cancels the run, it is `error` "superseded by a newer commit". The whole deploy is visible in the Actions log.

### CUJ 3: A release reaches production only if its code passed on staging

- **Given**: the release-please PR is open, and its base commit is the latest `main` commit.
- **When**: the developer checks `e2e/staging` on that base commit, then merges the release PR. release-please tags the release commit, and the tag push starts `update-release.yml`.
- **Then**: `update-release.yml` reads `e2e/staging` on the release commit's parent. If it is `success`, it moves `release` to the tag and Netlify deploys production. If not (still `pending`, or `failure`, or `error`), the job fails with "staging tests did not pass for <sha>; production not updated", and production stays on the previous release; the tag and GitHub release already exist. Once staging is green, `gh run rerun <run-id>` promotes it.

### CUJ 4: The real Google journey runs without exposing the account

- **Given**: `.env` holds `E2E_GOOGLE_REFRESH_TOKEN` for the test account, next to the `VITE_GOOGLE_CLOUD_DRIVE_OAUTH2_CLIENT_ID` and `_SECRET` the local build already uses.
- **When**: the developer runs `bun run test:e2e:google`.
- **Then**: the journey connects Drive, backs up, downloads the backup from real Drive, imports it into a fresh browser context with the passphrase, and finds the marker transaction. The browser only ever receives `rt-fake` as its refresh token. Unlink sends `rt-fake` to a local stub, so the stored token survives. If the stored token is revoked, the run fails at once with "stored refresh token revoked or expired: create a new one".

### CUJ 5: The developer runs the installed-app journey on the phone

- **Given**: the staging PWA is installed from Brave on the phone and open, the phone is unlocked and connected by USB.
- **When**: the developer runs `bun run test:e2e:device`.
- **Then**: the run attaches to the staging page, clears that origin's IndexedDB and localStorage, runs the installed-app journey with real touch input, and attaches a screenshot to the HTML report. The production PWA's data is unchanged. If the staging PWA is not open, the run stops before the test with "Open the ExTrack PWA installed from https://stage--gamma-expense-tracker.netlify.app on the phone, then rerun." The `adb` port forward is removed when the run ends.

### CUJ 6: A new release note cannot go unlisted

- **Given**: a PR adds a release note with id `1.11.0-recurring-expenses` and no annotated test, placeholder or untested entry.
- **When**: `vp test` runs in PR Checks.
- **Then**: `src/content/releaseNotes.test.ts` fails, naming the id that is not listed.

## Technical Plan (Architecture)

### 1. Evidence and reports

`playwright.config.ts` changes three `use` settings and the reporter:

| Setting            | Today               | New                                               |
| :----------------- | :------------------ | :------------------------------------------------ |
| `trace`            | `on-first-retry`    | `retain-on-failure`                               |
| `screenshot`       | `only-on-failure`   | `on` when `E2E_SHOTS=1`, else `only-on-failure`   |
| `video`            | `retain-on-failure` | `on` when `E2E_VIDEO=1`, else `retain-on-failure` |
| `reporter` (local) | `list`              | `list` plus `html` with `open: "never"`           |

The CI reporter is unchanged. The `playwright-report/` folder is already gitignored.

### 2. Release-note catalog

Three pieces link `src/content/releaseNotes.ts` to tests:

- **Annotation on a passing test**: `test("user can …", { annotation: { type: "release-note", description: "<id>" } }, …)`. A test may carry several.
- **Placeholder**: `test.fixme("user can …", { annotation: { type: "release-note", description: "<id>" } }, async () => {})` in the spec file that owns the area. It shows in `--list` as skipped.
- **Untested list**: `tests/e2e/untested-release-notes.ts` exports `UNTESTED_RELEASE_NOTES: { id: string; reason: string }[]`. Playwright never loads it, because it doesn't end in `.spec.ts`.

`src/content/releaseNotes.test.ts` (Vitest, runs in `vp test`) reads every `tests/e2e/*.spec.ts` file as text, collects ids from `type: "release-note", description: "<id>"`, imports `UNTESTED_RELEASE_NOTES`, and asserts three things:

1. every release-note id is in exactly one of: annotated tests (including `fixme`), the untested list;
2. no annotation names an id that isn't in `releaseNotes.ts`;
3. no id is both annotated and in the untested list.

The check reads text instead of running Playwright's `--list`, so it needs no browser and runs in under a second. It checks that each note is listed, not that its test passes. Its blind spots: an annotation inside a comment, on a `test.skip`, or in a spec that only runs on demand (`drive-backup-real.spec.ts`) still counts; an annotation in a shape the regular expression doesn't match is invisible and shows as a missing id.

**Rule for future changes (Goal 11).** `AGENTS.md`, next to the release-note rule, requires every new release note to be listed in one of the three ways above. The unit test enforces it on every PR.

**Journeys and areas.** A journey is one user goal, from opening the app to a result the user can see. Its title reads `user can …` or `user can't …`, makes sense without its `describe` block, and names no test data, file path, test ID or storage key. The area comes from the file name. When a spec is next touched, its tests move into their area file:

| Area file                     | Today's specs                                                                  |
| :---------------------------- | :----------------------------------------------------------------------------- |
| `home.spec.ts`                | `home`, `boot`                                                                 |
| `capture.spec.ts`             | `expense-crud`, `bulk-add`, `receipt-photo`                                    |
| `history.spec.ts`             | `transactions`, `transaction-filters`                                          |
| `categories-and-tags.spec.ts` | `categories`, `tags`                                                           |
| `insights.spec.ts`            | `analysis`                                                                     |
| `data-and-backup.spec.ts`     | `data-management`, `csv-import`, `backup-reminder`, `drive-oauth`, `data-loss` |
| `install-and-update.spec.ts`  | `pwa`, `sw-update`, `whats-new`                                                |
| `settings.spec.ts`            | `settings`                                                                     |
| `deployed-site.spec.ts`       | `security-headers` (runs only on deployed sites)                               |

Specs tied to one project keep their own files, because each project selects its spec by file name and each needs its own launcher: `pwa-standalone-brave.spec.ts`, `pwa-webkit-mobile.spec.ts`, `pwa-device.spec.ts` and `drive-backup-real.spec.ts`. They belong to the install-and-update and data-and-backup areas in the catalog. A test that moves keeps its tags and annotations. When a moved file leaves the lint exemption list in `vite.config.ts`, the new area file is not added in its place: its storage reads are fixed during the move.

### 3. Projects and tags

The four project-only specs are matched by file name: `PROJECT_SPECS = /(pwa-standalone-brave|pwa-webkit-mobile|pwa-device|drive-backup-real)\.spec\.ts/`. Three tags remain, and none is a prefix of another: `@smoke` (the manual deployed check), `@desktop` (sidebar layout only) and `@webkit-skip` (a Playwright WebKit driver limitation, each with a comment naming it).

| Project             | Device                | Selection                                                           | Workers          | Present when                 |
| :------------------ | :-------------------- | :------------------------------------------------------------------ | :--------------- | :--------------------------- |
| `chromium-mobile`   | Pixel 5               | `testIgnore: PROJECT_SPECS`, `grepInvert: /@desktop/`               | 4 in CI          | always                       |
| `webkit-mobile`     | iPhone 14             | `testIgnore: PROJECT_SPECS`, `grepInvert: /@desktop\|@webkit-skip/` | 4 in CI          | always                       |
| `chromium-desktop`  | Desktop Chrome        | `testIgnore: PROJECT_SPECS`, `grep: /@desktop/`                     | 4 in CI          | always                       |
| `brave-mobile-pwa`  | Brave `--app`         | `testMatch: /pwa-standalone-brave\.spec\.ts/`                       | default          | always (skips without Brave) |
| `webkit-mobile-pwa` | iPhone 14, normal tab | `testMatch: /pwa-webkit-mobile\.spec\.ts/`                          | default          | always                       |
| `google-real`       | Pixel 5               | `testMatch: /drive-backup-real\.spec\.ts/`                          | 1 (`workers: 1`) | `E2E_GOOGLE_REAL=1`          |
| `device`            | the phone             | `testMatch: /pwa-device\.spec\.ts/`                                 | 1 (`workers: 1`) | `E2E_DEVICE=1`               |

- The on-demand projects are appended with a spread: `...(process.env.E2E_GOOGLE_REAL ? [googleRealProject] : [])`. Without the variable, Playwright doesn't know the project exists, so `playwright test` can't run it.
- Scripts: `test:e2e:google` is `E2E_GOOGLE_REAL=1 playwright test --project google-real`; `test:e2e:device` is given in §7.
- `E2E_ENV=staging` in the device script stops the config's `webServer` from building the app locally.
- **Moving to phone size.** Today's `chromium-desktop` becomes `chromium-mobile` with `devices["Pixel 5"]`, and a new `webkit-mobile` project uses `devices["iPhone 14"]`. Tests that only make sense on the sidebar layout get `@desktop`. For example, "sidebar Add Expense navigates to /add and no FAB exists" (`home.spec.ts:37`) becomes `@desktop`, and a new phone-size journey covers the floating Add button.
- **Measured on 2026-11-28:** locally on the developer's Mac, 4 workers, the 128 tests outside the installed-app specs, with a throwaway config. Not measured in CI.

  | Profile           | Passed | Failed | Skipped | Wall time |
  | :---------------- | -----: | -----: | ------: | --------: |
  | Chromium, Pixel 5 |    125 |      2 |       1 |      53 s |
  | WebKit, iPhone 14 |    114 |     13 |       1 |      53 s |

  Every failure is resolved in PR 3 before the new projects are switched on. Causes and files are in the Detailed Implementation Plan, items 12–17: two app bugs (a bar covering the date picker in Add many on phones; the browser's own form validation hiding "Pick a time" on WebKit), one test-harness bug (`gotoApp` never waits), one test image tuned to Chromium, and two Playwright WebKit driver limitations.

- **`@webkit-skip`** exists only for Playwright WebKit driver limitations, each with a comment naming the limitation. It is not a way to hide app bugs.
- **Engine matrix in CI.** `e2e.yml`'s `local` job becomes a matrix of two jobs with `fail-fast: false`, so one engine's failure doesn't cancel the other:

  | Job        | Projects                                                  | Browsers installed | Brave |
  | :--------- | :-------------------------------------------------------- | :----------------- | :---- |
  | `chromium` | `chromium-mobile`, `chromium-desktop`, `brave-mobile-pwa` | `chromium`         | yes   |
  | `webkit`   | `webkit-mobile`, `webkit-mobile-pwa`                      | `webkit`           | no    |
  - `.github/actions/e2e-setup` gains two inputs, `browsers` and `isBraveNeeded`, so each job installs only its own engine. Today every run installs Brave, Chromium and WebKit.
  - Each job runs its own build through the config's `webServer`. The jobs run in parallel, so wall time matches today's single build; no `dist/` hand-off between jobs.
  - Each job uploads its report as `playwright-report-local-<job>`. The two reports are not merged into one, which avoids a blob reporter, an artifact hand-off and a third job.
  - This splits by engine, not by test count. If one engine's job later passes about 3 minutes of test time, that job gets `--shard` on top.

### 4. Staging run

```text
push to main (not "chore(main): release …")
        │
update-staging.yml   (job environment: staging)
  ├─ deploy
  │    1. post e2e/staging: pending
  │    2. bun run build        VITE_* from the GitHub "staging" environment; no Netlify credential in this step
  │    3. netlify deploy --no-build --dir dist --alias stage --json
  │                            NETLIFY_AUTH_TOKEN and NETLIFY_SITE_ID in this step's env only
  │       → job output deploy_url
  ├─ e2e: uses e2e.yml (environment: staging, base_url: <deploy_url>), needs deploy
  │          └─ staging-suite: matrix chromium | webkit, same projects as PRs, E2E_BASE_URL=<base_url>
  └─ report (needs deploy + e2e, always)
         deploy failed     → error   "staging deploy failed"
         anything cancelled → error   "superseded by a newer commit"
         tests failed       → failure
         all passed         → success        (all on <github.sha>, target_url = this run)

update-release.yml   (on tag v*)
  └─ gate: e2e/staging on <tag commit>^ must be success → then git push -f origin release
```

- **Deploy from GitHub, not from a branch push.** Today `update-staging.yml` force-pushes `main` to the `staging` branch, and Netlify builds that branch on its own schedule; GitHub never learns when it finishes (Netlify posts commit statuses only for pull-request deploys).
- **Build without the token.** `netlify deploy --build` would run every build-time dependency in the same process tree as a token that can also deploy production. So the build is its own step with only the `VITE_*` values. The deploy step runs `npx -y netlify-cli@27.20.1 deploy --no-build --dir dist --alias stage --json`, which uploads `dist/` and applies `netlify.toml` headers and `public/_redirects`.
- **Build values live in GitHub.** A GitHub Environment named `staging` holds the variables `VITE_ENV` (`staging`), `VITE_GOOGLE_CLOUD_DRIVE_OAUTH2_CLIENT_ID` and `VITE_POSTHOG_KEY`, and the secret `VITE_GOOGLE_CLOUD_DRIVE_OAUTH2_CLIENT_SECRET`. All four end up in the public bundle; the secret is stored as a secret only to keep it out of logs. The whole staging build and deploy is then readable in GitHub, and leaving Netlify means replacing one step.
- **Test the deploy's own URL.** The deploy step reads `deploy_url` from the `--json` output and passes it to `e2e.yml` as input `base_url`, which becomes `E2E_BASE_URL` (already read by `tests/support/env.ts:14`). The tests never depend on the shared `stage--` alias, so a later deploy can't re-point the site in the middle of a run. [INFERENCE: field name `deploy_url`; PR 4's first run prints the JSON keys to confirm it.]
- **Why a new alias.** The CLI docs say not to reuse a deployed branch's name as an alias, so the address for people and the phone moves from `staging--…` to `stage--gamma-expense-tracker.netlify.app`.
- **Trigger.** `update-staging.yml` replaces its `feat`/`fix` condition with `github.event_name == 'workflow_dispatch' || !startsWith(github.event.head_commit.message, 'chore(main): release')`. It gains `concurrency: { group: update-staging-${{ github.ref }}, cancel-in-progress: true }`, so a manual branch run never cancels a `main` run. Its permissions drop from `contents: write` to `contents: read`, because it no longer pushes.
- **The `e2e/staging` status is posted only by `update-staging.yml`.** The `deploy` job posts `pending`; a `report` job in `update-staging.yml` (`needs: [deploy, e2e]`, `if: always() && github.event_name == 'push'`) posts the final state from `needs.deploy.result` and `needs.e2e.result` with `gh api repos/${{ github.repository }}/statuses/${{ github.sha }}`. Both jobs have `permissions: { contents: read, statuses: write }` and `GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}`. Because no job inside `e2e.yml` posts a status, `e2e.yml` never asks for `statuses: write`, and `pr-checks.yml`'s call to it needs no new permission. Manual dispatches (`github.event_name == 'workflow_dispatch'`) post nothing, so a branch run can't mark a `main` commit.
- **A cancelled run is marked, not left `pending`.** When a newer push cancels a run, `report` still runs (`always()`) and posts `error` "superseded by a newer commit", so no commit stays `pending` and a superseded commit can't pass the release gate.
- **Release gate.** In `update-release.yml`, before `git push -f origin release`, a step reads `gh api repos/${{ github.repository }}/commits/$(git rev-parse "tags/$TAG^")/status --jq '[.statuses[] | select(.context == "e2e/staging")][0].state'`. Anything but `success` fails the job with "staging tests did not pass for <sha>; production not updated". The workflow adds `statuses: read` to its permissions and `GH_TOKEN`. The release commit's parent is the last `main` commit, which staging deployed and tested. If the release PR was merged before that run finished, the gate fails; `gh run rerun <run-id>` after staging turns green promotes the release.
- **Why a reusable workflow.** The deploy and the tests are one sequence, so `update-staging.yml` calls `e2e.yml` as a job (`uses: ./.github/workflows/e2e.yml`, `needs: deploy`). Manual staging runs still dispatch `e2e.yml` directly and test the `stage--` alias.
- **Production deploy unchanged.** `update-release.yml` still points the `release` branch at the release tag, and Netlify deploys that, now behind the gate. Moving production to the same build-then-deploy steps is future work.
- **Secrets.** `NETLIFY_AUTH_TOKEN` and `NETLIFY_SITE_ID` were added as repository secrets on 2026-11-30. No Google secret is used in CI (§5).
- **`e2e.yml` inputs.** It gains an optional `base_url` input. The `local` job becomes the engine matrix (section 3). Today's `deployed` job becomes `production` (still `--grep @smoke`, still manual). The `staging-suite` job runs when `environment == 'staging'`, with the same engine matrix as `local`.
- **Staging URL in tests.** `tests/support/env.ts` changes `staging` to `https://stage--gamma-expense-tracker.netlify.app`; `STAGING_ORIGIN` in `tests/support/device.ts` uses the same literal.
- **Full suite on staging.** Tests that can't run against a deployed site keep their `test.skip(isDeployed, …)` or `test.skip(!isDeployed, …)`. Any test that fails only on staging is found and fixed in PR 4 itself, by dispatching `update-staging.yml` on the PR 4 branch before it merges.

### 5. Real Google

```text
 browser (app under test)                 test process (Node)                      Google
 ────────────────────────                 ───────────────────                      ──────
 Connect → accounts.google.com/auth ──▶  route: 302 → /oauth/callback?code=e2e
 POST oauth2/token (authorization_code) ▶ route: check code_verifier + redirect_uri;
                                          getAccessToken() ─────────────────────▶ POST token
                                                                                   (refresh_token grant,
                                          ◀── { access_token, expires_in } ──────  stored token)
 ◀── { access_token, refresh_token: "rt-fake", expires_in }
 POST oauth2/token (refresh_token=rt-fake) ▶ route: same getAccessToken()
 GET userinfo, Drive files, upload ──────────────────────────────────────────────▶ real (not routed)
 Unlink → POST oauth2/revoke ───────────▶ route: assert token=rt-fake; 200
                                          Drive helper (Node): download newest
                                          backup ─────────────────────────────────▶ real Drive API
```

- **Runs only on the developer's machine** (`bun run test:e2e:google`). No CI job, no CI secrets.
- **`tests/support/real-google.ts`** holds all of it:
  - Reads three keys from `.env` with Node 24's `util.parseEnv(readFileSync(".env", "utf8"))`: `E2E_GOOGLE_REFRESH_TOKEN`, and the `VITE_GOOGLE_CLOUD_DRIVE_OAUTH2_CLIENT_ID` and `_SECRET` the local build already uses. `process.env` is left untouched, so other `.env` values (such as `NETLIFY_AUTH_TOKEN`) never reach test processes. Because Node uses the same client as the local build, the refresh token minted on `localhost` always matches it.
  - `getAccessToken()`: exchanges the stored refresh token at `https://oauth2.googleapis.com/token`, caches the result until 60 seconds before expiry, and on `invalid_grant` throws "stored refresh token revoked or expired: create a new one". It never logs a token.
  - `installRealGoogle(page)`: the three routes above. The `/token` route answers both grants with the same shape. It asserts the app's code-exchange request carries `code_verifier` and `redirect_uri = <origin>/oauth/callback`, so the app's half of the protocol is still checked.
  - `downloadNewestBackup()`: Node `fetch` calls to the Drive API with the access token. The scope is `drive.file`, and Node uses the same OAuth client as the app, so it sees exactly the files the app created.
- **The journey** lives in `tests/e2e/drive-backup-real.spec.ts` (selected by the `google-real` project by file name), annotated with `1.5.0-drive-backup`:
  1. connect through the Settings → Data screen;
  2. set the passphrase;
  3. add a marker expense with a unique description (`Drive e2e <run id>`);
  4. back up to Google Drive;
  5. `downloadNewestBackup()`;
  6. open a second browser context at Pixel 5 size with the same harness, import the file, type the passphrase, merge;
  7. find the marker on `/transactions`;
  8. unlink in the first context.
- **No cleanup step.** Nothing in the test deletes Drive files. The run-unique marker makes a stale file fail loudly, and same-day backups overwrite each other, so the test account grows by about one file a day. With no delete helper, a wrong token in `.env` can't delete anyone's real backups.
- **Why the fresh context matters.** The first context has the passphrase stored, so import there decrypts automatically. The fresh context proves the file restores with only the passphrase, which is what a user on a new phone has.
- **Traces.** The project keeps `retain-on-failure`. A trace can contain the short-lived access token in Drive request headers; it stays on the developer's machine and expires within an hour.
- **No redirect registration needed.** Google never sees the app's redirect URI, because the auth page and code exchange are both intercepted. Node's refresh call doesn't use a redirect URI.
- **OAuth client check on every staging deploy.** The existing `@smoke` test "auth URL construction" in `tests/e2e/drive-oauth.spec.ts` gains an assertion that the `client_id` parameter is not empty. It runs in the staging suite, so a staging build without a client ID fails `e2e/staging` without any Google secret in CI.

### 6. Deletions

- `tests/e2e/storage-persistence.spec.ts`: `seedExpenses` already reloads (`tests/support/db.ts:95`) and `sw-update.spec.ts:39` checks data survives.
- "service worker registers" in `tests/e2e/pwa.spec.ts:8-15`: the offline-reload test in the same file needs a working worker.

The 15 filter journeys in `tests/e2e/transaction-filters.spec.ts` stay (Goal 4).

### 7. Phone (`device` project)

**Decided: the phone runs the installed-app journey only.** The rest of the suite covers the phone layout in CI (section 3). The phone proves what emulation can't: real touch, the real Brave installed window on Android, and the real service worker.

- **Attach.** A worker-scoped `devicePage` fixture in `tests/support/device.ts` calls `chromium.connectOverCDP(process.env.E2E_DEVICE_CDP_URL ?? "http://127.0.0.1:9222")`.
- **Pick the page.** Among `browser.contexts().flatMap(c => c.pages())`, the one where `new URL(page.url()).origin === STAGING_ORIGIN`, with `STAGING_ORIGIN = "https://stage--gamma-expense-tracker.netlify.app"` written in `tests/support/device.ts` and read from nowhere else. No match → throw `new Error("Open the ExTrack PWA installed from https://stage--gamma-expense-tracker.netlify.app on the phone, then rerun.")` before the test. No other page is ever touched.
- **Harness only writes on staging.** `installHarness` gains an optional `allowedOrigin` argument. When it is set, the init script returns before writing `localStorage` unless `location.origin === allowedOrigin`. The device fixture calls `installHarness(page, STAGING_ORIGIN)`. Playwright's routes don't see requests a service worker answers, so a route-based navigation guard would not stop a navigation to the production PWA's cached pages; the origin check inside the init script does, because it runs in the page itself.
- **Before the test.** Call CDP `Storage.clearDataForOrigin({ origin: STAGING_ORIGIN, storageTypes: "indexeddb,local_storage" })`, then navigate to `/`. The service worker and its cache stay, so the app is still "installed".
- **Harness level.** Page-level routes and init scripts only, installed once per worker. Never `context.route`, `context.addInitScript` or `context.setOffline`: the context is the owner's real Brave profile.
- **Journey.** `tests/e2e/pwa-device.spec.ts`, selected by the `device` project by file name, calls `runInstalledPwaJourney` from `tests/support/installed-pwa.ts`, the same journey the Brave and WebKit specs run. `E2E_ENV=staging` makes `BASE_URL` the staging URL, which the journey compares against. `InstalledPwaHandle` replaces its `isWebkit` flag with two flags:
  - `isStandaloneExpected`: true for Brave and the phone, false for WebKit;
  - `isOfflineReloadSupported`: true for Brave only, because the offline step calls `context.setOffline`, which is banned on the phone and broken in WebKit.
- **Port forward.** The script opens `adb forward tcp:9222 localabstract:chrome_devtools_remote` and removes it when the run ends (`trap 'adb forward --remove tcp:9222' EXIT`), so no local process can reach the phone's browser afterwards.
- **Evidence.** After the test, the fixture attaches `page.screenshot()` to the report. Playwright's automatic screenshot, video and trace don't apply to a page it didn't create.
- **Teardown.** It never closes the browser, context or page, so the PWA keeps running.
- **Known gap.** A phone-only bug outside this one journey goes unnoticed until it reaches a user.

## Alternatives Considered

Every alternative below was decided by the author, during the brainstorm (see [`concepts_brief.md`](./e2e-journey-catalog-review/concepts_brief.md), "Alternatives Weighed") or while drafting and reviewing this document. Each reason states the deciding trade-off. Groups follow the order of the Technical Plan.

### Evidence and catalog (§1–§2)

#### Alternative 1: Pixel-by-pixel screenshot comparison

- **Pros**: Catches "passes but looks broken" without a person looking.
- **Cons**: Every intended UI change and every rebuild on another stack breaks every baseline. Baselines differ between macOS and the Linux runners.
- **Reason for Rejection**: The UI is expected to change in a rebuild; screenshots are for a person to look at before a release (`E2E_SHOTS=1`), not pass/fail checks.

#### Alternative 2: `CHANGELOG.md` or `releaseNotes.ts` as the feature list, or a separate spec document

- **Pros**: Already written; no test renaming.
- **Cons**: Both list changes over time, not what the app does now. Features later changed or removed keep their old entries. A separate document drifts from the tests.
- **Reason for Rejection**: Test titles are the list, and `release-note` annotations plus `src/content/releaseNotes.test.ts` link each note to a test, so nothing has to be kept in sync by hand.

#### Alternative 3: Seed every test through the app's import screen

- **Pros**: No test code knows the storage layer; a rebuild on SQLite needs no test changes for seeding.
- **Cons**: About 1–2 seconds more per seeded test [INFERENCE]. Import already has its own journeys.
- **Reason for Rejection**: The extra time on every seeded test buys nothing the import journeys don't already check; `tests/support/db.ts` stays, and gathering storage access into one module is future work.

### Projects, layouts and PR runs (§3)

#### Alternative 4: No end-to-end tests on PRs, only on staging

- **Pros**: Faster PRs, fewer CI minutes.
- **Cons**: A broken React or dependency upgrade is found only after it is on `main`.
- **Reason for Rejection**: Catching upgrade breakage before merge is the first goal.

#### Alternative 5: Only `@smoke` on PRs

- **Pros**: Keeps PR time down as the suite grows.
- **Cons**: Lowers protection; the full suite ran in under 2 minutes (author-reported).
- **Reason for Rejection**: The time saved is under 2 minutes per PR. Splitting by engine, then `--shard`, handles growth without dropping tests.

#### Alternative 6: End-to-end tests on release-please PRs

- **Pros**: A green check sits on the PR that ships.
- **Cons**: Those PRs change only `package.json` and `CHANGELOG.md`. The version change is not inert: `package.json`'s version becomes `__APP_VERSION__` (`vite.config.ts:67`), which filters What's New notes in production (`src/lib/whatsNew.ts:36-37`).
- **Reason for Rejection**: A full run would repeat code already tested on its own PR and on staging. The one behavior the version bump changes is covered by the manual production `@smoke` run after a release (Risks & Mitigations).

#### Alternative 7: Keep the suite at desktop size

- **Pros**: No changes; 128 tests already pass.
- **Cons**: PostHog shows 90% of app opens and 11 of 15 returning people on mobile; the suite tests the sidebar layout they never see.
- **Reason for Rejection**: It tests the layout used by about 10% of opens and skips the one used by 90%.

#### Alternative 8: Phone size only, no desktop tests

- **Pros**: Simplest project list.
- **Cons**: About 4 returning desktop people get a layout nothing tests.
- **Reason for Rejection**: A small `@desktop` set covers the sidebar, wide layout and wide tables for a few seconds per PR.

#### Alternative 9: Full suite at both desktop and phone size

- **Pros**: Both layouts fully covered.
- **Cons**: Doubles Chromium test time for a layout with about 10% of opens.
- **Reason for Rejection**: Doubling Chromium time for 10% of opens costs more than the `@desktop` set, which already covers the desktop-only screens.

#### Alternative 10: Full WebKit suite only on staging

- **Pros**: PR time unchanged.
- **Cons**: An iPhone-engine break is found only after merge; iOS Safari is the largest user group (239 of 493 opens).
- **Reason for Rejection**: The largest user group's engine would be checked only after merge; running it in parallel on PRs adds little wall time.

#### Alternative 11: Only the WebKit installed-app journey

- **Pros**: Nothing new to keep green.
- **Cons**: An iPhone-engine break outside one journey reaches the largest user group unnoticed.
- **Reason for Rejection**: One journey leaves every other screen untested on the engine 239 of 493 opens use.

#### Alternative 12: Merge the two engine reports into one

- **Pros**: One report to open.
- **Cons**: A blob reporter, an artifact hand-off and a third job running `playwright merge-reports`.
- **Reason for Rejection**: Three more moving parts to save opening a second artifact.

#### Alternative 13: Select every project's tests by tag

- **Pros**: One selection mechanism.
- **Cons**: Needs `@standalone`, `@webkit`, `@device` and `@google-real` tags, each excluded in every other project's `grepInvert`. `/@webkit/` also matches `@webkit-skip`, so a skipped test would move into the wrong project.
- **Reason for Rejection**: The four project-only specs are separate files already; selecting them by file name needs no tag registry and has no prefix clash.

#### Alternative 14: Exclude on-demand projects with `grepInvert` alone

- **Pros**: No conditional config.
- **Cons**: `playwright test` runs every project in the config, so `google-real` and `device` would run on PRs and fail for lack of a token or a phone.
- **Reason for Rejection**: Both projects are added to the config only when `E2E_GOOGLE_REAL=1` or `E2E_DEVICE=1` is set.

### Staging (§4)

#### Alternative 15: Keep staging deploys to `feat`/`fix` commits, run only `@smoke` there

- **Pros**: No change to `update-staging.yml`; fewer Netlify builds.
- **Cons**: `refactor` and `chore(deps)` merges never reach staging, so a green staging run can belong to an older commit than the one about to ship.
- **Reason for Rejection**: Staging must hold every commit that can ship, so every `main` push except the release commit is deployed and the full suite runs there.

#### Alternative 16: Only `@smoke` on staging

- **Pros**: Reuses the existing `deployed` job; no fix-up of tests that assume a local server.
- **Cons**: The same code already passed the full suite on its PR; the deploy adds headers, redirects, build values and the CDN, which `@smoke` covers.
- **Reason for Rejection**: The full suite also catches a deploy-only break outside the `@smoke` set, for one extra parallel run per merge; tests that fail only on staging are fixed in PR 4 before it merges.

#### Alternative 17: Rely on the `update-staging` run's own job checks instead of an `e2e/staging` status

- **Pros**: No `report` job, no `statuses: write`; the gate reads the run's conclusion with `gh run list --workflow update-staging.yml --commit <sha> --event push`.
- **Cons**: No single line on the commit; deploy failure and test failure are told apart only by job name.
- **Reason for Rejection**: One named status gives one line to check by hand and one value for the release gate; posting it from `update-staging.yml` keeps `statuses: write` out of `e2e.yml`, so `pr-checks.yml` is unaffected.

#### Alternative 18: A required status check on the release PR

- **Pros**: The release can't merge unless staging passed.
- **Cons**: A required check must report on the PR's head commit, which is the release commit, never deployed to staging. The gate must read `e2e/staging` from the head commit's parent. When release-please updates the PR, the staging run for that parent has only just started, so the gate either waits in a polling job (every 30 seconds, up to 20 minutes) or relies on the staging run posting a second status onto the release PR. In both cases the repository ruleset must require `release-gate` on every PR to `main`, so ordinary PRs need a job that passes at once.
- **Reason for Rejection**: It needs a polling job of up to 20 minutes or a cross-workflow status, plus a ruleset and a dummy job on every PR. Gating at promotion time in `update-release.yml` (Goal 6) needs one step and no ruleset.

#### Alternative 19: Wait for Netlify's own deploy of the `staging` branch

- **Pros**: Netlify keeps deploying staging as today; no Netlify secrets in GitHub.
- **Cons**: GitHub never learns when that deploy is live. Netlify posts commit statuses and checks only for pull-request deploys ([Netlify forum, December 2024](https://answers.netlify.com/t/netlify-github-checks-are-not-published-for-direct-commits/131255)), and its outgoing webhook can't send the auth header GitHub's API needs. The only way left is to bake the commit into the build (`/version.json`) and poll the live site every 15 seconds for up to 10 minutes.
- **Reason for Rejection**: Polling for up to 10 minutes is more machinery than deploying from GitHub, which also keeps the whole staging process readable in one place.

#### Alternative 20: CLI deploy with `--alias staging`, keeping the old URL

- **Pros**: No change to `tests/support/env.ts`, the phone's origin check or the installed staging PWA.
- **Cons**: The Netlify CLI docs warn against using a deployed branch's name as an alias; what Netlify serves at that address while the old branch deploy exists is undocumented.
- **Reason for Rejection**: A new alias, `stage`, avoids undocumented behavior for the cost of reinstalling the staging PWA once.

#### Alternative 21: `netlify deploy --build` with variables kept in Netlify

- **Pros**: No variables to copy into GitHub; one command.
- **Cons**: Every build-time dependency runs in the same process tree as a token that can also deploy production.
- **Reason for Rejection**: Building in a step with no token removes that exposure, and the four build values already end up in the public bundle.

#### Alternative 22: `netlify deploy --remote` (build on Netlify)

- **Pros**: No dependency code runs next to the token on the runner; variables stay in Netlify.
- **Cons**: Whether `--remote` honors `--alias` and `--context branch:staging` is undocumented in the saved CLI reference.
- **Reason for Rejection**: It would leave the implementer to test it and choose a fallback; build-then-deploy is fully specified.

### Real Google (§5)

#### Alternative 23: Sign in to Google with the test account's password in the automated browser

- **Pros**: Tests Google's sign-in and consent screens too.
- **Cons**: Google's bot detection blocks or challenges automated sign-in [INFERENCE]; the password would live in test code or secrets used by a browser.
- **Reason for Rejection**: An unreliable sign-in plus a stored password, to test screens the app doesn't own.

#### Alternative 24: A saved, signed-in browser profile

- **Pros**: No password in tests; real consent screen.
- **Cons**: Google may still block the automated browser. `prompt: "consent"` (`src/lib/driveAuth.ts:67`) mints a new refresh token on every connect, which can silently invalidate older ones. It tests Google's screens rather than the app.
- **Reason for Rejection**: Each run would mint a token that can silently invalidate the stored one, and the part it adds (Google's screens) is checked by hand before releases.

#### Alternative 25: Give the browser the real refresh token and let refresh calls reach Google

- **Pros**: The app's real refresh request goes to Google.
- **Cons**: The real token sits in browser storage, in traces and in CI artifacts on a public repository. Only one route stands between Unlink and a real revoke.
- **Reason for Rejection**: The real token would leave Node; the browser only ever sees `rt-fake`, so a missed route can revoke nothing.

#### Alternative 26: Check the uploaded Drive file for a plain-text marker

- **Pros**: No second browser context.
- **Cons**: Backups are encrypted before upload (`createEncryptedBackupFile`, `src/hooks/useBackupAction.ts:29`).
- **Reason for Rejection**: The marker is not visible in an encrypted file; the file is downloaded and imported with the passphrase in a fresh context instead.

#### Alternative 27: A mocking package such as MSW

- **Pros**: Mocks shared with unit tests.
- **Cons**: A new dependency; MSW's browser mode uses a service worker, which clashes with the app's own.
- **Reason for Rejection**: Playwright's `page.route` already does this (`tests/support/mock-drive.ts`) without a dependency or a second service worker.

#### Alternative 28: Drive Brave on the desktop for the Google tests

- **Pros**: Same browser as the developer's phone.
- **Cons**: One more browser to install and keep working for a test about Google's API, not Brave.
- **Reason for Rejection**: The test checks Google's API, which doesn't depend on the browser; Playwright's bundled Chromium needs no install.

#### Alternative 29: Run the real-Google journey in CI after each staging deploy

- **Pros**: Catches a Drive API change without anyone remembering to run it.
- **Cons**: An expired token, a rate limit or a Google outage marks a correct commit red; three CI secrets that must match the staging build; the access token must be masked in public logs.
- **Reason for Rejection**: A Google-side failure would block a correct release. The staging suite's `client_id` check catches the build-side breakage without secrets; the journey runs locally before releases.

#### Alternative 30: Delete the Drive backup folder before each real-Google run

- **Pros**: The test account stays empty.
- **Cons**: A destructive helper; a wrong refresh token in `.env` could delete someone's real backups.
- **Reason for Rejection**: The run-unique marker already makes a stale file fail loudly; the account grows by about one file a day, which costs nothing.

### Phone (§7)

#### Alternative 31: Run phone tests in CI on a self-hosted runner

- **Pros**: Phone checks on every merge.
- **Cons**: The Mac must stay on with the phone plugged in and run jobs from GitHub.
- **Reason for Rejection**: Keeping a Mac on with the phone plugged in, as a GitHub runner, for one journey.

#### Alternative 32: Separate device `test` export with shared journey functions

- **Pros**: Any extracted journey can run on the phone; shared fixtures stay untouched.
- **Cons**: Each journey must be pulled out of its spec into a function; the phone copy can drift.
- **Reason for Rejection**: CI covers the phone layout on both engines, so the phone only needs the installed-app journey.

#### Alternative 33: One shared `test` switched to the phone by a project option

- **Pros**: Tag any test to run it on the phone; one copy of each journey.
- **Cons**: Overrides Playwright's built-in `browser`, `context` and `page` fixtures in the file every spec imports. Mistakes show only when the phone is plugged in.
- **Reason for Rejection**: Same as Alternative 32, plus the risk to the fixture file every spec imports.

#### Alternative 34: Replace the phone project with a manual pre-release step

- **Pros**: No code that touches a browser profile holding production data; PR 6 disappears.
- **Cons**: The one check of the real installed Brave app on Android depends on someone remembering to do it.
- **Reason for Rejection**: The phone is the developer's primary device; the hardened harness (exact-origin page pick, origin-checked init script, port forward removed on exit) keeps it off production.

#### Alternative 35: Guard the phone with a route that aborts off-origin navigations, or check the origin before every destructive helper

- **Pros**: The check sits next to each risky action, or covers every helper at once.
- **Cons**: Playwright's routes don't see requests a service worker answers, so a route can miss a navigation to the production PWA's cached pages. Per-helper checks rely on every new helper remembering to call one.
- **Reason for Rejection**: The harness's only write happens in its init script, which now checks the page's own origin; the fixture touches only the page with the exact staging origin.

---

## Non-Functional Requirements

- **Secrets.** CI uses only `NETLIFY_AUTH_TOKEN` and `NETLIFY_SITE_ID` (repository secrets, added 2026-11-30), present only in the env of the deploy step, never during the build; plus the four staging build values in the GitHub `staging` environment. The Google refresh token lives only in the developer's `.env` (gitignored); only Node-side test code reads it, it never logs it, and the browser sees only `rt-fake` and a short-lived access token.
- **Production data.** Nothing in this design reaches production except the existing manual `@smoke` run and the release gate, which only reads a commit status. On the phone, the harness acts only on the page whose origin is exactly `https://stage--gamma-expense-tracker.netlify.app`, writes `localStorage` only on that origin, and clears storage only for that origin (§7).
- **PR time.** Measured locally only: 53 s per engine for the 128 tests outside the installed-app specs, with 15 failures, on 2026-11-28. Not measured in CI, and `chromium-desktop` and the installed-app projects were not included (Open Questions).
- **Rollback.** Every step is its own PR. Reverting the staging PR restores the branch-push deploy as long as the `staging` branch and its Netlify branch deploy still exist; they are removed only after PR 4's first green run on `main`.

## Risks & Mitigations

| Risk                                                                                                                                      | Mitigation                                                                                                                                                 |
| :---------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The Netlify token can deploy production.                                                                                                  | It sits only in the deploy step's env; the build step has no Netlify credential (§4).                                                                      |
| A release ships code that failed on staging.                                                                                              | `update-release.yml` refuses to move `release` unless `e2e/staging` is `success` on the release commit's parent (§4).                                      |
| The release PR is merged while its staging run is still going.                                                                            | The gate fails; after staging turns green, `gh run rerun <run-id>` promotes the release. The tag and GitHub release exist meanwhile. Accepted.             |
| The release commit changes What's New behavior in production (`__APP_VERSION__`, `src/lib/whatsNew.ts:36-37`), which no staging run sees. | Run the manual production check after each release: `gh workflow run e2e.yml -f environment=production`.                                                   |
| The `webkit` job is slower in CI than on the Mac and decides how long a PR waits.                                                         | Measured on the first PR 3 run; `--shard` that job if it passes about 3 minutes of test time.                                                              |
| A Drive API change breaks backups, and no CI job runs real Google.                                                                        | Run `bun run test:e2e:google` before each release. Accepted.                                                                                               |
| The phone harness touches the production PWA.                                                                                             | Exact-origin page pick, an init script that writes only on the staging origin, origin-scoped storage clearing, and the `adb` forward removed on exit (§7). |
| The release-note check counts commented-out or on-demand annotations.                                                                     | Accepted blind spots, listed in §2.                                                                                                                        |

## Additional Resources

- Brainstorm brief and both review rounds: [`concepts_brief.md`](./e2e-journey-catalog-review/concepts_brief.md). Review reports: [`consolidated_review_report.md`](./e2e-journey-catalog-review/consolidated_review_report.md), [`goldfish_review_report.md`](./e2e-journey-catalog-review/goldfish_review_report.md).
- PostHog, project 549317, last 90 days to 2026-11-28: device and browser breakdown quoted in Alternatives 7–11.
- [Playwright locators](https://playwright.dev/docs/locators), [Playwright best practices](https://playwright.dev/docs/best-practices).
- [Netlify deploy notifications](https://docs.netlify.com/deploy/deploy-notifications/), [Netlify forum: checks only for PR deploys](https://answers.netlify.com/t/netlify-github-checks-are-not-published-for-direct-commits/131255), [Netlify CLI `deploy`](https://cli.netlify.com/commands/deploy/). Saved copies in [`sources/`](./e2e-journey-catalog-review/sources/).

## Future Improvements

- **One storage-aware test module** (`seed()`, readiness wait, presets), so a storage swap such as IndexedDB → SQLite rewrites one file.
- **Replace `gotoApp`'s IndexedDB readiness poll** with an on-screen signal.
- **Restore from Google Drive** as an app feature; release note `1.5.0-drive-backup` already promises it.
- **Token-refresh network errors** delete saved Drive credentials (`src/lib/driveAuth.ts:157-161`); fix in the app.
- **Production built and deployed by the same GitHub steps as staging.**
- **`display_mode` on `app_opened`** in `src/lib/telemetry.ts`, to learn how many users install the PWA.
- **Sharding** an engine job once it passes about 3 minutes of test time.

---

## Detailed Implementation Plan

Seven pull requests, in order. Each PR merges only with the CI matrix green. Paths are relative to the repository root. Test tags and annotations always go in the test's details object: `test("…", { tag: "@desktop", annotation: { type: "release-note", description: "<id>" } }, async …)`; several annotations become an array.

### PR 0: `chore/e2e-pr-filter-lint-guard`

The branch holds these commits; push it, then open the PR:

- e2e tooling: `a14b6e3` (PR filter), `bf080ae` (lint guard), `49137da` (Chrome spec removed, Safari spec renamed to WebKit);
- design: `717c91f` (brief), `b4ed0ce` (this design and its working draft), plus the commit carrying the review reports and these resolutions;
- `a7ae909` (EGM artifact path in `AGENTS.md`);
- receipt-photo fix and backup test and docs: `187b7d4`, `e7c7d44`, `d21ec6b`.

#### 1. `README.md` (Modify)

- **Type / Scope**: Documentation.
- **Proposed Changes**: The Testing section still names the deleted Chrome project. Change the install line to `bunx playwright install --with-deps chromium webkit`, and the `test:e2e` comment to "chromium-desktop + Brave/WebKit installed-PWA journeys".

### PR 1: evidence and deletions

#### 2. `playwright.config.ts` (Modify)

- **Type / Scope**: Test configuration.
- **Proposed Changes**: `use.trace: "retain-on-failure"`; `use.screenshot: process.env.E2E_SHOTS ? "on" : "only-on-failure"`; `use.video: process.env.E2E_VIDEO ? "on" : "retain-on-failure"`; local `reporter: [["list"], ["html", { open: "never" }]]`. CI reporter unchanged.

#### 3. `tests/e2e/storage-persistence.spec.ts` (Delete)

- **Type / Scope**: E2E test.
- **Proposed Changes**: Delete. `seedExpenses` ends with `page.reload()` (`tests/support/db.ts:95`), so every seeded test proves data survives a reload; `sw-update.spec.ts:30-40` proves it across an update.

#### 4. `tests/e2e/pwa.spec.ts` (Modify)

- **Type / Scope**: E2E test.
- **Proposed Changes**: Delete "service worker registers" (lines 8-15). The offline-reload test in the same file calls `navigator.serviceWorker.ready` and reloads under the worker, and the installed-app journey asserts at least one registration.

#### 5. `README.md` (Modify)

- **Type / Scope**: Documentation.
- **Proposed Changes**: Document `E2E_SHOTS=1` and `E2E_VIDEO=1`, and that `playwright-report/` is now written locally (`bunx playwright show-report`).

### PR 2: release-note catalog

#### 6. `tests/e2e/untested-release-notes.ts` (Create)

- **Type / Scope**: Test data (not a spec; Playwright never loads it).
- **Proposed Changes**: `export const UNTESTED_RELEASE_NOTES: readonly { id: string; reason: string }[]` with exactly these five entries:
  - `1.3.1-faster-screens`: "speed, not behavior";
  - `1.5.0-encrypted-backups`: "replaced by 1.10.0-export-plain-only";
  - `1.0.1-ios-home-screen`: "needs a real iPhone";
  - `1.1.0-long-descriptions`: "layout only; checked with E2E_SHOTS=1 before releases";
  - `1.5.1-long-passphrase`: "layout only; checked with E2E_SHOTS=1 before releases".

#### 7. `src/content/releaseNotes.test.ts` (Create)

- **Type / Scope**: Vitest unit test (runs in `vp test`; `vite.config.ts` includes `src/**/*.test.ts`).
- **Proposed Changes**:
  - Imports `describe`, `it` and `expect` from `vite-plus/test` (the lint rule `vite-plus/prefer-vite-plus-imports` is an error), `RELEASE_NOTES` from `./releaseNotes`, and `UNTESTED_RELEASE_NOTES` from `../../tests/e2e/untested-release-notes`. File reading follows `src/lib/backup.test.ts` (`readFileSync`).
  - Lists `join(import.meta.dirname, "../../tests/e2e")` with `readdirSync`, keeps names ending in `.spec.ts`, reads each, and collects ids with `/type:\s*"release-note",\s*description:\s*"([^"]+)"/g`.
  - Three tests, each failing with the offending ids in the message:
    1. every `RELEASE_NOTES` id is annotated or untested;
    2. every annotated or untested id exists in `RELEASE_NOTES`;
    3. no id is both annotated and untested.

#### 8. Existing spec files (Modify): annotations and titles

- **Type / Scope**: E2E tests.
- **Proposed Changes**: Add the annotation to the named test and rename it in the same edit. No other changes to those tests. Rows marked "untested" go only into item 6; rows marked "fixme" only into item 9.

  | Release-note id                 | Status       | Spec                          | Current title                                                            | New title                                                               |
  | :------------------------------ | :----------- | :---------------------------- | :----------------------------------------------------------------------- | :---------------------------------------------------------------------- |
  | `1.10.0-smaller-backups`        | fixme        | `data-management.spec.ts`     | —                                                                        | user can restore a backup made before 1.10.0                            |
  | `1.10.0-photo-limit`            | test         | `receipt-photo.spec.ts`       | Camera-size photo is stored as JPEG within the cap                       | user can attach a camera photo and it is saved small                    |
  | `1.10.0-backup-open-messages`   | test         | `data-management.spec.ts`     | a backup from a newer ExTrack is rejected before any passphrase prompt   | user can't open a backup from a newer ExTrack and is told why first     |
  | `1.10.0-large-backup-restore`   | test         | `data-management.spec.ts`     | a backup over the threshold warns and still restores                     | user can restore a large backup after a warning                         |
  | `1.10.0-export-plain-only`      | test         | `data-management.spec.ts`     | plain JSON export                                                        | user can export their data as a plain JSON file                         |
  | `1.9.1-transactions-back`       | test + fixme | `transaction-filters.spec.ts` | Back from an expense restores the exact filters                          | user can go back from an expense and keep their filters                 |
  | `1.9.1-tag-merge`               | test         | `tags.spec.ts`                | renaming onto an existing tag merges after confirmation                  | user can merge two tags by renaming one onto the other                  |
  | `1.9.1-data-safety`             | test         | `expense-crud.spec.ts`        | clicking the selected day keeps the date                                 | user can't clear an expense date by tapping the selected day            |
  | `1.9.1-stuck-screens`           | test         | `expense-crud.spec.ts`        | a missing expense says so instead of loading forever                     | user can see that a deleted expense no longer exists                    |
  | `1.9.0-transaction-filters`     | test         | `transaction-filters.spec.ts` | AND across facets                                                        | user can combine filters to narrow their transactions                   |
  | `1.9.0-category-tag-drilldown`  | test         | `transaction-filters.spec.ts` | category deep link (new)                                                 | user can tap a category to see only its transactions                    |
  | `1.8.0-whats-new`               | test + fixme | `whats-new.spec.ts`           | an upgrading user sees the dialog once                                   | user can see What's New once after an update                            |
  | `1.7.0-bulk-add`                | test         | `bulk-add.spec.ts`            | two blocks on two dates save in one atomic pass                          | user can add two days of expenses on one screen and save them together  |
  | `1.7.0-csv-import`              | test         | `csv-import.spec.ts`          | MoneyManager fixture imports with mappings intact                        | user can import a CSV from another expense app with its columns matched |
  | `1.5.2-data-loss-guard`         | test         | `data-loss.spec.ts`           | Restore from backup navigates to /settings/data                          | user can go to restore a backup when their data goes missing            |
  | `1.5.1-long-passphrase`         | untested     | —                             | —                                                                        | —                                                                       |
  | `1.5.0-encrypted-backups`       | untested     | —                             | —                                                                        | —                                                                       |
  | `1.5.0-drive-backup`            | test         | `drive-oauth.spec.ts`         | mocked full flow: connect, backup to Drive, unlink                       | user can connect Google Drive, back up to it, and unlink it             |
  | `1.5.0-backup-reminders`        | test + fixme | `backup-reminder.spec.ts`     | banner shows on a fresh profile, dismiss-persists across a fresh page    | user can get a daily backup reminder and dismiss it                     |
  | `1.5.0-security-hardening`      | test         | `security-headers.spec.ts`    | / response carries the documented security headers                       | user can't have the app loaded inside another site                      |
  | `1.4.0-description-suggestions` | fixme        | `expense-crud.spec.ts`        | —                                                                        | user can pick a past description from suggestions                       |
  | `1.4.0-settings-reorg`          | test         | `settings.spec.ts`            | Data Management and About App rows navigate                              | user can open Data Management from Settings                             |
  | `1.3.1-faster-screens`          | untested     | —                             | —                                                                        | —                                                                       |
  | `1.3.0-analysis-redesign`       | test         | `analysis.spec.ts`            | exclude-adhoc toggle changes the total, then stats/legend/charts render  | user can see spending totals and charts on Analysis                     |
  | `1.2.2-consistent-times`        | fixme        | `expense-crud.spec.ts`        | —                                                                        | user can see the same expense time after saving                         |
  | `1.2.1-list-order`              | test         | `home.spec.ts`                | twelveToday shows exactly the 10 most recent items and See All navigates | user can see their latest expenses first on Home                        |
  | `1.2.0-currency-preference`     | test         | `settings.spec.ts`            | currency switching                                                       | user can pick a currency and see it across the app                      |
  | `1.1.0-update-prompt`           | test         | `sw-update.spec.ts`           | Update Now reloads onto the new version and keeps the data               | user can update to a new version and keep their data                    |
  | `1.1.0-long-descriptions`       | untested     | —                             | —                                                                        | —                                                                       |
  | `1.0.3-clearer-messages`        | test         | `expense-crud.spec.ts`        | delete an expense from /transactions via the context menu                | user can delete an expense after confirming and see it was deleted      |
  | `1.0.2-duplicate-save`          | fixme        | `expense-crud.spec.ts`        | —                                                                        | user can't save the same expense twice by tapping Save twice            |
  | `1.0.1-ios-home-screen`         | untested     | —                             | —                                                                        | —                                                                       |
  | `1.0.0-launch`                  | test         | `expense-crud.spec.ts`        | add an expense through the real UI                                       | user can add an expense                                                 |

#### 9. Spec files owning the gaps (Modify): `test.fixme` placeholders

- **Type / Scope**: E2E tests.
- **Proposed Changes**: Add `test.fixme("<title>", { annotation: { type: "release-note", description: "<id>" } }, async () => {})`, exactly these:
  - `tests/e2e/expense-crud.spec.ts`: `1.4.0-description-suggestions` "user can pick a past description from suggestions"; `1.0.2-duplicate-save` "user can't save the same expense twice by tapping Save twice"; `1.2.2-consistent-times` "user can see the same expense time after saving".
  - `tests/e2e/whats-new.spec.ts`: `1.8.0-whats-new` "user can reopen What's New from Settings".
  - `tests/e2e/data-management.spec.ts`: `1.10.0-smaller-backups` "user can restore a backup made before 1.10.0" (to be written with `tests/fixtures/backup-v1.extrack`).
  - `tests/e2e/backup-reminder.spec.ts`: `1.5.0-backup-reminders` "user can get a weekly backup reminder" and "user can get a monthly backup reminder".
  - `tests/e2e/transaction-filters.spec.ts`: `1.9.1-transactions-back` "user can go back from an expense and keep their search".

  Rule for gaps found later: behavior a user can trigger gets a `fixme`; speed, layout-only and hardware-only notes go into item 6.

#### 10. `AGENTS.md` (Modify)

- **Type / Scope**: Agent rules.
- **Proposed Changes**: Under "Release notes", add: "Every entry is also listed in the test catalog: a journey test (or `test.fixme`) carrying `{ type: "release-note", description: "<id>" }`, or an entry in `tests/e2e/untested-release-notes.ts` with a reason. `src/content/releaseNotes.test.ts` enforces this. New or reworded test titles read `user can …` or `user can't …`."

### PR 3: phone size on both engines

Each failure measured on 2026-11-28 is fixed in this PR. Causes were found by reproducing each one locally with traces on 2026-12-02 and confirming each fix in a throwaway copy.

#### 11. `playwright.config.ts` (Modify)

- **Type / Scope**: Test configuration.
- **Proposed Changes**: Replace `projects` with the five always-on projects of the Technical Plan §3 table, with `PROJECT_SPECS` as a constant: `chromium-mobile` (`devices["Pixel 5"]`), `webkit-mobile` (`devices["iPhone 14"]`), `chromium-desktop` (`devices["Desktop Chrome"]`), `brave-mobile-pwa`, `webkit-mobile-pwa`, each with exactly the `testIgnore`/`testMatch`/`grep`/`grepInvert` given there.

#### 12. `tests/support/app.ts` and `tests/e2e/data-loss.spec.ts` (Modify)

- **Type / Scope**: Test support. Fixes 9 WebKit failures (`seedExpenses: no category named …` in `data-management` and `drive-oauth`).
- **Cause**: `gotoApp` never polls. Its `page.waitForFunction` predicate returns a Promise, which Playwright treats as truthy on the first check, so the wait ends at once even when the check resolved `false`. `{ timeout: 15_000 }` is passed in the `arg` position and ignored. WebKit commits the default categories later than Chromium, so `seedExpenses` reads an empty table. Reproduced 28 times in 144 WebKit runs under load; 0 in 144 on Chromium.
- **Proposed Changes**: Export `waitForDefaultCategories(page)` from `tests/support/app.ts`. It runs `expect.poll(() => page.evaluate(<the existing IndexedDB category-count check>), { timeout: 15_000 }).toBe(true)` (`expect` from `@playwright/test`), with `onupgradeneeded` aborting the open so the check never creates an empty database. `gotoApp` calls it after `page.goto`; `tests/e2e/data-loss.spec.ts:48-68` replaces its copy of the same pattern with the helper. Confirmed: 0 seeding failures in 144 stressed WebKit runs.

#### 13. `tests/e2e/home.spec.ts` (Modify)

- **Type / Scope**: E2E tests.
- **Proposed Changes**: Tag "sidebar Add Expense navigates to /add and no FAB exists" `@desktop`. Add an untagged "user can add an expense from the floating button" (button labeled "Add expense" visible; tap opens `/add`), which runs in `chromium-mobile` and `webkit-mobile`. Add a `@desktop` "user can reach every section from the sidebar" (Home, Categories, Analysis, Settings).

#### 14. `src/components/bulk-add/BulkFooter.tsx` (Modify)

- **Type / Scope**: App fix. Fixes the Chromium Pixel 5 timeout in "user can add two days of expenses on one screen and save them together".
- **Cause**: the sticky "Save all" bar is `z-60` (line 34), above every portalled overlay (`z-50`, `src/components/ui/popover.tsx:20`). On a Pixel 5-sized screen the second day's date popover opens under it, and Playwright reports the bar intercepting the tap on "Yesterday". Real users on that screen size can't tap it either.
- **Proposed Changes**: Change `z-60` to `z-40`, the bottom navigation's level (`src/index.css:216`). Release note in item 20, annotated on this test. Confirmed: 8 of 8 passes on both engines; `bulk-add.spec.ts` 22 of 22.

#### 15. `src/components/expenses/ExpenseFormFields.tsx` and `tests/e2e/expense-crud.spec.ts` (Modify)

- **Type / Scope**: App fix. Fixes "a cleared time is rejected" on WebKit.
- **Cause**: the expense `<form>` (line 46) has no `noValidate`. In WebKit, a cleared `type="time"` input makes the browser's own validation block the submit, so react-hook-form never runs and the app's "Pick a time" message never appears.
- **Proposed Changes**: Add `noValidate` to that `<form>`; nothing relies on native validation. Rename the test to "user can't save an expense without a time" and annotate it with the item 20 note. Confirmed passing on both engines.

#### 16. `tests/e2e/pwa.spec.ts` and `tests/e2e/drive-oauth.spec.ts` (Modify)

- **Type / Scope**: E2E tests; Playwright WebKit driver limitations.
- **Proposed Changes**:
  - Tag "offline reload still renders the shell via the Workbox precache" `@webkit-skip`, with the comment "Playwright WebKit: reload while offline throws 'WebKit encountered an internal error' (see tests/support/installed-pwa.ts)".
  - Tag "user can connect Google Drive, back up to it, and unlink it" `@webkit-skip`, with the comment "Playwright WebKit drops Blob parts from intercepted postData, so the upload can't be captured". Cause: `mock-drive.ts:75-81` reads `postData()`, which WebKit returns with empty Blob parts.

#### 17. `tests/e2e/receipt-photo.spec.ts` (Modify)

- **Type / Scope**: E2E test.
- **Cause**: "Photo that fits only at the floor is stored at 1200 px" draws colour noise sized for Chromium's JPEG encoder. WebKit's files are about 1.9 times larger, so all three resize steps go over the cap and the app correctly rejects the photo.
- **Proposed Changes**: Add a `"gray-noise"` kind to `drawImage` (copy the R channel into G and B). Use `drawImage(page, "gray-noise", 3000, 1800, "image/png")` in this test and replace its "Measured" comment with: Chromium 714K / 585K / 319K, WebKit 1,123K / 886K / 489K; only the 1200 px step fits the 524,288-byte cap on both engines. Keep colour `"noise"` in "Photo over the cap at the floor is rejected". The 1200 px step is the last of the three resize steps in `src/lib/receiptPhoto.ts`. Confirmed: 24 of 24 passes on both engines.

#### 18. `.github/actions/e2e-setup/action.yml` (Modify)

- **Type / Scope**: CI composite action.
- **Proposed Changes**: Inputs `browsers` (default `chromium webkit`) and `isBraveNeeded` (default `"true"`). The Brave step runs only when `inputs.isBraveNeeded == 'true'`; the install step runs `vp exec playwright install --with-deps ${{ inputs.browsers }}`.

#### 19. `.github/workflows/e2e.yml` (Modify)

- **Type / Scope**: CI workflow.
- **Proposed Changes**: The `local` job gets `strategy: { fail-fast: false, matrix: { include: [ { engine: chromium, projects: "--project chromium-mobile --project chromium-desktop --project brave-mobile-pwa", browsers: chromium, isBraveNeeded: "true" }, { engine: webkit, projects: "--project webkit-mobile --project webkit-mobile-pwa", browsers: webkit, isBraveNeeded: "false" } ] } }`. It passes `browsers` and `isBraveNeeded` to `e2e-setup`, runs `vp exec playwright test ${{ matrix.projects }}`, and uploads `playwright-report-local-${{ matrix.engine }}`.

#### 20. `src/content/releaseNotes.ts` (Modify)

- **Type / Scope**: Release notes (required by `AGENTS.md` for the two app fixes).
- **Proposed Changes**: Add, after the existing `1.10.0` entries, two entries with `version: "1.10.0"`, `type: "fixed"` and the authoring date:
  - `1.10.0-add-many-small-phones`: title "Date picker works in Add many on small phones"; body "On smaller phones the Save all bar no longer covers the date picker when you add expenses for several days."
  - `1.10.0-missing-time-message`: title "Clear message when an expense has no time"; body "If you clear an expense's time, ExTrack now asks you to pick one instead of the Save button doing nothing."

  Items 14 and 15 annotate their tests with these ids, so the item 7 check passes.

#### 21. `README.md` (Modify)

- **Type / Scope**: Documentation.
- **Proposed Changes**: The project table from Technical Plan §3, and when `@desktop` and `@webkit-skip` are allowed.

### PR 4: staging deploy from GitHub, status and release gate

**Manual step before PR 4 merges:** create the GitHub Environment `staging` (Settings → Environments) with variables `VITE_ENV=staging`, `VITE_GOOGLE_CLOUD_DRIVE_OAUTH2_CLIENT_ID`, `VITE_POSTHOG_KEY`, and the secret `VITE_GOOGLE_CLOUD_DRIVE_OAUTH2_CLIENT_SECRET`, copying the values Netlify holds for the `staging` branch.

#### 22. `.github/workflows/update-staging.yml` (Modify)

- **Type / Scope**: CI workflow.
- **Proposed Changes**:
  - Trigger condition `github.event_name == 'workflow_dispatch' || !startsWith(github.event.head_commit.message, 'chore(main): release')`; `concurrency: { group: update-staging-${{ github.ref }}, cancel-in-progress: true }`; workflow `permissions: { contents: read }`; delete the "workaround" header comment.
  - Job `deploy` (`environment: staging`, `permissions: { contents: read, statuses: write }`, output `deploy_url`):
    1. checkout; `voidzero-dev/setup-vp` as in `pr-checks.yml`;
    2. if `github.event_name == 'push'`: post `e2e/staging` = `pending`, description "deploying", with `gh api repos/${{ github.repository }}/statuses/${{ github.sha }} -f state=pending -f context=e2e/staging -f description=deploying -f target_url=${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}` and `env: { GH_TOKEN: ${{ secrets.GITHUB_TOKEN }} }`;
    3. `bun run build`, with `env` set from `vars.VITE_ENV`, `vars.VITE_GOOGLE_CLOUD_DRIVE_OAUTH2_CLIENT_ID`, `vars.VITE_POSTHOG_KEY` and `secrets.VITE_GOOGLE_CLOUD_DRIVE_OAUTH2_CLIENT_SECRET`, and no Netlify variable;
    4. `npx -y netlify-cli@27.20.1 deploy --no-build --dir dist --alias stage --json --message "$GITHUB_SHA" > deploy.json`, with `env: { NETLIFY_AUTH_TOKEN: ${{ secrets.NETLIFY_AUTH_TOKEN }}, NETLIFY_SITE_ID: ${{ secrets.NETLIFY_SITE_ID }} }` on this step only; then `jq 'keys' deploy.json` (prints the field names for the first run) and `echo "deploy_url=$(jq -r .deploy_url deploy.json)" >> "$GITHUB_OUTPUT"`.
  - Job `e2e`: `needs: deploy`, `uses: ./.github/workflows/e2e.yml`, `with: { environment: staging, base_url: ${{ needs.deploy.outputs.deploy_url }} }`.
  - Job `report`: `needs: [deploy, e2e]`, `if: always() && github.event_name == 'push'`, `runs-on: ubuntu-slim`, `permissions: { statuses: write }`, `env: { GH_TOKEN: ${{ secrets.GITHUB_TOKEN }} }`. One step computes `state` and `description`, then posts them with the same `gh api` call as step 2:
    - `needs.deploy.result == 'cancelled' || needs.e2e.result == 'cancelled'` → `error`, "superseded by a newer commit";
    - `needs.deploy.result != 'success'` → `error`, "staging deploy failed";
    - `needs.e2e.result != 'success'` → `failure`, "staging tests failed";
    - otherwise → `success`, "staging tests passed".

#### 23. `.github/workflows/e2e.yml` (Modify)

- **Type / Scope**: CI workflow.
- **Proposed Changes**: Input `base_url` (string, optional) for both `workflow_dispatch` and `workflow_call`. Split today's `deployed` job into `production` (`if: inputs.environment == 'production'`, unchanged `--grep @smoke`) and `staging-suite` (`if: inputs.environment == 'staging'`, same engine matrix and `e2e-setup` inputs as `local`, `E2E_ENV=staging`, `E2E_BASE_URL: ${{ inputs.base_url }}`, runs the same projects as `local`, uploads `playwright-report-staging-${{ matrix.engine }}`). No job in `e2e.yml` posts a status or asks for `statuses: write`.

#### 24. `.github/workflows/update-release.yml` (Modify)

- **Type / Scope**: CI workflow (release gate).
- **Proposed Changes**: Add `statuses: read` to `permissions`. In `deploy_releases`, before "Point release branch at tag", add a step with `env: { GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}, TAG: ${{ github.ref_name }} }` that runs `PARENT=$(git rev-parse "tags/$TAG^")`, then `STATE=$(gh api "repos/${{ github.repository }}/commits/$PARENT/status" --jq '[.statuses[] | select(.context == "e2e/staging")][0].state // "missing"')`; if `STATE` is not `success`, it prints `::error::staging tests did not pass for $PARENT (e2e/staging: $STATE); production not updated` and exits 1. Replace the header comment with one that names the gate.

#### 25. `tests/support/env.ts` (Modify)

- **Type / Scope**: Test support.
- **Proposed Changes**: `staging: "https://stage--gamma-expense-tracker.netlify.app"`.

#### 26. `tests/e2e/drive-oauth.spec.ts` (Modify)

- **Type / Scope**: E2E test.
- **Proposed Changes**: In the `@smoke` test "auth URL construction", add `expect(url.searchParams.get("client_id")).toBeTruthy()`, so a staging build without an OAuth client ID fails `e2e/staging`.

#### 27. Specs that fail against staging (Modify)

- **Type / Scope**: E2E tests.
- **Proposed Changes**: Before PR 4 merges, run `gh workflow run update-staging.yml --ref <pr4-branch>` (manual dispatch posts no status). Each test that fails there gets either a fix (if it depends on the local preview server by accident) or `test.skip(isDeployed, "<reason>")` (if it needs mocks that only make sense locally), the pattern `drive-oauth.spec.ts:51` uses, in PR 4 itself. Listed in the PR description.

#### 28. `README.md` (Modify)

- **Type / Scope**: Documentation.
- **Proposed Changes**: Replace "Testing a branch on staging" (it describes the force-push) with `gh workflow run update-staging.yml --ref <branch>`, which builds and deploys that branch and runs the suite without posting a status. State the new staging URL, the GitHub `staging` environment and its four values, the four `e2e/staging` states, the release gate and how to rerun it (`gh run rerun <run-id>`), and the production check after each release.

**Manual steps after PR 4 is green on its first `main` run, in this order:** turn off Netlify branch deploys for `staging`; `git push origin --delete staging`; reinstall the staging PWA on the phone from `https://stage--gamma-expense-tracker.netlify.app`.

### PR 5: real Google (local only)

**Manual step before running it:** create the refresh token as described in item 33 and add `E2E_GOOGLE_REFRESH_TOKEN` to `.env`.

#### 29. `tests/support/real-google.ts` (Create)

- **Type / Scope**: Test support (Node).
- **Proposed Changes**: Reads `E2E_GOOGLE_REFRESH_TOKEN`, `VITE_GOOGLE_CLOUD_DRIVE_OAUTH2_CLIENT_ID` and `VITE_GOOGLE_CLOUD_DRIVE_OAUTH2_CLIENT_SECRET` from `util.parseEnv(readFileSync(".env", "utf8"))` (Node 24, no dependency), taking only those three keys and leaving `process.env` untouched. A missing key throws "set <KEY> in .env". Exports `getAccessToken(): Promise<string>`, `installRealGoogle(page: Page): Promise<void>` and `downloadNewestBackup(): Promise<Buffer>`, behaving as in Technical Plan §5. No logging of any token. No delete helper.

#### 30. `tests/e2e/drive-backup-real.spec.ts` (Create)

- **Type / Scope**: E2E test, annotation `1.5.0-drive-backup`, selected by the `google-real` project by file name.
- **Proposed Changes**: "user can back up to Google Drive and restore the file on a new device", the eight steps in Technical Plan §5. Uses `tests/support/fixtures.ts`'s `test`; the second context is created with `browser.newContext({ ...devices["Pixel 5"] })` plus `installHarness`.

#### 31. `playwright.config.ts` (Modify)

- **Type / Scope**: Test configuration.
- **Proposed Changes**: Append the `google-real` project from the Technical Plan §3 table (`devices["Pixel 5"]`, `testMatch: /drive-backup-real\.spec\.ts/`, `workers: 1`) only when `E2E_GOOGLE_REAL` is set. No `.env` loading in the config.

#### 32. `package.json` (Modify)

- **Type / Scope**: Scripts.
- **Proposed Changes**: `"test:e2e:google": "E2E_GOOGLE_REAL=1 playwright test --project google-real"`.

#### 33. `README.md` (Modify)

- **Type / Scope**: Documentation.
- **Proposed Changes**: How to create the refresh token without new tooling: run `bun run dev`, connect Drive with the test account on `http://localhost:3000`, copy `refreshToken` from DevTools → Application → IndexedDB → `expense-tracker-drive` → `credentials` → `creds`, then clear that site's data (never click Unlink, which revokes the token). Put it in `.env` as `E2E_GOOGLE_REFRESH_TOKEN`. Run `bun run test:e2e:google` before each release. Note the manual pre-release check of Google's consent screen and a real revoke with a second, personal account.

### PR 6: phone

#### 34. `tests/support/app.ts` (Modify)

- **Type / Scope**: Test support.
- **Proposed Changes**: `installHarness(target, allowedOrigin?: string)`. The init script receives `allowedOrigin` as its argument and returns before any `localStorage` write when `allowedOrigin` is set and `location.origin !== allowedOrigin`. Existing callers pass nothing and behave as today.

#### 35. `tests/support/device.ts` (Create)

- **Type / Scope**: Test support.
- **Proposed Changes**: `export const STAGING_ORIGIN = "https://stage--gamma-expense-tracker.netlify.app"`. Exports `test` (extended from `@playwright/test`) and `expect`. A worker-scoped `devicePage` fixture:
  1. `chromium.connectOverCDP(process.env.E2E_DEVICE_CDP_URL ?? "http://127.0.0.1:9222")`;
  2. picks the page from `browser.contexts().flatMap(c => c.pages())` where `new URL(page.url()).origin === STAGING_ORIGIN`, or throws `new Error("Open the ExTrack PWA installed from https://stage--gamma-expense-tracker.netlify.app on the phone, then rerun.")`;
  3. `installHarness(page, STAGING_ORIGIN)` once;
  4. before each test (test-scoped auto fixture): CDP `Storage.clearDataForOrigin({ origin: STAGING_ORIGIN, storageTypes: "indexeddb,local_storage" })`, then `page.goto(STAGING_ORIGIN + "/")`;
  5. after each test: `testInfo.attach("screenshot", { body: await page.screenshot(), contentType: "image/png" })`;
  6. never closes the browser, context or page.

#### 36. `tests/e2e/pwa-device.spec.ts` (Create)

- **Type / Scope**: E2E test, selected by the `device` project by file name.
- **Proposed Changes**: "user can add an expense in the installed app on the phone": calls `runInstalledPwaJourney({ context: devicePage.context(), page: devicePage, isStandaloneExpected: true, isOfflineReloadSupported: false })`.

#### 37. `tests/support/installed-pwa.ts` and `tests/e2e/pwa-webkit-mobile.spec.ts` (Modify)

- **Type / Scope**: Test support.
- **Proposed Changes**: Replace `isWebkit` with `isStandaloneExpected` (guards the standalone check) and `isOfflineReloadSupported` (guards the offline step) in `InstalledPwaHandle` and `runInstalledPwaJourney`. `launchChromiumInstalledPwa` returns both `true`; `launchWebkitInstalledPwa` returns both `false`. Update the comments that name `isWebkit` (`installed-pwa.ts:29, 55, 119-120`; `pwa-webkit-mobile.spec.ts:8`).

#### 38. `playwright.config.ts` (Modify)

- **Type / Scope**: Test configuration.
- **Proposed Changes**: Append the `device` project from the Technical Plan §3 table (`testMatch: /pwa-device\.spec\.ts/`, `workers: 1`) only when `E2E_DEVICE` is set.

#### 39. `package.json` (Modify)

- **Type / Scope**: Scripts.
- **Proposed Changes**: `"test:e2e:device": "sh -c 'adb forward tcp:9222 localabstract:chrome_devtools_remote && trap \"adb forward --remove tcp:9222\" EXIT && E2E_ENV=staging E2E_DEVICE=1 playwright test --project device'"`. `sh -c` is used because `trap` needs a POSIX shell.

#### 40. `README.md` (Modify)

- **Type / Scope**: Documentation.
- **Proposed Changes**: Phone runbook: `adb` installed (`brew install android-platform-tools`), USB debugging on, "File transfer" USB mode (MIDI mode hides ADB), staging PWA installed from Brave and open, phone unlocked, then `bun run test:e2e:device`.

### Verification Plan

- **Compilation/Build**: `bun run build` on every PR.
- **Unit Tests**: `bun run test` (Vitest). From PR 2, `src/content/releaseNotes.test.ts` must pass; check it fails when one annotation is removed (local, not committed).
- **Static Analysis & Linting**: `bun run check` and `bun run lint` on every PR; the e2e storage guard stays green and its exemption list in `vite.config.ts` only shrinks.
- **E2E, every PR**: the `chromium` and `webkit` matrix jobs green. PR 1: a deliberately failing local test leaves a trace in `playwright-report/`. PR 3: `playwright test --list` per project shows `@desktop` tests only under `chromium-desktop`, `@webkit-skip` tests under `chromium-mobile` but not `webkit-mobile`, and each project-only spec only under its project; `git diff | grep -n "@webkit-skip"` shows a reason comment on the line above each tag. PR 4: PR Checks still passes with no new permission in `pr-checks.yml`.
- **E2E, staging (PR 4)**: the dispatch on the PR 4 branch deploys, runs the full suite against the deploy URL and posts no status. After merge, the first `main` run passes `security-headers.spec.ts` and the `client_id` check against the deploy URL, and `e2e/staging` shows `success` on the commit with a link to the run. Two pushes in quick succession leave the first commit at `error` "superseded by a newer commit".
- **Release gate (PR 4)**: on the next release, `update-release.yml` logs the `e2e/staging` state it read for the parent commit; with a failing or missing status it stops before `git push`, and `release` stays where it was.
- **Real Google (PR 5)**: `bun run test:e2e:google` passes locally twice in a row (the stored token survives Unlink).
- **Phone (PR 6)**: `bun run test:e2e:device` passes with the staging PWA open, and `adb forward --list` is empty afterwards. With only the production PWA open, it stops with the "Open the ExTrack PWA installed from …" message; the expense count on the production app's Home screen is the same before and after.
- **Coverage requirement**: every release-note id annotated, `fixme`, or listed as untested (enforced by item 7). No percentage target.

---

_Drafted with EGM_
