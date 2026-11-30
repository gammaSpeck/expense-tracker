# End-to-End Journey Catalog for ExTrack

- **Author:** gammaSpeck
- **Status:** Proposed
- **Date:** 2026-11-30

---

## Overview

ExTrack is a local-first expense tracker. It is a React 18 app built with Vite and installed as a PWA. Data lives in IndexedDB through Dexie, and the app can upload encrypted backups to Google Drive. One developer maintains it.

This design turns the Playwright end-to-end suite into the app's working specification: a list of user journeys, each named for what a user can do, each checked through what a user can see. The suite has two jobs:

1. **Guard upgrades.** A React upgrade, a major dependency bump or a refactor must not silently break a feature that shipped earlier.
2. **Ease a rebuild.** If the app later moves to another storage layer (for example SQLite) or becomes a native app, the journey list says what must still work, and the tests prove it.

The design also adds three things the suite cannot do today:

- run against the deployed staging site after every merge, and record whether that commit passed;
- exercise real Google Drive with a dedicated test account, without the account's long-lived token ever reaching the browser or a test report;
- run selected journeys on demand against the ExTrack PWA installed from Brave on a spare Android phone, without any risk of touching the production install on that phone.

**Already built, not re-planned here.** Branch `chore/e2e-pr-filter-lint-guard` already contains:

- the PR filter (`.github/workflows/pr-checks.yml`, a `changes` job): end-to-end runs on every PR except release-please PRs and PRs that change only docs or non-E2E CI files;
- the lint guard (`vite.config.ts`): specs in `tests/e2e/**` may not use `indexedDB`, `localStorage`, `sessionStorage` or import `readExpenses`; 12 existing specs are exempt, and that list may only shrink;
- removal of the Chrome standalone spec, and the Safari spec renamed to `pwa-webkit-mobile.spec.ts` (project `webkit-mobile-pwa`).

The brainstorm brief, with both review rounds, is [`concepts_brief.md`](./e2e-journey-catalog-review/concepts_brief.md).

## The Problem

**What exists today.** 23 Playwright spec files (130 tests) and 4 Vitest unit-test files. The full local suite runs on PRs in under 2 minutes. Tests fake Google with `page.route` (`tests/support/mock-drive.ts`). Three projects run: `chromium-desktop`, `brave-mobile-pwa`, `webkit-mobile-pwa`. 128 of the 130 tests run in `chromium-desktop` at 1280×720. That is above the app's 1024 px mobile breakpoint (`src/hooks/use-mobile.tsx`), so they test the sidebar layout. Only the two installed-app journeys see the phone layout (floating Add button, bottom navigation).

**What is wrong with it:**

1. **Nobody can tell which features are covered.** Test titles describe code and test data ("fixes TagTab.tsx:17", "mixed5 tag usage counts"), not user behavior. Nothing links the 33 entries in `src/content/releaseNotes.ts` to tests. The brainstorm audit found at least five shipped features with no test, for example duplicate-save protection (`1.0.2-duplicate-save`) and weekly and monthly backup reminders (`1.5.0-backup-reminders`).
2. **Failures leave little to inspect.** `trace` is `on-first-retry`, and local runs have 0 retries, so a local failure never records a trace. The HTML report is produced only in CI. There is no switch for screenshots or video when the developer wants to look at a passing run before a release.
3. **The deployed site is never tested automatically.** `update-staging.yml` deploys staging only for commits whose message starts with `feat` or `fix`, so `refactor` and `chore(deps)` merges reach production without ever reaching staging. Nothing runs tests after a staging deploy. The existing `deployed` job in `e2e.yml` runs `@smoke` only, and only when started by hand. Before merging the release PR, the developer has no record of whether the code about to ship passed on staging.
4. **Real Google Drive is never exercised.** Every Drive test is mocked. If Google changes the Drive API contract, or the app's OAuth client configuration breaks, no test notices. A naive real-Google test is dangerous: the app's Unlink button revokes the refresh token at Google (`src/hooks/useDriveConnection.ts:24`), and Playwright traces record request bodies, so a real token in the browser could be destroyed by one run or leaked into a CI artifact on a public repository.
5. **The real installed app is never exercised.** The `brave-mobile-pwa` project imitates an installed app on desktop. The phone check on 2026-11-28 proved that Playwright can attach to the PWA installed from Brave on Android over ADB and drive it. But that same connection exposes the production install holding the developer's real data, and the existing helper `installHarness(context)` writes settings into every page of a browser context, so reusing today's helpers on the phone could change production data.
6. **On-demand tests would leak into every run.** `playwright test` runs every project in the config. Adding Google or phone projects the obvious way would make every PR run fail for lack of a token or a phone.

**Proposed solution, in one paragraph.** Name every test as a user journey and link it to the release note it proves, with `test.fixme` placeholders for features not yet covered. Record a trace for every failure and add environment switches for screenshots and video. Deploy staging on every merge to `main` except the release commit, wait until staging serves that commit, run the full suite against it, and post a commit status. Add a `google-real` project in which Node holds the real Google token and the browser only ever sees a fake one. Add a `device` project that attaches to the phone, refuses any page whose origin is not the hard-coded staging URL, and installs nothing at the browser-context level. Load both on-demand projects only when an environment variable asks for them.

## Goals

1. **Catalog.** `playwright test --list --project chromium-mobile --project chromium-desktop` prints the feature list. Every new or reworded test title reads `user can <goal>`, with the area given by the file name.
2. **Release-note coverage.** Every entry in `src/content/releaseNotes.ts` has exactly one of:
   - a `release-note` annotation on a passing test that proves it;
   - a `test.fixme` placeholder carrying that annotation;
   - an entry in `tests/e2e/untested-release-notes.ts` with a reason it cannot be tested.

   A unit test fails when a release-note id is missing from all three.

3. **Evidence.** Every failed test keeps a trace. `E2E_SHOTS=1` records a screenshot for every test and `E2E_VIDEO=1` a video. The HTML report is produced locally as well as in CI.
4. **Smaller suite, same coverage.** Delete `storage-persistence.spec.ts` and the "service worker registers" test; both are proven by other tests. The 15 filter journeys stay: `src/lib/transactionFilters.test.ts` covers only amount parsing, date-preset ranges and chip labels, not the matching rules the journeys check.
5. **Staging check.** Every push to `main` except release-please's release commit is deployed to staging by a GitHub Actions job using the Netlify CLI, at `https://stage--gamma-expense-tracker.netlify.app`. When the deploy command returns, the deploy is live; the workflow then runs the full suite and the `google-real` project against staging and posts a commit status named `e2e/staging` on that commit. A failed deploy is reported as `error` ("staging deploy failed"), not as a test failure.
6. **Real Google.** One journey runs against real Google Drive with the test account: connect, set the passphrase, back up, download the file through the Drive API, import it in a fresh browser context, see the marker transaction, unlink. It runs locally from `.env`, after each staging deploy, and on demand in CI. The real refresh token never enters the browser, a trace, a video or a report.
7. **Phone layout first, on both engines.** Every PR runs the whole suite at phone size twice: on Chromium with the Pixel 5 profile (`chromium-mobile`, the engine behind Android Chrome and Brave) and on WebKit with the iPhone 14 profile (`webkit-mobile`, the engine behind iOS Safari). The two engines run as parallel CI jobs. A small set tagged `@desktop` (sidebar navigation, layout above 1024 px, wide tables) also runs at 1280×720 in `chromium-desktop`.
8. **Phone.** `bun run test:e2e:device` runs the installed-app journey (launch, add an expense with the floating button, see it in the list) against the staging PWA installed from Brave on the Android phone. It refuses to run unless the page's origin is exactly `https://stage--gamma-expense-tracker.netlify.app`, whatever `E2E_ENV` or `E2E_BASE_URL` say, and blocks any navigation away from that origin.
9. **On-demand isolation.** A plain `bun run test:e2e`, and every CI PR run, never load the `google-real` or `device` projects.
10. **Rule for future work.** `AGENTS.md` requires that any change needing a release note also adds or updates a journey test carrying that note's annotation.

