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
- run the installed-app journey on demand against the ExTrack PWA installed from Brave on the developer's Android phone, pinned to the staging origin (§7).

**Already built, not re-planned here.** Branch `chore/e2e-pr-filter-lint-guard` already contains:

- the PR filter (`.github/workflows/pr-checks.yml`, a `changes` job): end-to-end runs on every PR except release-please PRs and PRs that change only docs or non-E2E CI files;
- the lint guard (`vite.config.ts`): specs in `tests/e2e/**` may not use `indexedDB`, `localStorage`, `sessionStorage` or import `readExpenses`; 12 existing specs are exempt, and that list may only shrink;
- removal of the Chrome standalone spec, and the Safari spec renamed to `pwa-webkit-mobile.spec.ts` (project `webkit-mobile-pwa`).

The brainstorm brief, with both review rounds, is [`concepts_brief.md`](./e2e-journey-catalog-review/concepts_brief.md).

### Terms

- **`vp`**: the Vite+ command-line tool (`vite-plus`) that runs the build, Vitest, oxlint and the formatter. `bun run test` calls `vp test`; `bun run lint` calls `vp lint`.
- **`pr-checks.yml` and `e2e.yml`**: `pr-checks.yml` runs on every PR and calls `e2e.yml` as a reusable workflow with `environment: local`. `e2e.yml` accepts `local`, `staging` or `production`.
- **`E2E_ENV` and `E2E_BASE_URL`**: `tests/support/env.ts` maps `E2E_ENV` to a URL (`local` → `http://localhost:4173`, which also starts a local preview server; `staging` → the staging URL; `production` → `https://extrack.madhukm.com`). `E2E_BASE_URL` overrides that URL; after item 25, only when it is not empty. `isDeployed` is true for any `E2E_ENV` other than `local`.
- **`installHarness`** (`tests/support/app.ts`): accepts a page or a browser context. It answers the analytics proxy (`/xtk/*`, which `public/_redirects` forwards to PostHog) and Google Fonts with empty responses, and adds an init script that presets theme (dark), currency (INR) and the backup reminder (never) in `localStorage`.
- **`tests/support/fixtures.ts`**: exports the `test` every spec imports. Its `page` fixture calls `installHarness(page)`, and an automatic fixture fails a test that logs an unexpected console error.
- **`gotoApp`** (`tests/support/app.ts`): navigates, then waits until IndexedDB holds the default categories.
- **`seedExpenses`** (`tests/support/db.ts`): writes expense rows straight into IndexedDB, then reloads the page.
- **Installed-app journey**: `runInstalledPwaJourney` in `tests/support/installed-pwa.ts`. It checks the app runs standalone (where the browser can), adds an expense with the floating Add button, sees it in the list, checks a service worker is registered, and, on Brave only, reloads offline. Three specs run it: Brave in an `--app` window (`brave-mobile-pwa`), WebKit in a normal tab (`webkit-mobile-pwa`; Playwright's WebKit has no installed-app mode), and the phone (`device`). Each launcher returns an `InstalledPwaHandle`: the context, the page, and flags saying which steps apply.
- **`e2e/staging`**: a commit status (a named result GitHub shows on a commit) that this design posts for each staging run (§4).
- **Production check**: `gh workflow run e2e.yml -f environment=production`, the existing manual run of the `@smoke` tests against production.
- **Drive backup folder**: the app uploads backups to a Drive folder named `ExTrack Backups`.
- **EGM**: the design-review workflow that produced this document; `AGENTS.md` ("EGM artifacts") says where its files go.

## The Problem

**What exists today.** 23 Playwright spec files (130 tests) and 4 Vitest unit-test files. The full suite runs on PRs in under 2 minutes (author-reported; not measured for this design). Tests fake Google with `page.route` (`tests/support/mock-drive.ts`). Three projects run: `chromium-desktop`, `brave-mobile-pwa`, `webkit-mobile-pwa`. 128 of the 130 tests run in `chromium-desktop` at 1280×720. That is above the app's 1024 px mobile breakpoint (`src/hooks/use-mobile.tsx`), so they test the sidebar layout. Only the Brave and WebKit runs of the installed-app journey see the phone layout (floating Add button, bottom navigation).

**What is wrong with it.**

1. **Nobody can tell which features are covered.** Test titles describe code and test data ("fixes TagTab.tsx:17", "mixed5 tag usage counts"), not user behavior. Nothing links the 33 entries in `src/content/releaseNotes.ts` to tests. The brainstorm audit found at least five shipped features with no test, for example duplicate-save protection (`1.0.2-duplicate-save`) and weekly and monthly backup reminders (`1.5.0-backup-reminders`).
2. **Failures leave little to inspect.** `trace` is `on-first-retry`, and local runs have 0 retries, so a local failure never records a trace. The HTML report is produced only in CI. There is no switch for screenshots or video when the developer wants to look at a passing run before a release.
3. **The deployed site is never tested automatically.** `update-staging.yml` deploys staging only for commits whose message starts with `feat` or `fix`, so `refactor` and `chore(deps)` merges reach production without ever reaching staging. Nothing runs tests after a staging deploy. The existing `deployed` job in `e2e.yml` runs `@smoke` only, and only when started by hand. Before merging the release PR, the developer has no record of whether the code about to ship passed on staging.
4. **Real Google Drive is never exercised.** Every Drive test is mocked. If Google changes the Drive API contract, or the app's OAuth client configuration breaks, no test notices. A real-Google test that gives the browser the real token is dangerous: the app's Unlink button revokes the refresh token at Google (`src/hooks/useDriveConnection.ts:24`), and Playwright traces record request bodies, so one run could destroy the token or leak it into a CI artifact on a public repository.
5. **The real installed app is never exercised.** The `brave-mobile-pwa` project imitates an installed app on desktop. The phone check on 2026-11-28 proved that Playwright can attach to the PWA installed from Brave on Android over ADB (Android Debug Bridge, the USB debugging link) and drive it. But that same connection exposes the production install holding the developer's real data, and the existing helper `installHarness(context)` writes settings into every page of a browser context, so reusing today's helpers on the phone could change production data.
6. **On-demand tests would leak into every run.** `playwright test` runs every project in the config. Listing Google or phone projects in `projects` unconditionally would make every PR run fail for lack of a token or a phone.

## Goals

1. **Catalog.** `playwright test --list --project chromium-mobile --project chromium-desktop` prints the feature list. Every new or reworded test title reads `user can …` or `user can't …`, with the area given by the file name. After PR 6 the list is partial: the item 8 titles and every new test read this way, and the other titles change when their file is next touched (Non-Goals).
2. **Release-note catalog.** Every entry in `src/content/releaseNotes.ts` is either annotated or untested, never both:
   - **annotated**: a `release-note` annotation on a test that proves it, or on a `test.fixme` placeholder for a journey not yet written (a note can have both);
   - **untested**: an entry in `tests/e2e/untested-release-notes.ts` with a reason it cannot or need not be tested.

   A unit test fails when an id is neither, or when an annotation or untested entry names an id that isn't in `releaseNotes.ts`. It checks that a note is listed, not that its test passes.

3. **Evidence.** Every failed test keeps a trace. `E2E_SHOTS=1` records a screenshot for every test and `E2E_VIDEO=1` a video. The HTML report is produced locally as well as in CI.
4. **Smaller suite, same coverage.** Delete `storage-persistence.spec.ts` and the "service worker registers" test; both are proven by other tests. The 15 filter journeys stay: `src/lib/transactionFilters.test.ts` covers only amount parsing, date-preset ranges and chip labels, not the matching rules the journeys check.
5. **Staging check.** Every push to `main` except release-please's release commit is built on a GitHub runner without any Netlify credential, then deployed to staging with the Netlify CLI under the alias `https://stage--gamma-expense-tracker.netlify.app`. The workflow runs the same projects as a PR, on both engines, against that deploy's own URL, and posts a commit status named `e2e/staging` on that commit: `success`, `failure`, `error` "staging deploy failed", or `error` "run cancelled".
6. **Release gate.** `update-release.yml` moves the `release` branch (which Netlify deploys to production) only if `e2e/staging` is `success` on the release commit's parent. Otherwise it fails with "staging tests did not pass for <sha>; production not updated".
7. **Real Google, locally.** One journey runs against real Google Drive with the test account: connect, set the passphrase, back up, download the file through the Drive API, import it in a fresh browser context, see the marker transaction, unlink. It runs only on the developer's machine, from `.env`. The real refresh token never enters the browser, a trace, a video or a report.
8. **Phone layout first, on both engines.** Every PR runs every test not tagged `@desktop` at phone size twice: on Chromium with the Pixel 5 profile (`chromium-mobile`, the engine behind Android Chrome and Brave) and on WebKit with the iPhone 14 profile (`webkit-mobile`, the engine behind iOS Safari). The two engines run as parallel CI jobs. Tests tagged `@desktop` (defined in §3) run only in `chromium-desktop`.
9. **Phone.** `bun run test:e2e:device` runs the installed-app journey against the staging PWA installed from Brave on the Android phone. It picks the page whose origin is exactly `https://stage--gamma-expense-tracker.netlify.app`, whatever `E2E_ENV` or `E2E_BASE_URL` say, and its harness writes nothing on any other origin. The journey's own URL checks still use `BASE_URL`, so a stray `E2E_BASE_URL` makes the run fail; it never makes it act on another page.
10. **On-demand isolation.** A plain `bun run test:e2e`, and every CI run, never load the `google-real` or `device` projects.
11. **Rule for future work.** `AGENTS.md` requires that any change needing a release note also adds or updates a journey test carrying that note's annotation.

## Non-Goals

- **Rewriting existing specs into area files in one pass.** Area moves, title rewording, role/label locators and removal of storage assertions happen when a file is next touched. This design names the target areas (§2); it does not schedule the moves.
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

- **CI time of each engine job.** PR time was measured only on the developer's Mac, without `chromium-desktop` and the installed-app projects. Resolved by the first PR 3 run.
- **The per-deploy URL.** Is `https://<deploy_id>--gamma-expense-tracker.netlify.app` served as expected: the deploy just made, with `netlify.toml` headers and `public/_redirects` applied? Resolved by PR 4's branch dispatch (item 27). If `deploy_id` is missing from the CLI's JSON output, the deploy step fails (item 22).

## Critical User Journeys (CUJs)

The users here are the developer and the CI system.

### CUJ 1: A dependency bump PR is checked before merge

- **Given**: Dependabot opens a PR that changes `package.json` and `bun.lock`.
- **When**: PR Checks runs.
- **Then**: the `changes` job outputs `isCodeChanged=true` (the PR is not from release-please and changes more than docs or non-E2E CI files). Two jobs start in parallel. The `chromium` job runs every test not tagged `@desktop` in `chromium-mobile`, the `@desktop` set in `chromium-desktop`, and the Brave installed-app journey. The `webkit` job runs `webkit-mobile` and the WebKit installed-app journey in a normal tab. Neither `google-real` nor `device` loads. Each job uploads its own HTML report, and a failure keeps a trace.

### CUJ 2: A merge to `main` is tested on staging

- **Given**: a `refactor:` commit lands on `main`.
- **When**: `update-staging.yml` runs.
- **Then**: it builds the app without any Netlify credential and deploys `dist/` under the `stage` alias. It runs the same projects as a PR, on both engines, against that deploy's own URL, then sets `e2e/staging` to `success` or `failure`. If the deploy itself fails, the status is `error` "staging deploy failed"; if the run is cancelled, it is `error` "run cancelled". The whole deploy is visible in the Actions log.

### CUJ 3: A release reaches production only if its code passed on staging

- **Given**: the release-please PR is open, its base commit is the latest `main` commit, and that commit's staging run has finished.
- **When**: the developer checks `e2e/staging` on that base commit, then merges the release PR. release-please tags the release commit, and the tag push starts `update-release.yml`.
- **Then**: `update-release.yml` reads `e2e/staging` on the release commit's parent. If it is `success`, it moves `release` to the tag and Netlify deploys production. If not (no status yet, `failure` or `error`), the job fails with "staging tests did not pass for <sha>; production not updated", and production stays on the previous release; the tag and GitHub release already exist. Recovery: rerun the parent's `update-staging` run if it did not end with `success`; once `e2e/staging` is `success`, `gh run rerun <run-id>` on the failed `update-release.yml` run promotes the release.

### CUJ 4: The real Google journey runs without exposing the account

- **Given**: `.env` holds `E2E_GOOGLE_REFRESH_TOKEN` for the test account, next to the `VITE_GOOGLE_CLOUD_DRIVE_OAUTH2_CLIENT_ID` and `_SECRET` the local build already uses.
- **When**: the developer runs `bun run test:e2e:google`.
- **Then**: the journey connects Drive, backs up, downloads the backup from real Drive, imports it into a fresh browser context with the passphrase, and finds the marker transaction. The browser only ever receives `rt-fake` as its refresh token. Unlink sends `rt-fake` to a local stub, so the stored token survives. If the stored token is revoked, the run fails at once with "stored refresh token revoked or expired: create a new one".

### CUJ 5: The developer runs the installed-app journey on the phone

- **Given**: the staging PWA is installed from Brave on the phone and open, the phone is unlocked and connected by USB.
- **When**: the developer runs `bun run test:e2e:device`.
- **Then**: the run attaches to the staging page, clears that origin's IndexedDB and localStorage, runs the installed-app journey, and attaches a screenshot to the HTML report. Playwright clicks instead of tapping, because a browser attached over CDP (the Chrome DevTools Protocol) has no touch emulation. The production PWA's data is unchanged. If the staging PWA is not open, the run stops before the test with "Open the ExTrack PWA installed from https://stage--gamma-expense-tracker.netlify.app on the phone, then rerun." The `adb` port forward is removed when the run ends.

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

`src/content/releaseNotes.test.ts` (Vitest, runs in `vp test`) reads every `tests/e2e/*.spec.ts` file as text, collects ids from `type: "release-note", description: "<id>"`, imports `UNTESTED_RELEASE_NOTES`, and asserts Goal 2's two rules:

1. every release-note id is annotated (by a test or a `fixme`) or untested, and none is both;
2. no annotation or untested entry names an id that isn't in `releaseNotes.ts`.

The check reads text instead of running Playwright's `--list`, so it needs no browser. It checks that each note is listed, not that its test passes. Its blind spots: an annotation inside a comment, on a `test.skip`, or in a spec that only runs on demand (`drive-backup-real.spec.ts`) still counts; an annotation in a shape the regular expression doesn't match is invisible and shows as a missing id.

**Rule for future changes (Goal 11).** `AGENTS.md`, next to the release-note rule, requires every new release note to be annotated or untested (Goal 2). The unit test enforces it on every PR.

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

The four project-only specs are matched by file name: `PROJECT_SPECS = /(pwa-standalone-brave|pwa-webkit-mobile|pwa-device|drive-backup-real)\.spec\.ts/`. Two tags remain, and neither is a prefix of the other: `@smoke` (the manual deployed check) and `@desktop`. **`@desktop`** marks a test that needs the sidebar layout above 1024 px: sidebar navigation, wide layouts and wide tables. Those tests run only in `chromium-desktop` at 1280×720; every other test runs at phone size in `chromium-mobile` and `webkit-mobile`.

| Project             | Device                | Selection                                             | Workers          | Present when                 |
| :------------------ | :-------------------- | :---------------------------------------------------- | :--------------- | :--------------------------- |
| `chromium-mobile`   | Pixel 5               | `testIgnore: PROJECT_SPECS`, `grepInvert: /@desktop/` | 4 in CI          | always                       |
| `webkit-mobile`     | iPhone 14             | `testIgnore: PROJECT_SPECS`, `grepInvert: /@desktop/` | 4 in CI          | always                       |
| `chromium-desktop`  | Desktop Chrome        | `testIgnore: PROJECT_SPECS`, `grep: /@desktop/`       | 4 in CI          | always                       |
| `brave-mobile-pwa`  | Brave `--app`         | `testMatch: /pwa-standalone-brave\.spec\.ts/`         | default          | always (skips without Brave) |
| `webkit-mobile-pwa` | iPhone 14, normal tab | `testMatch: /pwa-webkit-mobile\.spec\.ts/`            | default          | always                       |
| `google-real`       | Pixel 5               | `testMatch: /drive-backup-real\.spec\.ts/`            | 1 (`workers: 1`) | `E2E_GOOGLE_REAL=1`          |
| `device`            | the phone             | `testMatch: /pwa-device\.spec\.ts/`                   | 1 (`workers: 1`) | `E2E_DEVICE=1`               |

- The on-demand projects are appended with a spread: `...(process.env.E2E_GOOGLE_REAL ? [googleRealProject] : [])`. Without the variable, Playwright doesn't know the project exists, so `playwright test` can't run it.
- Scripts: `test:e2e:google` is `E2E_GOOGLE_REAL=1 playwright test --project google-real`; `test:e2e:device` is in item 39.
- `E2E_ENV=staging` in the device script stops the config's `webServer` from building the app locally.
- **Moving to phone size.** Today's `chromium-desktop` becomes `chromium-mobile` with `devices["Pixel 5"]`, and a new `webkit-mobile` project uses `devices["iPhone 14"]`. Tests that only make sense on the sidebar layout get `@desktop`. For example, "sidebar Add Expense navigates to /add and no FAB exists" (`home.spec.ts:37`) becomes `@desktop`, and a new phone-size journey covers the floating Add button.
- **Measured on 2026-11-28.** Locally on the developer's Mac, 4 workers, one run of the 128 tests outside the installed-app specs, with a throwaway config. Not measured in CI.

  | Profile           | Passed | Failed | Skipped | Wall time |
  | :---------------- | -----: | -----: | ------: | --------: |
  | Chromium, Pixel 5 |    125 |      2 |       1 |      53 s |
  | WebKit, iPhone 14 |    114 |     13 |       1 |      53 s |

  Every failure is fixed in PR 3 before the new projects are switched on:

  | Chromium | WebKit | Cause                                                                  | Fixed by |
  | -------: | -----: | :--------------------------------------------------------------------- | :------- |
  |        — |      9 | test harness: `gotoApp` never waits, so seeding finds no categories    | item 12  |
  |        1 |      1 | the sidebar-only test now runs at phone size                           | item 13  |
  |        1 |      — | app bug: the Save all bar covers the date picker in Add many on phones | item 14  |
  |        — |      1 | app bug: the browser's own form validation hides "Pick a time"         | item 15  |
  |        — |      1 | Playwright WebKit driver limitation: reload while offline              | item 16  |
  |        — |      1 | test image tuned to Chromium's JPEG encoder                            | item 17  |

- **WebKit-only skips.** Two tests hit Playwright WebKit driver limitations (item 16). Each calls `test.skip(browserName === "webkit", "Playwright WebKit: …")`, so the reason shows in the report. This is never used to hide an app bug.
- **Engine matrix in CI.** `e2e.yml`'s `local` job becomes a matrix of two jobs with `fail-fast: false`, so one engine's failure doesn't cancel the other:

  | Job        | Projects                                                  | Browsers installed | Brave |
  | :--------- | :-------------------------------------------------------- | :----------------- | :---- |
  | `chromium` | `chromium-mobile`, `chromium-desktop`, `brave-mobile-pwa` | `chromium`         | yes   |
  | `webkit`   | `webkit-mobile`, `webkit-mobile-pwa`                      | `webkit`           | no    |
  - `.github/actions/e2e-setup` gains two inputs, `browsers` and `isBraveNeeded`, so each job installs only its own engine. Today every run installs Brave, Chromium and WebKit.
  - Each job runs its own build through the config's `webServer`. The jobs run in parallel, so wall time is expected to stay close to today's single build (not yet measured in CI); no `dist/` hand-off between jobs.
  - Each job uploads its report as `playwright-report-local-<job>`. The two reports are not merged into one, which avoids a blob reporter, an artifact hand-off and a third job.
  - This splits by engine, not by test count. If one engine's job later exceeds about 3 minutes of test time, that job gets `--shard` on top.

### 4. Staging run

```text
push to main (not "chore(main): release …")
        │
update-staging.yml   (no concurrency group)
  ├─ deploy   (GitHub Environment "staging": build values only)
  │    1. build              VITE_* values; no Netlify credential
  │    2. netlify deploy --no-build --alias stage
  │                          Netlify token and site id in this step only
  │       → base_url = https://<deploy_id>--gamma-expense-tracker.netlify.app
  ├─ e2e: calls e2e.yml (input environment=staging, base_url), needs deploy
  │          └─ local job: matrix chromium | webkit, same projects as PRs, E2E_BASE_URL=<base_url>
  └─ report (needs deploy + e2e; push only; skipped when deploy was skipped)
         first matching rule wins; all on <github.sha>, target_url = this run
         anything cancelled → error    "run cancelled"
         deploy failed      → error    "staging deploy failed"
         tests failed       → failure
         all passed         → success

update-release.yml   (on tag v*)
  └─ gate: e2e/staging on <tag commit>^ must be success → then git push -f origin release
```

- **Deploy from GitHub, not from a branch push.** Today `update-staging.yml` force-pushes `main` to the `staging` branch, and Netlify builds that branch on its own schedule; GitHub never learns when it finishes (Netlify posts commit statuses only for pull-request deploys).
- **Build without the token.** `netlify deploy --build` would run every build-time dependency in the same process tree as a token that can also deploy production. So the build is its own step with only the `VITE_*` values, and the deploy step uploads the finished `dist/` without building; Netlify still applies `netlify.toml` headers and `public/_redirects`.
- **Build values live in GitHub.** A GitHub Environment named `staging` holds the variables `VITE_ENV` (`staging`), `VITE_GOOGLE_CLOUD_DRIVE_OAUTH2_CLIENT_ID` and `VITE_POSTHOG_KEY`, and the secret `VITE_GOOGLE_CLOUD_DRIVE_OAUTH2_CLIENT_SECRET`. All four end up in the public bundle; the secret is stored as a secret only to keep it out of logs. The whole staging build and deploy is then readable in GitHub.
- **Test the deploy's own URL.** Every Netlify deploy also gets its own address, `https://<deploy_id>--gamma-expense-tracker.netlify.app`. The deploy job builds it from the `deploy_id` in the CLI's JSON output and passes it to `e2e.yml` as input `base_url`, which becomes `E2E_BASE_URL`. The tests never use the shared `stage--` alias, so a later deploy, a branch dispatch included, can't change what a run is testing, and overlapping runs are harmless. `stage--` holds whichever deploy finished last; it is for people and the phone, and CI never tests it.
- **Why a new alias.** The CLI docs say not to reuse a deployed branch's name as an alias, so the address for people and the phone moves from `staging--…` to `stage--gamma-expense-tracker.netlify.app`.
- **Trigger.** The `feat`/`fix` condition on the `deploy` job is replaced: `deploy` runs on every manual dispatch and on every push to `main` except release-please's release commit (`chore(main): release …`). `e2e` and `report` need `deploy`, so a release commit's run skips all three, cancels nothing and posts nothing. Permissions drop from `contents: write` to `contents: read`, because the workflow no longer pushes.
- **Cancelled runs.** `update-staging.yml` has no concurrency group. `e2e.yml` already has one (`e2e-<ref>-<event>`, cancel in progress). [INFERENCE] When `update-staging.yml` calls `e2e.yml`, that group is evaluated with the caller's context, so a newer `main` push cancels the older run's tests. If it isn't, two `main` runs overlap, which is harmless because each tests its own deploy URL. A run can also be cancelled by hand.
- **The `e2e/staging` status is posted only by the `report` job of `update-staging.yml`.** `report` runs after `deploy` and `e2e` whatever their result, on push events only and only when `deploy` was not skipped, and turns their results into one state; the first matching rule in the diagram wins. Only `report` gets `statuses: write`; the `deploy` job, which holds the Netlify token step, gets none. No job inside `e2e.yml` posts a status, so `e2e.yml` never asks for `statuses: write`, and `pr-checks.yml`'s call to it needs no new permission. Manual dispatches post nothing, so a branch run can't mark a `main` commit.
- **No `pending` status.** A commit has no `e2e/staging` until its run reaches `report`. A cancelled run gets `error` "run cancelled". A run that dies before `report` (a runner failure) leaves no status. The gate accepts only `success`, so none of these can pass it.
- **Release gate.** In `update-release.yml`, before `release` is moved, one step reads `e2e/staging` on the tag commit's parent. Anything but `success`, including no status, fails the job with "staging tests did not pass for <sha>; production not updated". The parent is the last `main` commit, which staging deployed and tested.
- **Release merged before its staging run finished.** The author, the only maintainer, merges the release PR only after the base commit's staging run has finished. If it is merged earlier anyway, the gate fails and production stays put. Recovery: rerun the parent's `update-staging` run if it did not end with `success`, then rerun the failed `update-release.yml` run. Accepted as low-likelihood.
- **Why a reusable workflow.** The deploy and the tests are one sequence, so `update-staging.yml` calls `e2e.yml` as a job that needs `deploy`. A direct `e2e.yml` dispatch with `environment: staging` and no `base_url` tests the `stage--` alias, because an empty `E2E_BASE_URL` falls back to the `E2E_ENV` URL (item 25).
- **Production deploy unchanged.** `update-release.yml` still points the `release` branch at the release tag, and Netlify deploys that, now behind the gate. Moving production to the same build-then-deploy steps is future work.
- **Secrets.** `NETLIFY_AUTH_TOKEN` and `NETLIFY_SITE_ID` were added as repository secrets on 2026-11-30. No Google secret is used in CI (§5).
- **`e2e.yml` changes.** It gains an optional `base_url` input. The `local` job becomes the engine matrix (§3) and, from PR 4, also runs the staging suite: it runs for every `environment` except `production`, with `E2E_ENV` and `E2E_BASE_URL` taken from the inputs. PR runs then pass an empty `base_url`, so this change ships with item 25 in PR 4. Today's `deployed` job becomes `production` (still `@smoke`, still manual).
- **Staging URL in tests.** `tests/support/env.ts` changes `staging` to `https://stage--gamma-expense-tracker.netlify.app`; `STAGING_ORIGIN` in `tests/support/device.ts` uses the same literal.
- **Full suite on staging.** Tests that can't run against a deployed site keep their `test.skip(isDeployed, …)` or `test.skip(!isDeployed, …)`. Any test that fails only on staging is found and fixed in PR 4 itself, from a branch dispatch of `update-staging.yml` before it merges (item 27).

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
  - Reads three keys from `process.env`: `E2E_GOOGLE_REFRESH_TOKEN`, and the `VITE_GOOGLE_CLOUD_DRIVE_OAUTH2_CLIENT_ID` and `_SECRET` the local build already uses. Bun loads `.env` into `process.env` for `bun run` scripts, so these keys, like every other `.env` value, reach the Playwright runner and its workers on the developer's machine (Risks & Mitigations). Because Node uses the same client as the local build, the refresh token minted on `localhost` always matches it.
  - `getAccessToken()`: exchanges the stored refresh token at `https://oauth2.googleapis.com/token` on every call (a run makes a few calls, so there is no cache), and on `invalid_grant` throws "stored refresh token revoked or expired: create a new one". It never logs a token.
  - `installRealGoogle(page)`: the three routes above. The `/token` route answers both grants with the same shape. It asserts the app's code-exchange request carries `code_verifier` and `redirect_uri = <origin>/oauth/callback`, so the app's half of the protocol is still checked.
  - `downloadNewestBackup()`: Node `fetch` calls to the Drive API with the access token. The scope is `drive.file`, and Node uses the same OAuth client as the app, so it sees exactly the files the app created.
- **The journey** lives in `tests/e2e/drive-backup-real.spec.ts` (selected by the `google-real` project by file name), annotated with `1.5.0-drive-backup`:
  1. connect through the Settings → Data screen;
  2. set the passphrase;
  3. add a marker expense with a unique description (`Drive e2e <run id>`);
  4. back up to Google Drive;
  5. `downloadNewestBackup()`;
  6. open a second browser context at Pixel 5 size with the same harness, import the file in merge mode (adds its rows to the existing data), type the passphrase;
  7. find the marker on `/transactions`;
  8. unlink in the first context.
- **No cleanup step.** Nothing in the test deletes Drive files. The run-unique marker makes a stale file fail loudly. Each run uploads one file and a later run on the same day overwrites it, so the test account gains at most one file a day. With no delete helper, a wrong token in `.env` can't delete anyone's real backups.
- **Why the fresh context matters.** The first context has the passphrase stored, so import there decrypts automatically. The fresh context proves the file restores with only the passphrase, which is what a user on a new phone has.
- **Traces.** The project keeps `retain-on-failure`. A trace can contain the short-lived access token in Drive request headers; it stays on the developer's machine and expires within an hour.
- **No redirect registration needed.** Google never sees the app's redirect URI, because the auth page and code exchange are both intercepted. Node's refresh call doesn't use a redirect URI.
- **Token lifetime.** While an OAuth consent screen is in "Testing" status, Google expires its refresh tokens after 7 days. The publishing status of the client in `.env` is not recorded yet; the author checks it before PR 5, and item 33 gives the steps for making a new token.
- **OAuth client check on every staging deploy.** The existing `@smoke` test "auth URL construction" in `tests/e2e/drive-oauth.spec.ts` gains an assertion that the `client_id` parameter is not empty, only when `isDeployed`: CI builds for PRs have no OAuth client ID. It runs in the staging suite, so a staging build without a client ID fails `e2e/staging` without any Google secret in CI.

### 6. Deletions

- `tests/e2e/storage-persistence.spec.ts`: `seedExpenses` already reloads (`tests/support/db.ts:95`) and `sw-update.spec.ts:39` checks data survives.
- "service worker registers" in `tests/e2e/pwa.spec.ts:8-15`: the offline-reload test in the same file needs a working worker.

The 15 filter journeys in `tests/e2e/transaction-filters.spec.ts` stay (Goal 4).

### 7. Phone (`device` project)

**Decided: the phone runs the installed-app journey only.** The rest of the suite covers the phone layout in CI (§3). The phone adds what emulation can't: the real Brave installed window on Android, its rendering and its service worker on a real device.

- **Attach.** A worker-scoped `devicePage` fixture in `tests/support/device.ts` attaches to the phone's Brave over CDP, through the `adb` port forward on port 9222.
- **Pick the page.** Of all open pages, it takes the one whose origin is exactly `STAGING_ORIGIN` (`https://stage--gamma-expense-tracker.netlify.app`, written in `tests/support/device.ts` and read from nowhere else). With no match it throws before the test, telling the developer to open the staging PWA. No other page is ever touched.
- **Harness only writes on staging.** `installHarness` gains an optional `allowedOrigin` argument; its init script writes `localStorage` only when the page's own origin equals it. The device fixture passes `STAGING_ORIGIN`. Playwright's routes don't see requests a service worker answers, so a route-based navigation guard would not stop a navigation to the production PWA's cached pages; the origin check inside the init script does, because it runs in the page itself.
- **Before the test.** Clear IndexedDB and localStorage for `STAGING_ORIGIN` only, through a CDP session, then open `/`. The service worker and its cache stay, so the app is still installed.
- **Harness level.** Page-level routes and init scripts only, installed once per worker. Never `context.route`, `context.addInitScript` or `context.setOffline`: the context is the owner's real Brave profile.
- **Journey.** `tests/e2e/pwa-device.spec.ts`, selected by the `device` project by file name, runs the installed-app journey, the same one the Brave and WebKit specs run. `E2E_ENV=staging` makes `BASE_URL` the staging URL, which the journey compares against. `InstalledPwaHandle` replaces its `isWebkit` flag with three flags:
  - `isStandaloneExpected`: true for Brave and the phone, false for WebKit;
  - `isOfflineReloadSupported`: true for Brave only, because the offline step calls `context.setOffline`, which is banned on the phone and broken in WebKit;
  - `isTouchSupported`: false for the phone only, because a context attached over CDP has no touch emulation and `tap()` throws there; the journey clicks instead.
- **Port forward.** The script forwards local port 9222 to the phone's DevTools socket with `adb` and removes the forward when the run ends, so no local process can reach the phone's browser afterwards. A failed forward stops the script before Playwright starts.
- **Evidence.** After the test, the fixture attaches `page.screenshot()` to the report. Playwright's automatic screenshot, video and trace don't apply to a page it didn't create.
- **Teardown.** It never closes the browser, context or page, so the PWA keeps running.
- **Known gap.** A phone-only bug outside this one journey goes unnoticed until it reaches a user.

## Alternatives Considered

The author decided each alternative below, during the brainstorm ([`concepts_brief.md`](./e2e-journey-catalog-review/concepts_brief.md), "Alternatives Weighed") or in review. Each reason states the deciding trade-off. Groups follow the order of the Technical Plan.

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
- **Cons**: PostHog shows 90% of app opens and 11 of 15 returning users on mobile; the suite tests the sidebar layout they never see.
- **Reason for Rejection**: It tests the layout used in 10% of app opens and skips the one used in 90%.

#### Alternative 8: Phone size only, no desktop tests

- **Pros**: Simplest project list.
- **Cons**: The 4 of 15 returning users on desktop get a layout nothing tests.
- **Reason for Rejection**: The `@desktop` set (§3) covers the desktop layout with a few tests per PR.

#### Alternative 9: Full suite at both desktop and phone size

- **Pros**: Both layouts fully covered.
- **Cons**: Doubles Chromium test time for a layout used in 10% of app opens.
- **Reason for Rejection**: Doubling Chromium time for 10% of app opens costs more than the `@desktop` set, which already covers the desktop-only screens.

#### Alternative 10: Full WebKit suite only on staging

- **Pros**: PR time unchanged.
- **Cons**: An iPhone-engine break is found only after merge; iOS Safari is the largest user group (239 of 493 app opens).
- **Reason for Rejection**: The largest user group's engine would be checked only after merge; running it as a parallel job on PRs is expected to add little wall time (not yet measured in CI).

#### Alternative 11: Only the WebKit installed-app journey

- **Pros**: Nothing new to keep green.
- **Cons**: An iPhone-engine break outside one journey reaches the largest user group unnoticed.
- **Reason for Rejection**: One journey leaves every other screen untested on the engine used in 239 of 493 app opens.

#### Alternative 12: Merge the two engine reports into one

- **Pros**: One report to open.
- **Cons**: A blob reporter, an artifact hand-off and a third job running `playwright merge-reports`.
- **Reason for Rejection**: Three more moving parts to save opening a second artifact.

#### Alternative 13: Select tests by tag, including a `@webkit-skip` tag

- **Pros**: One selection mechanism for projects and for WebKit skips.
- **Cons**: Needs `@standalone`, `@webkit`, `@device` and `@google-real` tags, each excluded in every other project's `grepInvert`, and `/@webkit/` also matches `@webkit-skip`. A `@webkit-skip` tag duplicates `test.skip(condition, reason)`, which the suite already uses (`drive-oauth.spec.ts:51`), and needs its own filter, README rule and a check that each tag has a reason comment.
- **Reason for Rejection**: The four project-only specs are separate files already, so file names select them with no tag registry. The two WebKit skips use `test.skip(browserName === "webkit", reason)`, which puts the reason in the report with no extra filter.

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
- **Reason for Rejection**: Polling for up to 10 minutes is more machinery than deploying from GitHub.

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
- **Reason for Rejection**: It would leave the implementer to test it and choose a fallback; build-then-deploy uses only documented CLI options (`--no-build`, `--dir`, `--alias`, `--json`).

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
- **Reason for Rejection**: The run-unique marker already makes a stale file fail loudly; the account gains at most one file a day, which costs nothing.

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

- **Secrets.** CI uses only `NETLIFY_AUTH_TOKEN` and `NETLIFY_SITE_ID` (repository secrets, added 2026-11-30), present only in the env of the deploy step, never during the build; plus the four staging build values in the GitHub `staging` environment. The Google refresh token lives only in the developer's `.env` (gitignored). Bun loads `.env` into `process.env` for local `bun run` scripts, so local test runs can read it; test code never logs it, and the browser sees only `rt-fake` and a short-lived access token. Details are in Risks & Mitigations.
- **Production data.** Nothing in this design reaches production except the existing manual production check and the release gate, which only reads a commit status. The phone harness is covered in Risks & Mitigations and §7.
- **PR time.** Measured locally only: 53 s per engine for the 128 tests outside the installed-app specs, on 2026-11-28, with 2 Chromium and 13 WebKit failures. CI time is not measured yet, nor the time of `chromium-desktop` and the installed-app projects (Open Questions).
- **Rollback.** Every step is its own PR. Reverting the staging PR restores the branch-push deploy as long as the `staging` branch and its Netlify branch deploy still exist; they are removed only after PR 4's first green run on `main`.

---

## Risks & Mitigations

| Risk                                                                                                                                      | Mitigation                                                                                                                                                                                                                                                                                                        |
| :---------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The Netlify token can deploy production.                                                                                                  | It sits only in the deploy step's env; the build step has no Netlify credential (§4).                                                                                                                                                                                                                             |
| A release ships code that failed on staging.                                                                                              | `update-release.yml` refuses to move `release` unless `e2e/staging` is `success` on the release commit's parent (§4).                                                                                                                                                                                             |
| The release PR is merged while its base commit's staging run is still going.                                                              | The gate finds no status, fails, and production stays put. Recovery: rerun the parent's `update-staging` run if it did not end with `success`, then `gh run rerun` the failed `update-release.yml` run. The author, the only maintainer, merges releases only after staging finishes. Accepted as low-likelihood. |
| The release commit changes What's New behavior in production (`__APP_VERSION__`, `src/lib/whatsNew.ts:36-37`), which no staging run sees. | Run the manual production check after each release: `gh workflow run e2e.yml -f environment=production`.                                                                                                                                                                                                          |
| The `webkit` job is slower in CI than on the Mac and decides how long a PR waits.                                                         | Measured on the first PR 3 run; `--shard` that job if it exceeds about 3 minutes of test time.                                                                                                                                                                                                                    |
| A Drive API change breaks backups, and no CI job runs real Google.                                                                        | Run `bun run test:e2e:google` before each release. Accepted.                                                                                                                                                                                                                                                      |
| The phone harness touches the production PWA.                                                                                             | Exact-origin page pick, an init script that writes only on the staging origin, origin-scoped storage clearing, and the `adb` forward removed on exit (§7).                                                                                                                                                        |
| Bun loads every `.env` value, including the Google refresh token and `NETLIFY_AUTH_TOKEN`, into the environment of local test runs.       | Local only. Test code never logs a token, the browser sees only `rt-fake`, and traces stay on the developer's machine (§5). Accepted.                                                                                                                                                                             |
| The release-note check counts commented-out or on-demand annotations.                                                                     | Accepted blind spots, listed in §2.                                                                                                                                                                                                                                                                               |

## Additional Resources

- Brainstorm brief and both review rounds: [`concepts_brief.md`](./e2e-journey-catalog-review/concepts_brief.md). Review reports: [`consolidated_review_report.md`](./e2e-journey-catalog-review/consolidated_review_report.md), [`goldfish_review_report.md`](./e2e-journey-catalog-review/goldfish_review_report.md). Re-audit: [`reaudit_consolidated_report.md`](./e2e-journey-catalog-review/reaudit_consolidated_report.md).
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
- **Sharding** an engine job once it exceeds about 3 minutes of test time.

---

## Detailed Implementation Plan

Seven pull requests, in order. Each PR merges only with PR Checks green (from PR 3, both engine jobs). Paths are relative to the repository root. Test tags and annotations always go in the test's details object: `test("…", { tag: "@desktop", annotation: { type: "release-note", description: "<id>" } }, async …)`; several annotations become an array.

### PR 0: `chore/e2e-pr-filter-lint-guard`

The branch holds these commits; push it, then open the PR:

- e2e tooling: `a14b6e3` (PR filter), `bf080ae` (lint guard), `49137da` (Chrome spec removed, Safari spec renamed to WebKit), `f18b8fb` (README testing section, item 1);
- design: `717c91f` (brief), `b4ed0ce` (this design and its working draft), `549a253` (first review reports and fixes), `7740839` (review decisions), `1aaec4b` (re-audit reports), plus the commit that applies the re-audit resolutions;
- `a7ae909` (EGM artifact path in `AGENTS.md`);
- receipt-photo fix and backup test and docs: `187b7d4`, `e7c7d44`, `d21ec6b`.

#### 1. `README.md` (Modify)

- **Type / Scope**: Documentation.
- **Proposed Changes**: Done in `f18b8fb`: the install line is `bunx playwright install --with-deps chromium webkit`, and the `test:e2e` comment reads "chromium-desktop + Brave/WebKit installed-PWA journeys". Nothing left to change.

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
  - Imports `describe`, `it` and `expect` from `vite-plus/test` (the lint rule `vite-plus/prefer-vite-plus-imports` is an error), `RELEASE_NOTES` from `./releaseNotes`, and `UNTESTED_RELEASE_NOTES` from `../../tests/e2e/untested-release-notes`.
  - Lists `"tests/e2e"` with `readdirSync`, relative to the working directory (the repository root under `vp test`), the way `src/lib/backup.test.ts` reads `"tests/fixtures/backup-v1.extrack"` with `readFileSync`. Keeps names ending in `.spec.ts`, reads each, and collects ids with `/type:\s*"release-note",\s*description:\s*"([^"]+)"/g`.
  - Three tests, which check Goal 2's two rules, each failing with the offending ids in the message:
    1. every `RELEASE_NOTES` id is annotated or untested;
    2. every annotated or untested id exists in `RELEASE_NOTES`;
    3. no id is both annotated and untested.

#### 8. Existing spec files (Modify): annotations and titles

- **Type / Scope**: E2E tests.
- **Proposed Changes**: Add the annotation to the named test and rename it in the same edit. No other changes to those tests. Status values:
  - **test**: annotate the existing test named in the row;
  - **fixme**: no test yet; item 9 adds a `test.fixme` placeholder with the annotation;
  - **test + fixme**: annotate the existing test here, and item 9 adds a placeholder for the part it doesn't cover; the note counts as annotated;
  - **untested**: no annotation; the id goes only into item 6.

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

  Rule for gaps found later: behavior a user can trigger gets a `fixme`; speed, layout-only, hardware-only and superseded notes (a later note replaced the behavior) go into item 6.

#### 10. `AGENTS.md` (Modify)

- **Type / Scope**: Agent rules.
- **Proposed Changes**: Under "Release notes", add: "Every entry is also listed in the test catalog: a journey test (or `test.fixme`) carrying `{ type: "release-note", description: "<id>" }`, or an entry in `tests/e2e/untested-release-notes.ts` with a reason. `src/content/releaseNotes.test.ts` enforces this. New or reworded test titles read `user can …` or `user can't …`."

### PR 3: phone size on both engines

The 15 failures measured on 2026-11-28 (2 Chromium, 13 WebKit) are fixed in this PR; §3 maps each to its item. Causes were found by reproducing each one locally with traces on 2026-12-02 and confirming each fix in a throwaway copy. Results below read "passes of runs, per engine". The repeat and worker settings of those runs were not recorded, so before PR 3 merges, each spec changed by items 12–17 is rerun with this command, and the passes of runs per engine go into the PR description:

```sh
vp exec playwright test <spec files> --project chromium-mobile --project webkit-mobile --repeat-each 16 --workers 4
```

#### 11. `playwright.config.ts` (Modify)

- **Type / Scope**: Test configuration.
- **Proposed Changes**: Replace `projects` with the five always-on projects of the §3 table, with `PROJECT_SPECS` as a constant: `chromium-mobile` (`devices["Pixel 5"]`), `webkit-mobile` (`devices["iPhone 14"]`), `chromium-desktop` (`devices["Desktop Chrome"]`), `brave-mobile-pwa`, `webkit-mobile-pwa`, each with exactly the `testIgnore`/`testMatch`/`grep`/`grepInvert` given there.

#### 12. `tests/support/app.ts` and `tests/e2e/data-loss.spec.ts` (Modify)

- **Type / Scope**: Test support. Fixes 9 WebKit failures (`seedExpenses: no category named …` in `data-management` and `drive-oauth`).
- **Cause**: `gotoApp` never polls. Its `page.waitForFunction` predicate returns a Promise, which Playwright treats as truthy on the first check, so the wait ends at once even when the check resolved `false`. `{ timeout: 15_000 }` is passed in the `arg` position and ignored. WebKit commits the default categories later than Chromium, so `seedExpenses` reads an empty table. Seeding failed in 28 of 144 WebKit runs and 0 of 144 Chromium runs (repeat and worker settings not recorded).
- **Proposed Changes**: Export `waitForDefaultCategories(page)` from `tests/support/app.ts`. It runs `expect.poll(() => page.evaluate(<the existing IndexedDB category-count check>), { timeout: 15_000 }).toBe(true)` (`expect` from `@playwright/test`), with `onupgradeneeded` aborting the open so the check never creates an empty database. `gotoApp` calls it after `page.goto`; `tests/e2e/data-loss.spec.ts:48-68` replaces its copy of the same pattern with the helper. Confirmed: 144 of 144 WebKit runs seeded (settings not recorded; rerun with the command above).

#### 13. `tests/e2e/home.spec.ts` (Modify)

- **Type / Scope**: E2E tests. Fixes 1 Chromium and 1 WebKit failure: the sidebar-only test fails at phone size.
- **Proposed Changes**: Tag "sidebar Add Expense navigates to /add and no FAB exists" `@desktop`. Add an untagged "user can add an expense from the floating button" (button labeled "Add expense" visible; tap opens `/add`), which runs in `chromium-mobile` and `webkit-mobile`. Add a `@desktop` "user can reach every section from the sidebar" (Home, Categories, Analysis, Settings).

#### 14. `src/components/bulk-add/BulkFooter.tsx` (Modify)

- **Type / Scope**: App fix. Fixes 1 Chromium failure: the Pixel 5 timeout in "user can add two days of expenses on one screen and save them together".
- **Cause**: the sticky "Save all" bar is `z-60` (line 34), above every portalled overlay (`z-50`, `src/components/ui/popover.tsx:20`). On a Pixel 5-sized screen the second day's date popover opens under it, and Playwright reports the bar intercepting the tap on "Yesterday". Real users on that screen size can't tap it either [INFERENCE: not checked on a phone].
- **Proposed Changes**: Change `z-60` to `z-40`, the bottom navigation's level (`src/index.css:216`). Release note in item 20, annotated on this test. Confirmed: this test 8 of 8 on each engine; `bulk-add.spec.ts` 11 of 11 tests on each engine.

#### 15. `src/components/expenses/ExpenseFormFields.tsx` and `tests/e2e/expense-crud.spec.ts` (Modify)

- **Type / Scope**: App fix. Fixes 1 WebKit failure: "a cleared time is rejected".
- **Cause**: the expense `<form>` (line 46) has no `noValidate`. In WebKit, a cleared `type="time"` input makes the browser's own validation block the submit, so react-hook-form never runs and the app's "Pick a time" message never appears.
- **Proposed Changes**: Add `noValidate` to that `<form>`; nothing relies on native validation [INFERENCE: every message on the form comes from react-hook-form]. Rename the test to "user can't save an expense without a time" and annotate it with the item 20 note. Confirmed: passed on each engine (run count not recorded).

#### 16. `tests/e2e/pwa.spec.ts` and `tests/e2e/drive-oauth.spec.ts` (Modify)

- **Type / Scope**: E2E tests; Playwright WebKit driver limitations. Fixes 1 WebKit failure (offline reload). The Drive test is one of item 12's nine and fails on the second limitation once it can seed [INFERENCE].
- **Proposed Changes**: As the first line of each test body, add a skip that uses the test's `browserName` fixture, so the reason shows in the report:
  - "offline reload still renders the shell via the Workbox precache": `test.skip(browserName === "webkit", "Playwright WebKit: reload while offline throws 'WebKit encountered an internal error' (see tests/support/installed-pwa.ts)")`.
  - "user can connect Google Drive, back up to it, and unlink it": `test.skip(browserName === "webkit", "Playwright WebKit: intercepted postData drops Blob parts, so the upload can't be captured")`. Cause: `mock-drive.ts:75-81` reads `postData()`, which WebKit returns with empty Blob parts.

#### 17. `tests/e2e/receipt-photo.spec.ts` (Modify)

- **Type / Scope**: E2E test. Fixes 1 WebKit failure.
- **Cause**: "Photo that fits only at the floor is stored at 1200 px" draws colour noise sized for Chromium's JPEG encoder. WebKit encodes the same image to larger files (about 1.5 times larger in the gray-noise sizes below), so all three resize steps go over the cap and the app correctly rejects the photo.
- **Proposed Changes**: Add a `"gray-noise"` kind to `drawImage` (copy the R channel into G and B). Use `drawImage(page, "gray-noise", 3000, 1800, "image/png")` in this test. Replace its "Measured" comment with the three step sizes per engine in KiB, measured with this change. The 2026-12-02 sizes, in a "K" unit not recorded as 1,000 or 1,024 bytes, were Chromium 714 / 585 / 319 and WebKit 1,123 / 886 / 489; read either way, only the 1200 px step fits the 512 KiB (524,288-byte) cap, `MAX_ATTACHMENT_BYTES`, on both engines. Keep colour `"noise"` in "Photo over the cap at the floor is rejected". The 1200 px step is the last of the three resize steps in `src/lib/receiptPhoto.ts`. Confirmed: 24 of 24 runs across both engines (per-engine split not recorded).

#### 18. `.github/actions/e2e-setup/action.yml` (Modify)

- **Type / Scope**: CI composite action.
- **Proposed Changes**: Inputs `browsers` (default `chromium webkit`) and `isBraveNeeded` (default `"true"`). The Brave step runs only when `inputs.isBraveNeeded == 'true'`; the install step runs `vp exec playwright install --with-deps ${{ inputs.browsers }}`.

#### 19. `.github/workflows/e2e.yml` (Modify)

- **Type / Scope**: CI workflow.
- **Proposed Changes**: The `local` job gets this strategy:

  ```yaml
  strategy:
    fail-fast: false
    matrix:
      include:
        - engine: chromium
          projects: --project chromium-mobile --project chromium-desktop --project brave-mobile-pwa
          browsers: chromium
          isBraveNeeded: "true"
        - engine: webkit
          projects: --project webkit-mobile --project webkit-mobile-pwa
          browsers: webkit
          isBraveNeeded: "false"
  ```

  It passes `browsers` and `isBraveNeeded` to `e2e-setup`, runs `vp exec playwright test ${{ matrix.projects }}`, and uploads `playwright-report-local-${{ matrix.engine }}`.

#### 20. `src/content/releaseNotes.ts` (Modify)

- **Type / Scope**: Release notes (required by `AGENTS.md` for the two app fixes).
- **Proposed Changes**: Add, after the existing `1.10.0` entries, two entries for the next unreleased version (1.10.0 while `package.json` is 1.9.1; if 1.10.0 has shipped before PR 3 merges, use the next version in the ids and `version`), with `type: "fixed"` and the date of the PR 3 commit:
  - `1.10.0-add-many-small-phones`: title "Date picker works in Add many on small phones"; body "On smaller phones the Save all bar no longer covers the date picker when you add expenses for several days."
  - `1.10.0-missing-time-message`: title "Clear message when an expense has no time"; body "If you clear an expense's time, ExTrack now asks you to pick one instead of the Save button doing nothing."

  Items 14 and 15 annotate their tests with these ids, so the item 7 check passes.

#### 21. `README.md` (Modify)

- **Type / Scope**: Documentation.
- **Proposed Changes**: The project table from §3, and the `@desktop` definition from §3.

### PR 4: staging deploy from GitHub, status and release gate

**Manual step before PR 4 merges:** create the GitHub Environment `staging` (Settings → Environments) with variables `VITE_ENV=staging`, `VITE_GOOGLE_CLOUD_DRIVE_OAUTH2_CLIENT_ID`, `VITE_POSTHOG_KEY`, and the secret `VITE_GOOGLE_CLOUD_DRIVE_OAUTH2_CLIENT_SECRET`, copying the values Netlify holds for the `staging` branch.

#### 22. `.github/workflows/update-staging.yml` (Modify)

- **Type / Scope**: CI workflow.
- **Proposed Changes**:
  - Workflow: `permissions: { contents: read }`; no `concurrency` block; delete the "workaround" header comment.
  - Job `deploy`: `runs-on: ubuntu-latest`, `timeout-minutes: 10`, `environment: staging`, `permissions: { contents: read }`, output `base_url`, and this condition, which replaces the `feat`/`fix` one:

    ```yaml
    if: github.event_name == 'workflow_dispatch' || !startsWith(github.event.head_commit.message, 'chore(main): release')
    ```

    Steps:
    1. checkout; `voidzero-dev/setup-vp` as in `pr-checks.yml`;
    2. `bun run build`, with `env` set from `vars.VITE_ENV`, `vars.VITE_GOOGLE_CLOUD_DRIVE_OAUTH2_CLIENT_ID`, `vars.VITE_POSTHOG_KEY` and `secrets.VITE_GOOGLE_CLOUD_DRIVE_OAUTH2_CLIENT_SECRET`, and no Netlify variable;
    3. deploy, with `env: { NETLIFY_AUTH_TOKEN: ${{ secrets.NETLIFY_AUTH_TOKEN }}, NETLIFY_SITE_ID: ${{ secrets.NETLIFY_SITE_ID }} }` on this step only. `jq -re` fails the step if `deploy_id` is missing, and the assignment makes that failure stop the step:

       ```sh
       npx -y netlify-cli@27.20.1 deploy --no-build --dir dist --alias stage --json --message "$GITHUB_SHA" > deploy.json
       DEPLOY_ID=$(jq -re .deploy_id deploy.json)
       echo "base_url=https://${DEPLOY_ID}--gamma-expense-tracker.netlify.app" >> "$GITHUB_OUTPUT"
       ```

  - Job `e2e`: `needs: deploy`, `uses: ./.github/workflows/e2e.yml`, `with: { environment: staging, base_url: ${{ needs.deploy.outputs.base_url }} }`.
  - Job `report`: `needs: [deploy, e2e]`, `runs-on: ubuntu-slim`, `permissions: { statuses: write }`, `env: { GH_TOKEN: ${{ secrets.GITHUB_TOKEN }} }`, and this condition, so manual dispatches and release-commit runs (which skip `deploy`) post nothing:

    ```yaml
    if: always() && github.event_name == 'push' && needs.deploy.result != 'skipped'
    ```

    One step sets `STATE` and `DESCRIPTION` from the first matching rule:
    1. `needs.deploy.result == 'cancelled' || needs.e2e.result == 'cancelled'` → `error`, "run cancelled";
    2. `needs.deploy.result != 'success'` → `error`, "staging deploy failed";
    3. `needs.e2e.result != 'success'` → `failure`, "staging tests failed";
    4. otherwise → `success`, "staging tests passed".

    It then posts them:

    ```sh
    gh api "repos/${{ github.repository }}/statuses/${{ github.sha }}" \
      -f state="$STATE" -f context=e2e/staging -f description="$DESCRIPTION" \
      -f target_url="${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
    ```

#### 23. `.github/workflows/e2e.yml` (Modify)

- **Type / Scope**: CI workflow.
- **Proposed Changes**: Add input `base_url` (string, optional) to both `workflow_dispatch` and `workflow_call`. The `local` matrix job (item 19) also runs staging; replace its `if` and `env` with:

  ```yaml
  if: inputs.environment != 'production'
  env:
    E2E_ENV: ${{ inputs.environment }}
    E2E_BASE_URL: ${{ inputs.base_url }}
  ```

  and upload `playwright-report-${{ inputs.environment }}-${{ matrix.engine }}`. PR runs pass no `base_url`, so they get `E2E_BASE_URL=""` and rely on item 25's `||`; both ship in this PR. Rename today's `deployed` job to `production`, with `if: inputs.environment == 'production'` and its `--grep @smoke` unchanged. No job in `e2e.yml` posts a status or asks for `statuses: write`.

#### 24. `.github/workflows/update-release.yml` (Modify)

- **Type / Scope**: CI workflow (release gate).
- **Proposed Changes**: Add `statuses: read` to `permissions`. In `deploy_releases`, before "Point release branch at tag", add a step with `env: { GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}, TAG: ${{ github.ref_name }} }` that runs:

  ```sh
  PARENT=$(git rev-parse "tags/$TAG^")
  STATE=$(gh api "repos/${{ github.repository }}/commits/$PARENT/status" \
    --jq '[.statuses[] | select(.context == "e2e/staging")][0].state // "missing"')
  echo "e2e/staging on $PARENT: $STATE"
  if [ "$STATE" != success ]; then
    echo "::error::staging tests did not pass for $PARENT (e2e/staging: $STATE); production not updated"
    exit 1
  fi
  ```

  Replace the header comment with one that names the gate.

#### 25. `tests/support/env.ts` (Modify)

- **Type / Scope**: Test support.
- **Proposed Changes**: Set `staging: "https://stage--gamma-expense-tracker.netlify.app"`, and change `??` to `||` on line 14, so an empty `E2E_BASE_URL` (every PR run, or a manual dispatch with no `base_url`) falls back to the `E2E_ENV` URL:

  ```ts
  export const BASE_URL = process.env.E2E_BASE_URL || ENVS[E2E_ENV];
  ```

#### 26. `tests/e2e/drive-oauth.spec.ts` (Modify)

- **Type / Scope**: E2E test.
- **Proposed Changes**: In the `@smoke` test "auth URL construction", add `if (isDeployed) expect(url.searchParams.get("client_id")).toBeTruthy();` (`isDeployed` is already imported). CI builds for PRs have no OAuth client ID, so the check runs only against deployed sites, where a staging build without a client ID fails `e2e/staging`.

#### 27. Specs that fail against staging (Modify)

- **Type / Scope**: E2E tests.
- **Proposed Changes**: Before PR 4 merges:
  1. Dispatch the staging workflow on the PR 4 branch. A manual dispatch posts no status.

     ```sh
     gh workflow run update-staging.yml --ref <pr4-branch>
     ```

  2. For each test that fails there: fix it if it depends on the local preview server by accident; if it needs mocks that only make sense locally, add `test.skip(isDeployed, "<reason>")`, as `drive-oauth.spec.ts:51` does.
  3. Repeat until the dispatch is green. The log shows the per-deploy URL it tested (Open Questions). List each changed test in the PR description.

#### 28. `README.md` and `package.json` (Modify)

- **Type / Scope**: Documentation and scripts.
- **Proposed Changes**:
  - `README.md`: replace "Testing a branch on staging" (it describes the force-push) with `gh workflow run update-staging.yml --ref <branch>`, which builds and deploys that branch and runs the suite against its own deploy URL without posting a status. Add the sentence "`stage--` holds whichever deploy finished last; CI never tests it." State the new staging URL, the GitHub `staging` environment and its four values, the four `e2e/staging` states, and the release gate with its recovery: rerun the parent's `update-staging` run if it did not end with `success`, then `gh run rerun <run-id>` on the failed `update-release.yml` run (`gh run list --workflow <file>` gives the ids). State the production check after each release: `gh workflow run e2e.yml -f environment=production`. Change the `test:e2e:staging` comment (`README.md:122`) to "full suite against the stage-- alias".
  - `package.json:25`: `"test:e2e:staging": "E2E_ENV=staging playwright test"`.

**Manual steps after PR 4 is green on its first `main` run, in this order:** turn off Netlify branch deploys for `staging`; `git push origin --delete staging`; reinstall the staging PWA on the phone from `https://stage--gamma-expense-tracker.netlify.app`.

### PR 5: real Google (local only)

**Manual steps before running it:** check the OAuth consent screen's publishing status, then create the refresh token, both as described in item 33, and add `E2E_GOOGLE_REFRESH_TOKEN` to `.env`.

#### 29. `tests/support/real-google.ts` (Create)

- **Type / Scope**: Test support (Node).
- **Proposed Changes**: Reads `E2E_GOOGLE_REFRESH_TOKEN`, `VITE_GOOGLE_CLOUD_DRIVE_OAUTH2_CLIENT_ID` and `VITE_GOOGLE_CLOUD_DRIVE_OAUTH2_CLIENT_SECRET` from `process.env`, where Bun puts the `.env` values for `bun run` scripts. A missing key throws "set <KEY> in .env". Exports `getAccessToken(): Promise<string>` (a new token on every call, no cache), `installRealGoogle(page: Page): Promise<void>` and `downloadNewestBackup(): Promise<Buffer>`, behaving as in §5. No logging of any token. No delete helper.

#### 30. `tests/e2e/drive-backup-real.spec.ts` (Create)

- **Type / Scope**: E2E test, annotation `1.5.0-drive-backup`, selected by the `google-real` project by file name.
- **Proposed Changes**: "user can back up to Google Drive and restore the file on a new device", the eight steps in §5. Uses the `test` from `tests/support/fixtures.ts`; the second context is created with `browser.newContext({ ...devices["Pixel 5"] })` plus `installHarness`.

#### 31. `playwright.config.ts` (Modify)

- **Type / Scope**: Test configuration.
- **Proposed Changes**: Append the `google-real` project from the §3 table (`devices["Pixel 5"]`, `testMatch: /drive-backup-real\.spec\.ts/`, `workers: 1`) only when `E2E_GOOGLE_REAL` is set. No `.env` loading in the config.

#### 32. `package.json` (Modify)

- **Type / Scope**: Scripts.
- **Proposed Changes**: `"test:e2e:google": "E2E_GOOGLE_REAL=1 playwright test --project google-real"`.

#### 33. `README.md` (Modify)

- **Type / Scope**: Documentation.
- **Proposed Changes**:
  - **Publishing status.** Before PR 5, open Google Cloud Console → APIs & Services → OAuth consent screen for the client in `.env` and write its publishing status here. In "Testing" status Google expires refresh tokens after 7 days, so the journey then fails weekly with "stored refresh token revoked or expired: create a new one"; make a new token with the steps below.
  - **Making a refresh token**, without new tooling: run `bun run dev`, connect Drive with the test account on `http://localhost:3000`, copy `refreshToken` from DevTools → Application → IndexedDB → `expense-tracker-drive` → `credentials` → `creds`, then clear that site's data (never click Unlink, which revokes the token). Put it in `.env` as `E2E_GOOGLE_REFRESH_TOKEN`.
  - Run `bun run test:e2e:google` before each release.
  - **Manual pre-release check** with a second, personal Google account on staging: connect Drive and check that Google's consent screen names ExTrack and asks only for access to files the app creates; then click Unlink and check that ExTrack is gone from the account's third-party connections (Google Account → Security).

### PR 6: phone

#### 34. `tests/support/app.ts` (Modify)

- **Type / Scope**: Test support.
- **Proposed Changes**: `installHarness(target, allowedOrigin?: string)`. The init script receives `allowedOrigin` as its argument and returns before any `localStorage` write when `allowedOrigin` is set and `location.origin !== allowedOrigin`. Existing callers pass nothing and behave as today.

#### 35. `tests/support/device.ts` (Create)

- **Type / Scope**: Test support.
- **Proposed Changes**: `export const STAGING_ORIGIN = "https://stage--gamma-expense-tracker.netlify.app"`. Exports `test` (extended from `@playwright/test`) and `expect`. A worker-scoped `devicePage` fixture:
  1. `chromium.connectOverCDP("http://127.0.0.1:9222")`, the port item 39 forwards;
  2. picks the page from `browser.contexts().flatMap(c => c.pages())` where `new URL(page.url()).origin === STAGING_ORIGIN`, or throws `new Error("Open the ExTrack PWA installed from https://stage--gamma-expense-tracker.netlify.app on the phone, then rerun.")`;
  3. `installHarness(page, STAGING_ORIGIN)` once;
  4. before each test (test-scoped auto fixture): `const cdp = await devicePage.context().newCDPSession(devicePage)`, then `cdp.send("Storage.clearDataForOrigin", { origin: STAGING_ORIGIN, storageTypes: "indexeddb,local_storage" })`, then `devicePage.goto(STAGING_ORIGIN + "/")`;
  5. after each test: `testInfo.attach("screenshot", { body: await page.screenshot(), contentType: "image/png" })`;
  6. never closes the browser, context or page.

#### 36. `tests/e2e/pwa-device.spec.ts` (Create)

- **Type / Scope**: E2E test, selected by the `device` project by file name.
- **Proposed Changes**: "user can add an expense in the installed app on the phone": calls `runInstalledPwaJourney({ context: devicePage.context(), page: devicePage, isStandaloneExpected: true, isOfflineReloadSupported: false, isTouchSupported: false })`.

#### 37. `tests/support/installed-pwa.ts` and `tests/e2e/pwa-webkit-mobile.spec.ts` (Modify)

- **Type / Scope**: Test support.
- **Proposed Changes**: Replace `isWebkit` in `InstalledPwaHandle` and `runInstalledPwaJourney` with three flags: `isStandaloneExpected` (guards the standalone check), `isOfflineReloadSupported` (guards the offline step) and `isTouchSupported` (when false, the journey's two `tap()` calls, `installed-pwa.ts:101,106`, become `click()`). `launchChromiumInstalledPwa` returns all three `true`; `launchWebkitInstalledPwa` returns `isStandaloneExpected: false`, `isOfflineReloadSupported: false`, `isTouchSupported: true` (the iPhone 14 profile has touch). Update the comments that name `isWebkit` (`installed-pwa.ts:29, 55, 119-120`; `pwa-webkit-mobile.spec.ts:8`).

#### 38. `playwright.config.ts` (Modify)

- **Type / Scope**: Test configuration.
- **Proposed Changes**: Append the `device` project from the §3 table (`testMatch: /pwa-device\.spec\.ts/`, `workers: 1`) only when `E2E_DEVICE` is set.

#### 39. `package.json` (Modify)

- **Type / Scope**: Scripts.
- **Proposed Changes**: `"test:e2e:device": "sh -c 'adb forward tcp:9222 localabstract:chrome_devtools_remote && trap \"adb forward --remove tcp:9222\" EXIT && E2E_ENV=staging E2E_DEVICE=1 playwright test --project device'"`. `sh -c` is used because `trap` needs a POSIX shell.

#### 40. `README.md` (Modify)

- **Type / Scope**: Documentation.
- **Proposed Changes**: Phone runbook: `adb` installed (`brew install android-platform-tools`), USB debugging on, "File transfer" USB mode (MIDI mode hides ADB), staging PWA installed from Brave and open, phone unlocked. Check that Brave's DevTools socket is visible (`adb shell cat /proc/net/unix | grep devtools_remote` prints a line), then run `bun run test:e2e:device`.

### Verification Plan

- **Compilation/Build**: `bun run build` on every PR.
- **Unit Tests**: `bun run test` (Vitest). From PR 2, `src/content/releaseNotes.test.ts` must pass; check it fails when one annotation is removed (local, not committed).
- **Static Analysis & Linting**: `bun run check` and `bun run lint` on every PR. The e2e storage guard (`no-restricted-globals` and `no-restricted-imports` on `tests/e2e/**` in `vite.config.ts`) stays green, and its exemption list only shrinks.
- **E2E, PRs 0–2**: PR Checks green. PR 1: a deliberately failing local test leaves a trace in `playwright-report/`.
- **E2E, PR 3**: the `chromium` and `webkit` jobs green. `playwright test --list` per project shows `@desktop` tests only under `chromium-desktop`, and each project-only spec only under its project. The two WebKit skips (item 16) show as skipped in `webkit-mobile`, with their reasons in the report. The PR description holds the rerun results.
- **E2E, PR 4 on its PR**: PR Checks still passes, with no new permission in `pr-checks.yml`; the `client_id` check doesn't run there.
- **E2E, staging (PR 4)**: the dispatch on the PR 4 branch deploys, runs the suite against `https://<deploy_id>--gamma-expense-tracker.netlify.app` and posts no status. After merge, the first `main` run passes `security-headers.spec.ts` and the `client_id` check against that URL, and `e2e/staging` shows `success` on the commit with a link to the run. A run cancelled by hand leaves its commit at `error` "run cancelled". The next release commit's run skips `deploy`, `e2e` and `report`, and posts no status.
- **Release gate (PR 4)**: on the next release, `update-release.yml` logs the `e2e/staging` state it read for the parent commit; with a failing or missing status it stops before `git push`, and `release` stays where it was.
- **Real Google (PR 5)**: `bun run test:e2e:google` passes locally twice in a row (the stored token survives Unlink).
- **Phone (PR 6)**: `bun run test:e2e:device` passes with the staging PWA open, and `adb forward --list` is empty afterwards. With only the production PWA open, it stops with the "Open the ExTrack PWA installed from …" message; the expense count on the production app's Home screen is the same before and after.
- **Coverage requirement**: every release-note id annotated or listed as untested (enforced by item 7). No percentage target.

---

_Drafted with EGM_
