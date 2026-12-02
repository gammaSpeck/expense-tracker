# Goldfish Review Report: Stage 7 (Critic Review)

**Target:** `docs/features/designs/e2e-journey-catalog.md` (`1-509`, FeatureRange)
**Standards:** `feature-spec-standard.md` (`egm-design`, `egm-structural`); none (`egm-style`)

## Reviewer Status

| Reviewer         | Status    |
| ---------------- | --------- |
| `egm-design`     | completed |
| `egm-structural` | completed |
| `egm-style`      | completed |

## Prioritized Findings (Blockers -> Major -> Nits)

No Blockers.

### D1. The Netlify token is exposed to build-time dependency code and can deploy production - Severity: Major

- **Reviewer Lens:** `egm-design`
- **Affected Scope:** §4 (233–235); NFR Secrets (486)
- **Discrepancy Description:** `netlify deploy --build --auth $NETLIFY_AUTH_TOKEN` runs `bun run build`, so every Vite plugin and dependency runs in the same process tree as the token. This happens on every push to `main`, including merged Dependabot bumps. The token is scoped to the same site as production, so it can run `--prod`. Line 486 says the token is used "only by the deploy job", but the risk sits inside that job.
- **Rationale & Recommendation:** Build in a step that has no token, then run `netlify deploy --no-build --dir dist --alias stage` in a separate step that holds the token. The `VITE_*` values end up in the public bundle anyway, so they can live in GitHub variables. That removes the reason line 234 gives for keeping environment variables in Netlify. Pin the exact `netlify-cli` version, not only the major.

### D2. Nothing checks which Google account the Drive delete helper is using - Severity: Major

- **Reviewer Lens:** `egm-design`
- **Affected Scope:** §5 (265–267, 279)
- **Discrepancy Description:** `deleteBackupFolders()` removes every backup folder the OAuth client created. If staging and production share that client [INFERENCE], a wrong refresh token pasted into `E2E_GOOGLE_REFRESH_TOKEN` could delete the developer's real backups. The phone has a hard-coded origin guard; the Drive side has no equivalent.
- **Rationale & Recommendation:** After `getAccessToken()`, read the account email from Google's userinfo endpoint. Abort before any delete unless it equals a hard-coded test-account email.

### D3. The phone navigation guard can be bypassed, which would turn off production backup reminders - Severity: Major

- **Reviewer Lens:** `egm-design` (repeats Stage 5 IC3)
- **Affected Scope:** §7 (294–296); Alternative Y (468–472)
- **Discrepancy Description:** Playwright's types say `route` "will not intercept requests intercepted by Service Worker" (`playwright-core/types/types.d.ts:10343`). If the guard misses a navigation, `installHarness(page)`'s init script writes `reminderSchedule: "never"` into production `localStorage` (`tests/support/app.ts:62-74`). Production backup reminders would stop with no visible sign.
- **Rationale & Recommendation:** On the phone, the init script does nothing unless `location.origin === STAGING_ORIGIN`. A `framenavigated` listener fails the run on any other main-frame origin. The route stays as a second layer.

### D4. The phone's debugging port stays open with no authentication - Severity: Major

- **Reviewer Lens:** `egm-design`
- **Affected Scope:** §3 (188)
- **Discrepancy Description:** `adb forward tcp:9222 …` is never removed. While it lasts, any local process can take control of the owner's personal Brave profile on the phone.
- **Rationale & Recommendation:** Remove the forward when the run exits (`trap 'adb forward --remove tcp:9222' EXIT`, or in a global teardown).

### D5. A job in the reusable `e2e.yml` that needs `statuses: write` would likely break PR Checks - Severity: Major

- **Reviewer Lens:** `egm-design`
- **Affected Scope:** §4 (230, 239–240)
- **Discrepancy Description:** `pr-checks.yml` also calls `e2e.yml`, and its `e2e` job grants nothing. GitHub checks a called workflow's job permissions when the run starts, even for jobs that would be skipped [INFERENCE]. Every PR's end-to-end run could then fail to start.
- **Rationale & Recommendation:** Grant `statuses: write` in `pr-checks.yml` too, or post the status from `update-staging.yml`. Declare the three Google secrets with `required: false`. See also Stage 5 Z1, which proposes dropping the custom status altogether.

### D6. The design can't detect the OAuth client breakage that Problem 4 promises to catch - Severity: Major

- **Reviewer Lens:** `egm-design` (relates to Stage 5 Z4)
- **Affected Scope:** Problem 4 (41); §5 (264, 278–279)
- **Discrepancy Description:** The auth page and the code exchange are both intercepted, and Node refreshes tokens with its own client. A staging build with an empty or wrong `VITE_GOOGLE_CLOUD_DRIVE_OAUTH2_CLIENT_ID` would still pass.
- **Rationale & Recommendation:** In the routes, assert that `client_id` is not empty and equals `E2E_GOOGLE_CLIENT_ID`. Otherwise, state the gap in Problem 4.

### D7. Credential problems and Google outages turn `e2e/staging` red, the same as an app bug - Severity: Major