## Non-Goals

- **Rewriting existing specs into area files in one pass.** Area moves, title rewording, role/label locators and removal of storage assertions happen when a file is next touched. This design names the target areas (Technical Plan section 2); it does not schedule the moves.
- **One storage-aware test module** (`seed()`, readiness wait, presets). Recorded as future work; `tests/support/db.ts` stays.
- **Pixel-by-pixel screenshot comparison.** The UI is expected to change in a rebuild.
- **Running the phone project in CI** or on a self-hosted runner.
- **Automating Google's sign-in and consent screens.** Checked by hand before releases with a second, personal Google account.
- **Starting the phone PWA from ADB.** A person opens it before a run.
- **iOS or Safari installed-app testing.** The `webkit-mobile-pwa` project tests Apple's engine in a normal tab only.
- **A required status check on the release PR.** The developer checks `e2e/staging` on the release PR's base commit by hand.
- **Sharding.** Deferred until the PR run passes about 3 minutes of test time.
- **Restore from Google Drive as an app feature**, and the fix for token-refresh network errors deleting Drive credentials (`src/lib/driveAuth.ts:157-161`). Both recorded as future work.
- **Running anything against production on the phone.**

## Open Questions

None. The iPhone-coverage question was resolved by the author: the full suite runs on WebKit on every PR (Technical Plan section 3).

## Critical User Journeys (CUJs)

The users here are the developer and the CI system.

### CUJ 1: A dependency bump PR is checked before merge

- **Given**: Dependabot opens a PR that changes `package.json` and `bun.lock`.
- **When**: PR Checks runs.
- **Then**: the `changes` job outputs `isCodeChanged=true`. Two jobs start in parallel. The `chromium` job runs the full suite in `chromium-mobile`, the `@desktop` set in `chromium-desktop`, and the Brave installed-app journey. The `webkit` job runs the full suite in `webkit-mobile` and the WebKit installed-app journey. Neither `google-real` nor `device` loads. Each job uploads its own HTML report, and a failure keeps a trace.

### CUJ 2: A merge to `main` is tested on staging

- **Given**: a `refactor:` commit lands on `main`.
- **When**: `update-staging.yml` runs.
- **Then**: it posts `e2e/staging: pending` on the commit, builds and deploys it with `netlify deploy --alias stage`, and when that command returns, runs the full suite on both engines and the `google-real` journey against `https://stage--gamma-expense-tracker.netlify.app`. It sets `e2e/staging` to `success` or `failure`. If the deploy itself fails, the status is `error` with the description "staging deploy failed". The whole deploy is visible in the Actions log.

### CUJ 3: The developer checks before releasing

- **Given**: the release-please PR is open.
- **When**: the developer opens the PR's base commit on GitHub.
- **Then**: `e2e/staging` on that commit shows whether that exact code passed on staging, with a link to the run.

### CUJ 4: The real Google journey runs without exposing the account

- **Given**: `.env` holds `E2E_GOOGLE_REFRESH_TOKEN`, `E2E_GOOGLE_CLIENT_ID` and `E2E_GOOGLE_CLIENT_SECRET` for the test account.
- **When**: the developer runs `bun run test:e2e:google`.
- **Then**: the journey connects Drive, backs up, downloads the backup from real Drive, imports it into a fresh browser context with the passphrase, and finds the marker transaction. The browser only ever receives `rt-fake` as its refresh token. Unlink sends `rt-fake` to a local stub, so the stored token survives. If the stored token is revoked, the run fails at once with "stored refresh token revoked or expired: create a new one".

### CUJ 5: The developer runs the installed-app journey on the phone

- **Given**: the staging PWA is installed from Brave on the phone and open, the phone is unlocked and connected by USB.
- **When**: the developer runs `bun run test:e2e:device`.
- **Then**: the run attaches to the staging page, clears that origin's IndexedDB and localStorage, runs the installed-app journey with real touch input, and attaches a screenshot to the HTML report. The production PWA's data is unchanged. If the staging PWA is not open, the run stops before the test with a message naming the missing origin.

### CUJ 6: A new feature cannot skip its test

- **Given**: a PR adds a release note with id `1.11.0-recurring-expenses` and no test.
- **When**: `vp test` runs in PR Checks.
- **Then**: `src/content/releaseNotes.test.ts` fails, naming the id that has no test, `test.fixme` or untested entry.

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

The check reads text instead of running Playwright's `--list`, so it needs no browser and runs in under a second. Its weakness: an annotation written in a shape the regular expression doesn't match is invisible. The format is fixed by this design, and the failure is loud (the id shows as missing), so that weakness causes a false failure, never a false pass.

**Journeys and areas.** A journey is one user goal, from opening the app to a result the user can see. Its title reads `user can <goal>`, makes sense without its `describe` block, and names no test data, file path, test ID or storage key. The area comes from the file name. When a spec is next touched, its tests move into their area file:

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

Specs tied to one project keep their own files, because the projects select them by tag and each needs its own launcher: `pwa-standalone-brave.spec.ts`, `pwa-webkit-mobile.spec.ts`, `pwa-device.spec.ts` and `drive-backup-real.spec.ts`. They belong to the install-and-update and data-and-backup areas in the catalog. A test that moves keeps its tags and annotations. When a moved file leaves the lint exemption list in `vite.config.ts`, the new area file is not added in its place: its storage reads are fixed during the move.

### 3. Projects and tags

```text
playwright.config.ts projects
├─ chromium-mobile     Pixel 5        grepInvert /@desktop|@google-real|@standalone|@webkit|@device|@chromium-skip/  always
├─ webkit-mobile       iPhone 14      grepInvert /@desktop|@google-real|@standalone|@webkit|@device|@webkit-skip/    always
├─ chromium-desktop    Desktop Chrome grep /@desktop/                                              always
├─ brave-mobile-pwa    Brave --app    grep /@standalone/                                           always (skips without Brave)
├─ webkit-mobile-pwa   iPhone 14      grep /@webkit/                                               always
├─ google-real         Pixel 5        grep /@google-real/                                          only if E2E_GOOGLE_REAL=1
└─ device              (see section 7)                                            only if E2E_DEVICE=1
```

- The two shipped standalone specs move from file-name matching (`testMatch`) to tags (`@standalone`, `@webkit`), so every project selects by tag.
- The on-demand projects are appended with a spread: `...(process.env.E2E_GOOGLE_REAL ? [googleRealProject] : [])`. Without the variable, Playwright doesn't know the project exists, so `playwright test` can't run it.
- Playwright 1.63 has no per-project worker count in this config's style, so the npm scripts pass `--workers=1`:
  - `test:e2e:google`: `E2E_GOOGLE_REAL=1 playwright test --project google-real --workers=1`
  - `test:e2e:device`: `adb forward tcp:9222 localabstract:chrome_devtools_remote && E2E_ENV=staging E2E_DEVICE=1 playwright test --project device --workers=1`
- `E2E_ENV=staging` in the device script stops the config's `webServer` from building the app locally for nothing.
- **Moving to phone size.** Today's `chromium-desktop` becomes `chromium-mobile` with `devices["Pixel 5"]`, and a new `webkit-mobile` project uses `devices["iPhone 14"]`. Tests that only make sense on the sidebar layout get `@desktop`. For example, "sidebar Add Expense navigates to /add and no FAB exists" (`home.spec.ts:37`) becomes `@desktop`, and a new phone-size journey covers the floating Add button.
- **Measured on 2026-11-28** (locally, 4 workers, the 128 tests outside the installed-app specs, throwaway config):

  | Profile           | Passed | Failed | Skipped | Wall time |
  | :---------------- | -----: | -----: | ------: | --------: |
  | Chromium, Pixel 5 |    125 |      2 |       1 |      53 s |
  | WebKit, iPhone 14 |    114 |     13 |       1 |      53 s |

  Every failure must be resolved before the new projects are switched on, so CI is green from the first PR:
  - **Both engines:** the Home sidebar test (`home.spec.ts:37`) becomes `@desktop`.
  - **Chromium only:** "two blocks on two dates save in one atomic pass" (`bulk-add.spec.ts:12`) times out at phone size. Find the cause: a layout problem in the test or in the app.
  - **WebKit, 9 tests, one error:** `seedExpenses: no category named …` in `data-management` (8) and `drive-oauth` (1). The seeding helper runs before the default categories exist. Find where the readiness wait fails under WebKit and fix it in `tests/support/`. This looks like a test-setup problem, not an app bug [INFERENCE].
  - **WebKit, known driver limitation:** the offline reload in `pwa.spec.ts:60` fails with "WebKit encountered an internal error", as it does in the WebKit installed-app journey. Tag it `@webkit-skip`, with a comment pointing to the doc comment in `tests/support/installed-pwa.ts`.
  - **WebKit, 2 to investigate:** "a cleared time is rejected" (`expense-crud.spec.ts:188`) and "a photo that fits only at 1200 px is stored at 1200 px" (`receipt-photo.spec.ts:93`). Either could be a real Safari difference that affects iPhone users. If it's an app bug, fix the app, with a release note. If it's a WebKit driver difference, tag it `@webkit-skip` with the reason. Never tag one without knowing which it is.

- **`@chromium-skip` and `@webkit-skip`** exist only for engine-driver limitations, each with a comment naming the limitation. They are not a way to hide app bugs.
- **Engine matrix in CI.** `e2e.yml`'s `local` job becomes a matrix of two jobs with `fail-fast: false`, so one engine's failure doesn't cancel the other:

  | Job        | Projects                                                  | Browsers installed | Brave |
  | :--------- | :-------------------------------------------------------- | :----------------- | :---- |
  | `chromium` | `chromium-mobile`, `chromium-desktop`, `brave-mobile-pwa` | `chromium`         | yes   |
  | `webkit`   | `webkit-mobile`, `webkit-mobile-pwa`                      | `webkit`           | no    |
  - `.github/actions/e2e-setup` gains two inputs, `browsers` and `isBraveNeeded`, so each job installs only its own engine. Today every run installs Brave, Chromium and WebKit.
  - Each job builds the app itself, through the config's `webServer`. That repeats the build, about the same cost as today's single build, but avoids passing `dist/` between jobs.
  - Each job uploads its report as `playwright-report-local-<job>`. Merging the two into one report (blob reporter plus `playwright merge-reports`) is skipped: two artifacts are enough for one developer.
  - This splits by engine, not by test count. If one engine's job later passes about 3 minutes of test time, that job gets `--shard` on top.

### 4. Staging run

```text
push to main (not "chore(main): release …")
        │
update-staging.yml
  ├─ deploy (status pending; netlify deploy --build --context branch:staging --alias stage)
  │      returns when the deploy is live on stage--gamma-expense-tracker.netlify.app
  │      fails → status error "staging deploy failed"
  └─ e2e: uses e2e.yml (environment: staging, sha: <github.sha>), needs deploy
              │
              ├─ staging-suite: matrix chromium | webkit, same projects as PRs, E2E_ENV=staging, checkout at <sha>
              ├─ google-real:   E2E_GOOGLE_REAL=1 --project google-real
              └─ report (needs both, always): status success | failure on <sha>, link to run
```

- **Deploy from GitHub, not from a branch push.** Today `update-staging.yml` force-pushes `main` to the `staging` branch, and Netlify builds that branch on its own schedule; GitHub never learns when it finishes (Netlify posts commit statuses only for pull-request deploys). The new `deploy` job runs `netlify deploy --build --context branch:staging --alias stage --site $NETLIFY_SITE_ID --auth $NETLIFY_AUTH_TOKEN` on the runner, pinned to one `netlify-cli` major version. The command builds with `netlify.toml`'s `bun run build`, applies `netlify.toml` headers and `public/_redirects`, uploads, and returns once the deploy is live. No `/version.json`, no polling.
- **Environment variables stay in Netlify.** `--context branch:staging` makes the CLI read the variables Netlify holds for the `staging` branch context (OAuth client, PostHog key, `VITE_ENV`) during the build. Moving them into GitHub is only needed if the app leaves Netlify.
- **Why a new alias.** The CLI docs say not to reuse a deployed branch's name as an alias, so the URL moves from `staging--…` to `stage--gamma-expense-tracker.netlify.app`. One-time manual steps for the developer: add repository secrets `NETLIFY_AUTH_TOKEN` and `NETLIFY_SITE_ID`; after the first green CLI deploy, turn off Netlify's branch deploys for `staging` and delete the `staging` branch; uninstall the old staging PWA on the phone and install the new one from Brave.
- **Trigger.** `update-staging.yml` replaces its `feat`/`fix` condition with `github.event_name == 'workflow_dispatch' || !startsWith(github.event.head_commit.message, 'chore(main): release')`. It gains `concurrency: { group: update-staging, cancel-in-progress: true }`. A cancelled run leaves its commit at `pending`. That's accepted: only the newest commit matters for a release. Its permissions drop from `contents: write` to `contents: read`, because it no longer pushes.
- **Why a reusable workflow.** The deploy and the tests are one sequence, so `update-staging.yml` calls `e2e.yml` as a job (`uses: ./.github/workflows/e2e.yml`, `needs: deploy`). Manual staging runs still dispatch `e2e.yml` directly.
- **Production is unchanged.** `update-release.yml` still points the `release` branch at the release tag, and Netlify deploys that. Moving production to the CLI is future work.
- **Permissions.** The calling job grants `contents: read` and `statuses: write`. Secrets are passed by name (`E2E_GOOGLE_REFRESH_TOKEN`, `E2E_GOOGLE_CLIENT_ID`, `E2E_GOOGLE_CLIENT_SECRET`), not with `secrets: inherit`.
- **`e2e.yml` inputs.** It gains an optional `sha` input. The `local` job becomes the engine matrix (section 3). Today's `deployed` job becomes `production` (still `--grep @smoke`, still manual). The staging jobs run when `environment == 'staging'`; `staging-suite` uses the same engine matrix. A manual dispatch for staging with no `sha` posts no status.
- **Staging URL in tests.** `tests/support/env.ts` changes `staging` to `https://stage--gamma-expense-tracker.netlify.app`; `STAGING_ORIGIN` in `tests/support/device.ts` uses the same literal.
- **Tests that can't run against staging** keep their `test.skip(isDeployed, …)` or `test.skip(!isDeployed, …)`. The first staging run will show which other tests assume a local server; fixing them is a step in the implementation plan.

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
                                          Drive helper (Node): delete folder,
                                          download newest backup ─────────────────▶ real Drive API