- **Reviewer Lens:** `egm-design` (relates to Stage 5 Z4)
- **Affected Scope:** Goal 5; §4 (230); §5 (280)
- **Discrepancy Description:** `google-real` feeds the single release signal. A revoked token, a Google outage or a collision with a local run makes it `failure`, the same result as an app bug.
- **Rationale & Recommendation:** Post a separate `e2e/google-real` status, or at least report `invalid_grant` as `error`.

### D11 / S2. There is no Risks & Mitigations section - Severity: Major

- **Reviewer Lens:** `egm-design`, `egm-structural`
- **Affected Scope:** Whole FeatureRange. The accepted risks are spread across lines 153, 236, 280, 302, 358 and 488.
- **Discrepancy Description:** The standard requires failure modes, security implications and limits to be called out explicitly. NFR covers only secrets, production data, PR time and rollback.
- **Rationale & Recommendation:** Add a Risks & Mitigations section. Cover D1–D7 and the scattered "accepted" and "known gap" items, each with its mitigation or with an explicit acceptance.

### S3 / ST8. Several rejections give no reason, and almost all are credited to the author - Severity: Major

- **Reviewer Lens:** `egm-structural`, `egm-style`
- **Affected Scope:** Alternatives F (346), K (384), M (396), O (408), P (416), Q (422); attribution across A–Z
- **Discrepancy Description:** Six Reason fields say only "Rejected by author" or "Rejected by author after review"; the actual reason appears only under Cons. 24 of the 27 entries repeat the same prefix, and none links its source.
- **Rationale & Recommendation:** Put the deciding trade-off in each Reason field. State the attribution once at the top of the section, or link the brief's review rounds.

### S1. Additional Resources and Future Improvements are nested under NFR - Severity: Major

- **Reviewer Lens:** `egm-structural`
- **Affected Scope:** 484, 491, 498
- **Discrepancy Description:** Both headings are H3 under `## Non-Functional Requirements`, so the outline treats them as part of NFR.
- **Rationale & Recommendation:** Make both H2.

### ST1. The document wrongly says Playwright has no per-project worker limit - Severity: Major

- **Reviewer Lens:** `egm-style`
- **Affected Scope:** §3 (186)
- **Discrepancy Description:** The installed Playwright 1.63.0 documents `testProject.workers` (`node_modules/playwright/types/test.d.ts:722-757`).
- **Rationale & Recommendation:** CALIBRATE. Set `workers: 1` on the `google-real` and `device` projects and remove the sentence.

### ST2 / D9. The claim "never a false pass" is not supported - Severity: Major

- **Reviewer Lens:** `egm-style`, `egm-design`
- **Affected Scope:** Goal 2 (51); §2 (147–153); §5 (266)
- **Discrepancy Description:** The text scan can't tell whether a test passes. It counts annotations in comments and on `test.skip`, and it counts tests that only run on demand: `1.5.0-drive-backup` appears only on `@google-real`. It can also miss an id that is both annotated and listed as untested.
- **Rationale & Recommendation:** CALIBRATE. Goal 2 should say "an annotated test". Line 153 should list the blind spots instead of the claim. Optionally strip comments before matching, and require at least one annotation for each note in a spec that runs on PRs.

### ST3. "53 s for the full suite" overstates what was measured - Severity: Major

- **Reviewer Lens:** `egm-style`
- **Affected Scope:** NFR PR time (488)
- **Discrepancy Description:** The measurement covered 128 tests, excluded the installed-app specs and `chromium-desktop`, used a throwaway config, and had 15 failures.
- **Rationale & Recommendation:** CALIBRATE. State exactly what was measured.

### ST4. The phone-safety claims are absolute - Severity: Major

- **Reviewer Lens:** `egm-style`
- **Affected Scope:** Overview (22) "without any risk"; NFR (487)
- **Discrepancy Description:** The guard covers main-frame navigations only. §7 itself lists a known gap, and D3 describes a bypass.
- **Rationale & Recommendation:** CALIBRATE. Name the controls instead of promising zero risk.

### D8 / ST5. "Returns once the deploy is live" has no source, and tests run against a shared alias - Severity: Nit

- **Reviewer Lens:** `egm-design`, `egm-style`; also Stage 6 C5 and Stage 5 IC2
- **Affected Scope:** 45, 59, 224, 233
- **Discrepancy Description:** The saved CLI page mentions only a `timeout` flag "to wait for deployment to finish". It doesn't say the deploy is live at the alias when the command returns. Line 45 still says "wait until staging serves". A branch dispatch can re-point the alias while a test run is in progress.
- **Rationale & Recommendation:** Use `--json` and run the tests against the returned deploy-specific `deploy_url`. Fix line 45 to match.

### D10. Alternative F's premise is wrong: the release commit changes app behavior - Severity: Nit

- **Reviewer Lens:** `egm-design`
- **Affected Scope:** Alternative F (342–346)
- **Discrepancy Description:** The version in `package.json` becomes `__APP_VERSION__` (`vite.config.ts:67`), which `selectVisibleNotes` uses to filter What's New notes in production (`src/lib/whatsNew.ts:36-37`). That production behavior is never tested before it ships.
- **Rationale & Recommendation:** Correct the Cons, or add the manual production `@smoke` run to the release checklist.