```

- **`tests/support/real-google.ts`** holds all of it:
  - `getAccessToken()`: exchanges the stored refresh token at `https://oauth2.googleapis.com/token`, caches the result until 60 seconds before expiry, and on `invalid_grant` throws "stored refresh token revoked or expired: create a new one". It never logs a token.
  - `installRealGoogle(page)`: the three routes above. The `/token` route answers both grants with the same shape. It asserts the app's code-exchange request carries `code_verifier` and `redirect_uri = <origin>/oauth/callback`, so the app's half of the protocol is still checked.
  - `deleteBackupFolders()` and `downloadNewestBackup()`: Node `fetch` calls to the Drive API with the access token. The scope is `drive.file`, and Node uses the same OAuth client as the app, so it sees exactly the files the app created.
- **The journey** lives in `tests/e2e/drive-backup-real.spec.ts`, tagged `@google-real`, annotated with `1.5.0-drive-backup`:
  1. `deleteBackupFolders()`;
  2. connect through the Settings → Data screen;
  3. set the passphrase;
  4. add a marker expense with a unique description (`Drive e2e <run id>`);
  5. back up to Google Drive;
  6. `downloadNewestBackup()`;
  7. open a second browser context with the same harness, import the file, type the passphrase, merge;
  8. find the marker on `/transactions`;
  9. unlink in the first context.
- **Why the fresh context matters.** The first context has the passphrase stored, so import there decrypts automatically. The fresh context proves the file restores with only the passphrase, which is what a user on a new phone has.
- **Report hygiene.** In CI the project sets `trace: "off"` and `video: "off"`. Locally it keeps `retain-on-failure`. A local trace can contain the short-lived access token in Drive request headers. It stays on the developer's machine and expires within an hour.
- **No redirect registration needed.** Google never sees the app's redirect URI, because the auth page and code exchange are both intercepted. Node's refresh call doesn't use a redirect URI.
- **Secrets.** Locally they're read from `.env`, which is already gitignored. In CI they're three repository secrets. The client ID and secret must belong to the OAuth client used by the build under test. For staging, that means the values in Netlify's environment.
- **Data hygiene.** The `google-real` job in `e2e.yml` uses `concurrency: { group: google-test-account, cancel-in-progress: false }`, so CI runs queue instead of overlapping. A local run at the same time as CI can still collide; that is accepted.

### 6. Deletions

- `tests/e2e/storage-persistence.spec.ts`: `seedExpenses` already reloads (`tests/support/db.ts:95`) and `sw-update.spec.ts:39` checks data survives.
- "service worker registers" in `tests/e2e/pwa.spec.ts:8-15`: the offline-reload test in the same file needs a working worker.
- `tests/e2e/transaction-filters.spec.ts`: **no deletions** (corrected during drafting). The brief assumed `src/lib/transactionFilters.test.ts` covers the filter combinations. It doesn't: its cases are `parseAmount`, `dateRangeForPreset` and `activeFilterChips`. "Amount bounds are inclusive", "OR within a facet", "AND across facets" and "ad-hoc exclusion" are checked only by the journeys.

### 7. Phone (`device` project)

**Decided: the phone runs the installed-app journey only (author decision).** The rest of the suite covers the phone layout in CI (section 3). The phone proves what emulation can't: real touch, the real Brave installed window on Android, and the real service worker.

- **Attach.** `tests/support/device.ts` calls `chromium.connectOverCDP(process.env.E2E_DEVICE_CDP_URL ?? "http://127.0.0.1:9222")`.
- **Pick the page.** The one whose origin equals the constant `STAGING_ORIGIN = "https://stage--gamma-expense-tracker.netlify.app"`, written in `tests/support/device.ts` and read from nowhere else. No match → fail before the test with "Open the ExTrack PWA installed from <origin> on the phone, then rerun."
- **Guard.** `page.route("**/*")` aborts any main-frame navigation whose origin isn't `STAGING_ORIGIN`. This replaces the brief's "check before every destructive helper": a helper can only act on the page it is given, and that page can't leave staging. Subresource requests (fonts, the PostHog proxy) pass through.
- **Before the test.** Call CDP `Storage.clearDataForOrigin({ origin: STAGING_ORIGIN, storageTypes: "indexeddb,local_storage" })`, then navigate to `/`. The service worker and its cache stay, so the app is still "installed".
- **Harness.** Page-level routes and init scripts only (`installHarness(page)`). Never `context.route`, `context.addInitScript` or `context.setOffline`: the context is the owner's real Brave profile.
- **Journey.** `tests/e2e/pwa-device.spec.ts`, tagged `@device`, calls `runInstalledPwaJourney` from `tests/support/installed-pwa.ts`, the same journey the Brave and WebKit specs run. `InstalledPwaHandle` replaces its `isWebkit` flag with two flags:
  - `isStandaloneExpected`: true for Brave and the phone, false for WebKit;
  - `isOfflineReloadSupported`: true for Brave only, because the offline step calls `context.setOffline`, which is banned on the phone and broken in WebKit.
- **Evidence.** After the test, the fixture attaches `page.screenshot()` to the report. Playwright's automatic screenshot, video and trace don't apply to a page it didn't create.
- **Teardown.** It never closes the browser, context or page, so the PWA keeps running.
- **Known gap.** A phone-only bug outside this one journey goes unnoticed until it reaches a user.

## Alternatives Considered

Alternatives from the brainstorm (see [`concepts_brief.md`](./e2e-journey-catalog-review/concepts_brief.md), "Alternatives Weighed") and from drafting this document.

### What the suite checks and how it seeds

#### Alternative A: Pixel-by-pixel screenshot comparison

- **Pros**: Catches "passes but looks broken" without a person looking.
- **Cons**: Every intended UI change and every rebuild on another stack breaks every baseline. Baselines differ between macOS and the Linux runners.
- **Reason for Rejection**: Rejected by author: the UI is expected to change in a rebuild, and screenshots are for a person to look at before a release (`E2E_SHOTS=1`), not pass/fail checks.

#### Alternative B: `CHANGELOG.md` or `releaseNotes.ts` as the feature list, or a separate spec document

- **Pros**: Already written; no test renaming.
- **Cons**: Both list changes over time, not what the app does now. Features later changed or removed keep their old entries. A separate document drifts from the tests.
- **Reason for Rejection**: Rejected by author: test titles are the list, and `release-note` annotations plus `src/content/releaseNotes.test.ts` link each note to a test.

#### Alternative C: Seed every test through the app's import screen

- **Pros**: No test code knows the storage layer; a rebuild on SQLite needs no test changes for seeding.
- **Cons**: About 1–2 seconds more per seeded test [INFERENCE]. Import already has its own journeys.
- **Reason for Rejection**: Rejected by author: `tests/support/db.ts` stays. Gathering all storage access into one module is future work.

### When the suite runs

#### Alternative D: No end-to-end tests on PRs, only on staging

- **Pros**: Faster PRs, fewer CI minutes.
- **Cons**: A broken React or dependency upgrade is found only after it is on `main`.
- **Reason for Rejection**: Rejected by author: catching upgrade breakage before merge is the first goal.

#### Alternative E: Only `@smoke` on PRs

- **Pros**: Keeps PR time down as the suite grows.
- **Cons**: Lowers protection for no measured gain; the full suite ran in under 2 minutes.
- **Reason for Rejection**: Rejected by author after review. Splitting by engine (section 3), then `--shard`, handles growth.

#### Alternative F: End-to-end tests on release-please PRs

- **Pros**: A green check sits on the PR that ships.
- **Cons**: Those PRs change only `package.json` and `CHANGELOG.md`; their code already ran on its own PR and on staging.
- **Reason for Rejection**: Rejected by author.

#### Alternative G: Keep staging deploys to `feat`/`fix` commits, run only `@smoke` there

- **Pros**: No change to `update-staging.yml`; fewer Netlify builds.
- **Cons**: `refactor` and `chore(deps)` merges never reach staging, so a green staging run can belong to an older commit than the one about to ship.
- **Reason for Rejection**: Rejected by author: staging deploys every `main` push except the release commit and runs the full suite.