### D12. The Google access token isn't masked in public CI logs - Severity: Nit

- **Reviewer Lens:** `egm-design`
- **Affected Scope:** §5 (263, 277); NFR (486)
- **Discrepancy Description:** The access token Node fetches at run time is not a registered secret, so an error that echoes request headers would print it in full.
- **Rationale & Recommendation:** In CI, have `getAccessToken()` emit `::add-mask::<token>`.

### S4. "Open Questions: None" conflicts with work the body still leaves open - Severity: Nit

- **Reviewer Lens:** `egm-structural`
- **Affected Scope:** 82 vs 200, 201, 203, 242, 488
- **Discrepancy Description:** The body still has open items: the bulk-add cause, the WebKit seeding inference, the two WebKit tests to investigate, staging-only test failures, and CI timing.
- **Rationale & Recommendation:** List them under Open Questions, each with the step that resolves it.

### S5. The Netlify secrets are both done and still to do - Severity: Nit

- **Reviewer Lens:** `egm-structural`; also Stage 6 C10
- **Affected Scope:** 235 vs 486
- **Discrepancy Description:** Line 235 lists adding the secrets as a step still to come; line 486 says they were added on 2026-11-30.
- **Rationale & Recommendation:** Use one state in both places: done.

### S6. The Overview says the phone runs several journeys - Severity: Nit

- **Reviewer Lens:** `egm-structural`
- **Affected Scope:** 22 vs 62, 290
- **Discrepancy Description:** The Overview says "selected journeys"; §7 says the installed-app journey only.
- **Rationale & Recommendation:** Change it to "the installed-app journey".

### S7 / ST9. A solution paragraph sits in the Problem section, and content repeats - Severity: Nit

- **Reviewer Lens:** `egm-structural`, `egm-style`
- **Affected Scope:** 45; Non-Goals 69, 76, 77 vs Future Improvements 500–506; sharding at 76, 215, 506; 58 vs 286; 213
- **Discrepancy Description:** The one-paragraph solution repeats the Overview and Goals. Non-Goals duplicate Future Improvements, sharding is described three times, and Goal 4 duplicates §6. Line 213 reads as if it contradicts itself.
- **Rationale & Recommendation:** Move or delete line 45, make the Non-Goals one-line pointers, and rewrite line 213.

### S8 / ST6. Drafting history is mixed into the specification - Severity: Nit

- **Reviewer Lens:** `egm-structural`, `egm-style`
- **Affected Scope:** 82, 286, 294, 376, 422, 428, 434, 472, 480
- **Discrepancy Description:** Phrases such as "corrected during drafting", "Replaced during drafting", "after review", "This replaces the brief's…" and "Not adopted in this draft" describe how the document was written. §6 Deletions also lists an item that isn't deleted.
- **Rationale & Recommendation:** DROP. Keep only the current decisions; the history lives in `concepts_brief.md`.

### S9. Lettering, ordering and labels are inconsistent - Severity: Nit

- **Reviewer Lens:** `egm-structural`
- **Affected Scope:** 304–480; 7, 482, 508
- **Discrepancy Description:** The "I2" label breaks the lettering, the alternative groups don't follow the Technical Plan's order, J uses different wording from the rest, and the `---` rules are used inconsistently.
- **Rationale & Recommendation:** Re-letter the alternatives, put the groups in Technical Plan order, use one wording, and use the rules consistently.

### S10. Formatting gaps in the Technical Plan - Severity: Nit

- **Reviewer Lens:** `egm-structural`
- **Affected Scope:** 173–182, 211–212, 64
- **Discrepancy Description:**
  - The `device` row in the project tree has no grep pattern, and the columns don't align.
  - A table runs straight into a list with no blank line between them.
  - Goal 10 has no Technical Plan note.
  - Goals 1, 3, 4 and 10 have no CUJ.
- **Rationale & Recommendation:** Add `/@device/`, the missing blank line, and a note for Goal 10.

### ST7. Subjective judgments instead of stated costs - Severity: Nit

- **Reviewer Lens:** `egm-style`
- **Affected Scope:** 41 "naive", 43 "the obvious way", 358, 364, 454 "overkill", 214/376 "enough for one developer"
- **Discrepancy Description:** These words judge the options without saying what they cost.
- **Rationale & Recommendation:** Replace each with the concrete cost already stated nearby.

### ST10. Evidence that is unlabelled or overstated - Severity: Nit

- **Reviewer Lens:** `egm-style`
- **Affected Scope:** 16, 34, 201
- **Discrepancy Description:** "Under 2 minutes" was reported by the author but isn't labelled as such. "The tests prove it" claims more than the tests show. Line 201 marks the cause as [INFERENCE] but then prescribes the fix as settled.
- **Rationale & Recommendation:** CALIBRATE each one.

**Severity breakdown:** 0 Blocker, 14 Major, 11 Nit (after merging duplicates).