#### Alternative H: A required status check on the release PR

- **Pros**: The release can't merge unless staging passed.
- **Cons**: A required check must report on the PR's head commit, which is the release commit, never deployed to staging. The gate must read `e2e/staging` from the head commit's parent. When release-please updates the PR, the staging run for that parent has only just started, so the gate either waits in a polling job (every 30 seconds, up to 20 minutes) or relies on the staging run posting a second status onto the release PR. In both cases the repository ruleset must require `release-gate` on every PR to `main`, so ordinary PRs need a job that passes at once.
- **Reason for Rejection**: Rejected by author: the waiting job and the cross-workflow status are too much moving machinery for the risk. Before merging a release PR, the developer checks that `e2e/staging` is green on its base commit. Recorded as a known gap.

#### Alternative I: Wait for Netlify's own deploy of the `staging` branch

- **Pros**: Netlify keeps deploying staging as today; no Netlify secrets in GitHub.
- **Cons**: GitHub never learns when that deploy is live. Netlify posts commit statuses and checks only for pull-request deploys ([Netlify forum, December 2024](https://answers.netlify.com/t/netlify-github-checks-are-not-published-for-direct-commits/131255)), and its outgoing webhook can't send the auth header GitHub's API needs. The only way left is to bake the commit into the build (`/version.json`) and poll the live site every 15 seconds for up to 10 minutes.
- **Reason for Rejection**: Rejected by author: polling is more machinery than deploying from GitHub, and a GitHub-run deploy keeps the whole staging process readable in one place and makes leaving Netlify easier.

#### Alternative I2: CLI deploy with `--alias staging`, keeping the old URL

- **Pros**: No change to `tests/support/env.ts`, the phone's origin check or the installed staging PWA.
- **Cons**: The Netlify CLI docs warn against using a deployed branch's name as an alias; what Netlify serves at that address while the old branch deploy exists is undocumented.
- **Reason for Rejection**: Rejected by author: a new alias, `stage`, avoids the conflict.

#### Alternative J: Merge the two engine reports into one

- **Pros**: One report to open.
- **Cons**: A blob reporter, an artifact hand-off and a third job running `playwright merge-reports`.
- **Reason for Rejection**: Not adopted in this draft: two artifacts, one per engine, are enough for one developer.

### Which layouts and engines

#### Alternative K: Keep the suite at desktop size

- **Pros**: No changes; 128 tests already pass.
- **Cons**: PostHog shows 90% of app opens and 11 of 15 returning people on mobile; the suite tests the sidebar layout they never see.
- **Reason for Rejection**: Rejected by author.

#### Alternative L: Phone size only, no desktop tests

- **Pros**: Simplest project list.
- **Cons**: About 4 returning desktop people get a layout nothing tests.
- **Reason for Rejection**: Rejected by author: a small `@desktop` set keeps the sidebar, wide layout and wide tables covered.

#### Alternative M: Full suite at both desktop and phone size

- **Pros**: Both layouts fully covered.
- **Cons**: Doubles Chromium test time for a layout with about 10% of opens.
- **Reason for Rejection**: Rejected by author.

#### Alternative N: Full WebKit suite only on staging

- **Pros**: PR time unchanged.
- **Cons**: An iPhone-engine break is found only after merge; iOS Safari is the largest user group (239 of 493 opens).
- **Reason for Rejection**: Rejected by author: the full WebKit suite runs on every PR, in parallel with Chromium.

#### Alternative O: Only the WebKit installed-app journey

- **Pros**: Nothing new to keep green.
- **Cons**: An iPhone-engine break outside one journey reaches the largest user group unnoticed.
- **Reason for Rejection**: Rejected by author.

### Real Google

#### Alternative P: Sign in to Google with the test account's password in the automated browser

- **Pros**: Tests Google's sign-in and consent screens too.
- **Cons**: Google's bot detection blocks or challenges automated sign-in [INFERENCE]; the password would live in test code or secrets used by a browser.
- **Reason for Rejection**: Rejected by author.

#### Alternative Q: A saved, signed-in browser profile

- **Pros**: No password in tests; real consent screen.
- **Cons**: Google may still block the automated browser. `prompt: "consent"` (`src/lib/driveAuth.ts:67`) mints a new refresh token on every connect, which can silently invalidate older ones. It tests Google's screens rather than the app.
- **Reason for Rejection**: Rejected by author after review.

#### Alternative R: Give the browser the real refresh token and let refresh calls reach Google

- **Pros**: The app's real refresh request goes to Google.
- **Cons**: The real token sits in browser storage, in traces and in CI artifacts on a public repository. Only one route stands between Unlink and a real revoke.
- **Reason for Rejection**: Rejected by author after review: the browser only ever sees `rt-fake`; Node holds the real token.

#### Alternative S: Check the uploaded Drive file for a plain-text marker

- **Pros**: No second browser context.
- **Cons**: Backups are encrypted before upload (`createEncryptedBackupFile`, `src/hooks/useBackupAction.ts:29`).
- **Reason for Rejection**: Rejected by author after review: the file is downloaded and imported with the passphrase in a fresh context.

#### Alternative T: A mocking package such as MSW

- **Pros**: Mocks shared with unit tests.
- **Cons**: A new dependency; MSW's browser mode uses a service worker, which clashes with the app's own.
- **Reason for Rejection**: Rejected by author: Playwright's `page.route` already does this (`tests/support/mock-drive.ts`).

#### Alternative U: Drive Brave on the desktop for the Google tests

- **Pros**: Same browser as the developer's phone.
- **Cons**: One more browser to install and keep working for a test about Google's API, not Brave.
- **Reason for Rejection**: Rejected by author: Playwright's bundled Chromium.

### Phone

#### Alternative V: Run phone tests in CI on a self-hosted runner

- **Pros**: Phone checks on every merge.
- **Cons**: The Mac must stay on with the phone plugged in and run jobs from GitHub.
- **Reason for Rejection**: Rejected by author as overkill.

#### Alternative W: Separate device `test` export with shared journey functions

- **Pros**: Any extracted journey can run on the phone; shared fixtures stay untouched.
- **Cons**: Each journey must be pulled out of its spec into a function; the phone copy can drift.
- **Reason for Rejection**: Rejected by author: CI covers the phone layout on both engines, so the phone only needs the installed-app journey.

#### Alternative X: One shared `test` switched to the phone by a project option

- **Pros**: Tag any test `@device` to run it on the phone; one copy of each journey.
- **Cons**: Overrides Playwright's built-in `browser`, `context` and `page` fixtures in the file every spec imports. Mistakes show only when the phone is plugged in.
- **Reason for Rejection**: Rejected by author, for the same reason as Alternative W.

#### Alternative Y: Check the origin before every destructive helper

- **Pros**: The check sits next to each risky action.
- **Cons**: Every new helper must remember to call it; one forgotten call reaches production data.
- **Reason for Rejection**: Replaced during drafting: a route aborts any navigation away from `STAGING_ORIGIN`, so the only page a helper can act on is staging.

### Projects

#### Alternative Z: Exclude on-demand projects with `grepInvert` alone

- **Pros**: No conditional config.
- **Cons**: `playwright test` runs every project in the config, so `google-real` and `device` would run on PRs and fail for lack of a token or a phone.
- **Reason for Rejection**: Rejected by author after review: both projects are added to the config only when `E2E_GOOGLE_REAL=1` or `E2E_DEVICE=1` is set.

---

## Non-Functional Requirements

- **Secrets.** The Google refresh token, client ID and client secret live in `.env` (gitignored) and in repository secrets `E2E_GOOGLE_REFRESH_TOKEN`, `E2E_GOOGLE_CLIENT_ID`, `E2E_GOOGLE_CLIENT_SECRET`. Only Node-side test code reads them and it never logs them. The browser sees only `rt-fake` and a short-lived access token; the `google-real` project records no trace or video in CI. `NETLIFY_AUTH_TOKEN` and `NETLIFY_SITE_ID` are repository secrets (added 2026-11-30) used only by the `deploy` job.
- **Production data.** Nothing in this design reaches production except the existing manual `@smoke` run. The phone harness is pinned to `https://stage--gamma-expense-tracker.netlify.app` by a literal and a navigation guard.
- **PR time.** Measured locally: 53 s per engine for the full suite. The two engines run in parallel, so PR wall time stays about where it is today plus the WebKit job's setup [INFERENCE: CI runners are slower than the developer's Mac; measure on the first PR].
- **Rollback.** Every step is its own PR. Reverting the staging PR restores the branch-push deploy as long as the `staging` branch and its Netlify branch deploy haven't been removed, which is why those manual steps come last.

### Additional Resources

- Brainstorm brief and both review rounds: [`concepts_brief.md`](./e2e-journey-catalog-review/concepts_brief.md).
- PostHog, project 549317, last 90 days to 2026-11-28: device and browser breakdown quoted in Alternatives K–O.
- [Playwright locators](https://playwright.dev/docs/locators), [Playwright best practices](https://playwright.dev/docs/best-practices).
- [Netlify deploy notifications](https://docs.netlify.com/deploy/deploy-notifications/), [Netlify forum: checks only for PR deploys](https://answers.netlify.com/t/netlify-github-checks-are-not-published-for-direct-commits/131255), [Netlify CLI `deploy`](https://cli.netlify.com/commands/deploy/).

### Future Improvements

- **One storage-aware test module** (`seed()`, readiness wait, presets), so a storage swap such as IndexedDB → SQLite rewrites one file.
- **Replace `gotoApp`'s IndexedDB readiness poll** with an on-screen signal.
- **Restore from Google Drive** as an app feature; release note `1.5.0-drive-backup` already promises it.
- **Token-refresh network errors** delete saved Drive credentials (`src/lib/driveAuth.ts:157-161`); fix in the app.
- **Production deploys through the Netlify CLI**, like staging.
- **`display_mode` on `app_opened`** in `src/lib/telemetry.ts`, to learn how many users install the PWA.
- **Sharding** an engine job once it passes about 3 minutes of test time.

---

## Detailed Implementation Plan

Seven pull requests, in order. Each keeps CI green and is reviewable alone. Paths are relative to the repository root.

### PR 0: finish and merge `chore/e2e-pr-filter-lint-guard` (already pushed, no PR yet)

#### 1. `README.md` (Modify)

- **Type / Scope**: Documentation.
- **Proposed Changes**: The Testing section still names the deleted Chrome project. Change the install line to `bunx playwright install --with-deps chromium webkit`, and the `test:e2e` comment to "chromium-desktop + Brave/WebKit installed-PWA journeys". This was missed in commit `49137da`.

Then open the PR. The branch also carries the receipt-photo fix and backup test commits (`187b7d4`, `e7c7d44`, `d21ec6b`) and the brief (`717c91f`). `docs/features/designs/e2e-journey-catalog-review/design_draft.md` is committed with the finished design, not in this PR.

### PR 1: evidence and deletions

#### 2. `playwright.config.ts` (Modify)

- **Type / Scope**: Test configuration.
- **Proposed Changes**: `use.trace: "retain-on-failure"`; `use.screenshot: process.env.E2E_SHOTS ? "on" : "only-on-failure"`; `use.video: process.env.E2E_VIDEO ? "on" : "retain-on-failure"`; local `reporter: [["list"], ["html", { open: "never" }]]`. CI reporter unchanged.

#### 3. `tests/e2e/storage-persistence.spec.ts` (Delete)

- **Type / Scope**: E2E test.
- **Proposed Changes**: Delete. `seedExpenses` ends with `page.reload()` (`tests/support/db.ts:95`), so every seeded test proves data survives a reload; `sw-update.spec.ts:30-40` proves it across an update. Remove the file from the lint exemption list in `vite.config.ts` if present (it isn't today).

#### 4. `tests/e2e/pwa.spec.ts` (Modify)

- **Type / Scope**: E2E test.
- **Proposed Changes**: Delete "service worker registers" (lines 8-15). The offline-reload test in the same file calls `navigator.serviceWorker.ready` and reloads under the worker, and the installed-app journey asserts at least one registration.

#### 5. `README.md` (Modify)

- **Type / Scope**: Documentation.
- **Proposed Changes**: Document `E2E_SHOTS=1` and `E2E_VIDEO=1`, and that `playwright-report/` is now written locally (`bunx playwright show-report`).

### PR 2: release-note catalog

#### 6. `tests/e2e/untested-release-notes.ts` (Create)

- **Type / Scope**: Test data (not a spec).
- **Proposed Changes**: `export const UNTESTED_RELEASE_NOTES: { id: string; reason: string }[]` with `1.3.1-faster-screens` (speed, not behavior), `1.5.0-encrypted-backups` (replaced by `1.10.0-export-plain-only`), `1.0.1-ios-home-screen` (needs a real iPhone), `1.1.0-long-descriptions` and `1.5.1-long-passphrase` (layout only; checked with `E2E_SHOTS=1` before releases).

#### 7. `src/content/releaseNotes.test.ts` (Create)

- **Type / Scope**: Vitest unit test (runs in `vp test`).
- **Proposed Changes**: Reads every `tests/e2e/*.spec.ts` as text with `node:fs`, collects ids matching `type: "release-note", description: "<id>"`, imports `UNTESTED_RELEASE_NOTES` and the release notes. Three assertions: every note id is annotated or untested; every annotated id exists; no id is both. Failure messages list the offending ids.

#### 8. Existing spec files (Modify): annotations

- **Type / Scope**: E2E tests.
- **Proposed Changes**: For each of the 33 entries in `src/content/releaseNotes.ts`, add `{ annotation: { type: "release-note", description: "<id>" } }` to the test that proves it (several annotations per test allowed, as an array). Where a test is annotated, rename its title to `user can <goal>` in the same edit. No other changes to those tests.

#### 9. Spec files owning the known gaps (Modify): `test.fixme` placeholders

- **Type / Scope**: E2E tests.
- **Proposed Changes**: Add annotated `test.fixme("user can …", …, async () => {})` entries:
  - `tests/e2e/expense-crud.spec.ts`: `1.4.0-description-suggestions` ("user can pick a past description from suggestions"); `1.0.2-duplicate-save` ("user can't save the same expense twice by tapping Save twice").
  - `tests/e2e/whats-new.spec.ts`: `1.8.0-whats-new` reopen path ("user can reopen What's New from Settings").
  - `tests/e2e/data-management.spec.ts`: `1.10.0-smaller-backups` ("user can restore a backup made before 1.10.0", using `tests/fixtures/backup-v1.extrack`).
  - `tests/e2e/backup-reminder.spec.ts`: `1.5.0-backup-reminders` ("user is reminded weekly" and "user is reminded monthly").

  Any further gaps found while annotating get a placeholder the same way.

#### 10. `AGENTS.md` (Modify)

- **Type / Scope**: Agent rules.
- **Proposed Changes**: Under "Release notes", add: "Every entry also needs a journey test (or `test.fixme`) carrying `{ type: "release-note", description: "<id>" }`, or an entry in `tests/e2e/untested-release-notes.ts` with a reason. `src/content/releaseNotes.test.ts` enforces this. New or reworded test titles read `user can <goal>`."

### PR 3: phone size on both engines

#### 11. `playwright.config.ts` (Modify)

- **Type / Scope**: Test configuration.
- **Proposed Changes**: Projects as in Technical Plan section 3: `chromium-mobile` (`devices["Pixel 5"]`), `webkit-mobile` (`devices["iPhone 14"]`), `chromium-desktop` (`devices["Desktop Chrome"]`, `grep: /@desktop/`), `brave-mobile-pwa` (`grep: /@standalone/`), `webkit-mobile-pwa` (`grep: /@webkit/`). Remove the file-name `testMatch`/`testIgnore` rules.

#### 12. `tests/e2e/pwa-standalone-brave.spec.ts`, `tests/e2e/pwa-webkit-mobile.spec.ts` (Modify)

- **Type / Scope**: E2E tests.
- **Proposed Changes**: Add `{ tag: "@standalone" }` and `{ tag: "@webkit" }` respectively.

#### 13. `tests/e2e/home.spec.ts` (Modify)

- **Type / Scope**: E2E tests.
- **Proposed Changes**: Tag "sidebar Add Expense navigates to /add and no FAB exists" `@desktop`. Add `@desktop` "user can reach every section from the sidebar" (Home, Categories, Analysis, Settings). Add a phone-size "user can add an expense from the floating button" (FAB visible, tap opens `/add`).

#### 14. `tests/e2e/bulk-add.spec.ts` (Modify)

- **Type / Scope**: E2E test.
- **Proposed Changes**: Find why "two blocks on two dates save in one atomic pass" times out at Pixel 5 size (run with `--project chromium-mobile --trace on`). If the test targets an element that is off-screen or hidden on the phone layout, change the locator or scroll. If the app's bulk-add screen is broken at phone size, fix it in `src/` and add a release note (`fix`, next patch version).

#### 15. `tests/support/app.ts` and/or `tests/support/db.ts` (Modify)

- **Type / Scope**: Test support.
- **Proposed Changes**: Fix the WebKit `seedExpenses: no category named …` failure (9 tests). Start with a trace of one failing `data-management` test on `webkit-mobile`; the likely cause is `gotoApp`'s readiness poll resolving before the categories transaction commits, or `seedExpenses` opening its own IndexedDB connection before Dexie's upgrade finishes [INFERENCE]. The fix stays inside `tests/support/`.

#### 16. `tests/e2e/pwa.spec.ts` (Modify)

- **Type / Scope**: E2E test.
- **Proposed Changes**: Tag "offline reload still renders the shell via the Workbox precache" `@webkit-skip`, with a comment pointing to the WebKit limitation documented in `tests/support/installed-pwa.ts:51-60`.

#### 17. `tests/e2e/expense-crud.spec.ts`, `tests/e2e/receipt-photo.spec.ts` (Modify), possibly `src/` (Modify)

- **Type / Scope**: E2E tests; app code only if a real bug is found.
- **Proposed Changes**: Investigate "a cleared time is rejected" (`expense-crud.spec.ts:188`; WebKit's `type="time"` input may ignore `fill("")`) and "Photo that fits only at the floor is stored at 1200 px" (`receipt-photo.spec.ts:93`; its byte sizes were measured on Chromium's JPEG encoder). For each: if WebKit's driver can't perform the step, tag `@webkit-skip` with the reason; if Safari users would hit the same failure, fix the app (`src/db/recordSchemas.ts` or the add-expense form for time; `src/lib/receiptPhoto.ts` for photos) and add a release note. A test may not be tagged before the cause is known.

#### 18. `.github/actions/e2e-setup/action.yml` (Modify)

- **Type / Scope**: CI composite action.
- **Proposed Changes**: Inputs `browsers` (default `chromium webkit`) and `isBraveNeeded` (default `"true"`). The Brave step runs only when `isBraveNeeded == 'true'`; the install step runs `vp exec playwright install --with-deps ${{ inputs.browsers }}`.

#### 19. `.github/workflows/e2e.yml` (Modify)

- **Type / Scope**: CI workflow.
- **Proposed Changes**: The `local` job gets `strategy: { fail-fast: false, matrix: { include: [ { engine: chromium, projects: "--project chromium-mobile --project chromium-desktop --project brave-mobile-pwa", browsers: chromium, isBraveNeeded: "true" }, { engine: webkit, projects: "--project webkit-mobile --project webkit-mobile-pwa", browsers: webkit, isBraveNeeded: "false" } ] } }`. It runs `vp exec playwright test ${{ matrix.projects }}` and uploads `playwright-report-local-${{ matrix.engine }}`.

#### 20. `vite.config.ts` (Modify, only if needed)

- **Type / Scope**: Lint configuration.
- **Proposed Changes**: None expected. If file 15's fix moves storage access into a spec, it goes into `tests/support/` instead; the exemption list may only shrink.

#### 21. `README.md` (Modify)

- **Type / Scope**: Documentation.
- **Proposed Changes**: New project list, the `@desktop`, `@webkit-skip` and `@chromium-skip` tags and when they are allowed.

### PR 4: staging deploy from GitHub

#### 22. `.github/workflows/update-staging.yml` (Modify)

- **Type / Scope**: CI workflow.
- **Proposed Changes**:
  - Trigger condition `github.event_name == 'workflow_dispatch' || !startsWith(github.event.head_commit.message, 'chore(main): release')`; `concurrency: { group: update-staging, cancel-in-progress: true }`; workflow `permissions: { contents: read }`; delete the "workaround" header comment.
  - Job `deploy` (`permissions: { contents: read, statuses: write }`): checkout; `voidzero-dev/setup-vp` as in `pr-checks.yml`; post status `e2e/staging` = `pending`; run `npx -y netlify-cli@27 deploy --build --context branch:staging --alias stage --site "$NETLIFY_SITE_ID" --auth "$NETLIFY_AUTH_TOKEN" --message "$GITHUB_SHA"`; on failure post `e2e/staging` = `error`, "staging deploy failed".
  - Job `e2e`: `needs: deploy`, `uses: ./.github/workflows/e2e.yml`, `with: { environment: staging, sha: ${{ github.sha }} }`, `permissions: { contents: read, statuses: write }`, secrets passed by name (Google secrets added in PR 5; until then the `google-real` job is absent).

#### 23. `.github/workflows/e2e.yml` (Modify)

- **Type / Scope**: CI workflow.
- **Proposed Changes**: Input `sha` (string, optional) for both `workflow_dispatch` and `workflow_call`. Split today's `deployed` job: `production` (`if: inputs.environment == 'production'`, unchanged `--grep @smoke`); `staging-suite` (`if: inputs.environment == 'staging'`, same engine matrix as `local`, `E2E_ENV=staging`, checkout at `inputs.sha || github.sha`); `report` (`needs: [staging-suite]`, `if: always() && inputs.sha != ''`, posts `e2e/staging` = `success` if every needed job succeeded, else `failure`, with `target_url` set to the run URL, using `gh api repos/${{ github.repository }}/statuses/<sha>`).

#### 24. `tests/support/env.ts` (Modify)

- **Type / Scope**: Test support.
- **Proposed Changes**: `staging: "https://stage--gamma-expense-tracker.netlify.app"`.

#### 25. Specs that fail against staging (Modify)

- **Type / Scope**: E2E tests.
- **Proposed Changes**: After the first staging run, each failing test gets either a fix (if it depends on the local preview server by accident) or `test.skip(isDeployed, "<reason>")` (if it needs mocks that only make sense locally), the pattern `drive-oauth.spec.ts:51` uses. Listed in the PR description.

#### 26. `README.md` (Modify)

- **Type / Scope**: Documentation.
- **Proposed Changes**: Replace "Testing a branch on staging" (it describes the force-push) with `gh workflow run update-staging.yml --ref <branch>`, which now deploys that branch with the CLI and runs the suite. State the new staging URL and the manual release check: `e2e/staging` green on the release PR's base commit.

**Manual steps after PR 4 is green on its first `main` run, in this order:** confirm the Netlify variables scoped to the `staging` branch are present; turn off Netlify branch deploys for `staging`; `git push origin --delete staging`; reinstall the staging PWA on the phone from `https://stage--gamma-expense-tracker.netlify.app`.

### PR 5: real Google

#### 27. `tests/support/real-google.ts` (Create)

- **Type / Scope**: Test support (Node).
- **Proposed Changes**: Reads `E2E_GOOGLE_REFRESH_TOKEN`, `E2E_GOOGLE_CLIENT_ID`, `E2E_GOOGLE_CLIENT_SECRET` from `process.env`. `playwright.config.ts` loads `.env` with `process.loadEnvFile(".env")` when the file exists; Node 24 (`.node-version`) provides it, so no new dependency. Exports `getAccessToken(): Promise<string>`, `installRealGoogle(page: Page): Promise<void>`, `deleteBackupFolders(): Promise<void>`, `downloadNewestBackup(): Promise<Buffer>`, behaving as in Technical Plan section 5. No logging of any token.

#### 28. `tests/e2e/drive-backup-real.spec.ts` (Create)

- **Type / Scope**: E2E test, tag `@google-real`, annotation `1.5.0-drive-backup`.
- **Proposed Changes**: "user can back up to Google Drive and restore the file on a new device", the nine steps in Technical Plan section 5. Uses `tests/support/fixtures.ts`'s `test`; the second context is created with `browser.newContext()` plus `installHarness`.

#### 29. `playwright.config.ts` (Modify)

- **Type / Scope**: Test configuration.
- **Proposed Changes**: `process.loadEnvFile` call (file 27). Append the `google-real` project (Pixel 5, `grep: /@google-real/`, `use.trace` and `use.video` `"off"` when `CI` is set) only when `E2E_GOOGLE_REAL` is set. Add `@google-real` to the `grepInvert` of `chromium-mobile` and `webkit-mobile`.

#### 30. `package.json` (Modify)

- **Type / Scope**: Scripts.
- **Proposed Changes**: `"test:e2e:google": "E2E_GOOGLE_REAL=1 playwright test --project google-real --workers=1"`.

#### 31. `.github/workflows/e2e.yml` (Modify)

- **Type / Scope**: CI workflow.
- **Proposed Changes**: `workflow_call.secrets` for the three Google secrets (required: false). Job `google-real` (`if: inputs.environment == 'staging'`, `concurrency: { group: google-test-account, cancel-in-progress: false }`, chromium only, `E2E_ENV=staging`, `E2E_GOOGLE_REAL=1`, `--project google-real --workers=1`). `report` needs `[staging-suite, google-real]`.

#### 32. `.github/workflows/update-staging.yml` (Modify)

- **Type / Scope**: CI workflow.
- **Proposed Changes**: Pass the three Google secrets by name to the `e2e` job.

#### 33. `README.md` (Modify)

- **Type / Scope**: Documentation.
- **Proposed Changes**: How to create the refresh token without new tooling: run `bun run dev`, connect Drive with the test account on `http://localhost:3000`, copy `refreshToken` from DevTools → Application → IndexedDB → `expense-tracker-drive` → `credentials` → `creds`, then clear that site's data (never click Unlink, which revokes the token). Put the three values in `.env` and in repository secrets (`gh secret set E2E_GOOGLE_REFRESH_TOKEN --repo gammaSpeck/expense-tracker`, same for the other two). The client ID and secret must match the ones in Netlify's `staging` variables. Note the manual pre-release check of Google's consent screen and a real revoke with a second, personal account.

### PR 6: phone

#### 34. `tests/support/device.ts` (Create)

- **Type / Scope**: Test support.
- **Proposed Changes**: `STAGING_ORIGIN` literal; a `test` extended from `@playwright/test` with a `devicePage` fixture that attaches over CDP, picks the staging page, installs the navigation guard and `installHarness(page)`, clears origin storage via a CDP session, navigates to `/`, and after the test attaches `page.screenshot()` and never closes anything. Exports `test` and `expect`.

#### 35. `tests/e2e/pwa-device.spec.ts` (Create)

- **Type / Scope**: E2E test, tag `@device`.
- **Proposed Changes**: "user can add an expense in the installed app on the phone": builds an `InstalledPwaHandle` from `devicePage` (`isStandaloneExpected: true`, `isOfflineReloadSupported: false`) and calls `runInstalledPwaJourney`.

#### 36. `tests/support/installed-pwa.ts` (Modify)

- **Type / Scope**: Test support.
- **Proposed Changes**: Replace `isWebkit` with `isStandaloneExpected` and `isOfflineReloadSupported` in `InstalledPwaHandle` and in `runInstalledPwaJourney`'s two branches. `launchChromiumInstalledPwa` returns `true, true`; `launchWebkitInstalledPwa` returns `false, false`.

#### 37. `playwright.config.ts` (Modify)

- **Type / Scope**: Test configuration.
- **Proposed Changes**: Append the `device` project (`grep: /@device/`, `use.baseURL: "https://stage--gamma-expense-tracker.netlify.app"`) only when `E2E_DEVICE` is set; add `@device` to every other project's `grepInvert`.

#### 38. `package.json` (Modify)

- **Type / Scope**: Scripts.
- **Proposed Changes**: `"test:e2e:device": "adb forward tcp:9222 localabstract:chrome_devtools_remote && E2E_ENV=staging E2E_DEVICE=1 playwright test --project device --workers=1"`.

#### 39. `README.md` (Modify)

- **Type / Scope**: Documentation.
- **Proposed Changes**: Phone runbook: USB debugging on, "File transfer" USB mode (MIDI mode hides ADB), staging PWA installed from Brave and open, phone unlocked, then `bun run test:e2e:device`.

### Verification Plan

- **Compilation/Build**: `bun run build` on every PR.
- **Unit Tests**: `bun run test` (Vitest). From PR 2, `src/content/releaseNotes.test.ts` must pass; check it fails when one annotation is removed (local, not committed).
- **Static Analysis & Linting**: `bun run check` and `bun run lint` on every PR; the e2e storage guard must stay green without growing its exemption list.
- **E2E, every PR**: the `chromium` and `webkit` matrix jobs green. PR 1: a deliberately failing local test leaves a trace in `playwright-report/`. PR 3: `playwright test --list --project chromium-mobile --project chromium-desktop` shows `@desktop` tests only under `chromium-desktop`; no test tagged `@webkit-skip` without a reason comment.
- **E2E, staging (PR 4)**: the first `main` run deploys to `stage--…`, `security-headers.spec.ts` passes there (proves `netlify.toml` headers apply to CLI deploys), and `e2e/staging` appears on the commit with a link to the run. Then `gh workflow run update-staging.yml --ref <branch>` once, to confirm manual dispatch works.
- **Real Google (PR 5)**: `bun run test:e2e:google` passes locally; after it, the stored token still works (run it twice); the HTML report from a CI run contains no `refresh_token` value (`grep` the downloaded artifact for the first 8 characters of the real token).
- **Phone (PR 6)**: `bun run test:e2e:device` passes with the staging PWA open; with only the production PWA open it stops with the "Open the ExTrack PWA installed from …" message and the production app's data is unchanged.
- **Coverage requirement**: every release-note id annotated, `fixme`, or listed as untested (enforced by file 7). No percentage target.

---

_Drafted with EGM_
