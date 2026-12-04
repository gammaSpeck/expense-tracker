Status: resolved (R1–R24 applied 2026-12-04; decision A: A1, residual release-merge race accepted by the author as low-likelihood; inventive-catalyst not run)

# Re-audit Consolidated Report: e2e-journey-catalog

**Target:** `docs/features/designs/e2e-journey-catalog.md` (920 lines, commit `7740839`)
**Inputs:**

- `reaudit_zoom_out_report.md`
- `reaudit_comprehension_report.md`
- `reaudit_critic_report.md`
- `reaudit_intermediate_zoom_out_report.md`
- `reaudit_implementation_readiness_report.md`

**Not run:** `egm-inventive-catalyst` (Stage 5) hit a 429 rate limit with retry-after of about 2.2 h. It gets one retry, then is left out.

## Blocker

| ID  | Finding                                                                                  | Sources | Proposed fix                                 |
| --- | ---------------------------------------------------------------------------------------- | ------- | -------------------------------------------- |
| R1  | The `client_id` assertion fails on every PR. The CI build has no `VITE_GOOGLE_*` values. | CD1     | Assert only when `isDeployed` (item 26, §5). |

## Major: defects in the decided mechanisms

| ID  | Finding                                                                                                                                                                                                                                            | Sources                     | Proposed fix                                                                                                                                                            |
| --- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R2  | The release commit's `update-staging` run cancels the parent's run. `report` then marks the parent `error` "superseded" and the release commit `error` "deploy failed", so the gate refuses every release that was merged before staging finished. | Z1, C1, D1, IR-1, IR-2, CD4 | **Author decision A** (below).                                                                                                                                          |
| R3  | `deploy_url` with `--alias` is probably the shared `stage--` URL, so a concurrent deploy can change what is under test.                                                                                                                            | Z3, D2, IR-4, C3            | Test `https://<deploy_id>--gamma-expense-tracker.netlify.app` (`jq -re`). Add one README sentence: "`stage--` holds whichever deploy finished last; CI never tests it". |
| R4  | `E2E_BASE_URL=""` on a manual dispatch breaks the run, because `env.ts:14` uses `??`.                                                                                                                                                              | Z2, IR-3, CD3, IZ2          | Change `??` to `\|\|` (item 25).                                                                                                                                        |
| R5  | The phone journey's `tap()` throws on a `connectOverCDP` context, which has no `hasTouch`.                                                                                                                                                         | CD2                         | Add an `isTouchSupported` handle flag: `click()` when false. Name the CDP session call.                                                                                 |
| R6  | Bun loads `.env` into `process.env`, so the "`process.env` untouched" claim is false.                                                                                                                                                              | D3, CD5, IZ3                | Read the keys from `process.env` and drop `util.parseEnv` and the claim.                                                                                                |

## Major: simplifications

| ID  | Finding                                                           | Sources      | Proposed fix                                                                                                         |
| --- | ----------------------------------------------------------------- | ------------ | -------------------------------------------------------------------------------------------------------------------- |
| R7  | `staging-suite` is a copy of the `local` job.                     | Z4, IZ2      | Merge them into one job. Must ship together with R4.                                                                 |
| R8  | The `@webkit-skip` tag duplicates `test.skip(condition, reason)`. | Z5, IZ4, CD9 | Use `test.skip(browserName === "webkit", "…")`. Remove the tag, the filter half, the README rule and the grep check. |

## Major: clarity

| ID  | Finding                                                                                                                                                                                       | Sources                         | Proposed fix                                                                                                                           |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| R9  | Release-note rule wording: "exactly one" contradicts the `test + fixme` rows, and item 8's Status column has no legend.                                                                       | C2, SD-03, IZ6                  | Two rules (annotated xor untested; no unknown ids), plus a Status legend.                                                              |
| R10 | Measurements are unclear: CI timings were never measured, failure counts aren't mapped to items, the stress settings are unstated, units are mixed, and 1.9× doesn't match the numbers given. | ST2, SD-04, SD-05, SD-06, SD-08 | Mark CI timings as expected. Map failure counts to items. State `--repeat-each` and workers. Use one result format. Give sizes in KiB. |
| R11 | Terms drift: "spare" vs "primary" phone; "installed-app journey"; three definitions of `@desktop`; Goal 8's "whole suite"; Goal 9's scope; "fully specified".                                 | ST1, ST3–ST7, C6                | Use one definition each, set in Terms or §3.                                                                                           |
| R12 | "CI matrix" is referenced before PR 3 creates it. Item 27 is one overloaded sentence.                                                                                                         | SD-01, SD-11                    | Reword. Split item 27 into steps.                                                                                                      |
| R13 | Release notes target 1.10.0 without saying it is unreleased.                                                                                                                                  | C4, IR-7                        | Say "next unreleased (1.10.0 while `package.json` is 1.9.1)".                                                                          |

## Nits (apply unless declined)

| ID  | Sources                                     | Proposed fix                                                                                              |
| --- | ------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| R14 | Z6, IZ4                                     | Drop the token cache and `E2E_DEVICE_CDP_URL`. Remove `jq 'keys'` after the first run.                    |
| R15 | Z7, SD-09                                   | Keep exact commands in the numbered items only, as fenced blocks.                                         |
| R16 | D4                                          | State the OAuth consent status and how to make a new refresh token.                                       |
| R17 | IR-5, CD6                                   | `deploy`: `runs-on: ubuntu-latest`, `timeout-minutes: 10`.                                                |
| R18 | IR-6                                        | Add the Brave socket check to the item 40 runbook.                                                        |
| R19 | CD7                                         | Update `package.json:25` and `README.md:122` in PR 4.                                                     |
| R20 | CD8, SD-02                                  | List both review commits (`549a253`, `7740839`).                                                          |
| R21 | CD10                                        | Item 7: read `"tests/e2e"` relative to the working directory, as `backup.test.ts` does.                   |
| R22 | C5                                          | Fix the diagram label only.                                                                               |
| R23 | C7, C8, C9                                  | Cover superseded notes in the untested rule. Define the listed terms. Say what `--list` shows after PR 6. |
| R24 | S1–S7, ST8–ST13, SD-07, SD-10, SD-12, SD-13 | Structure and style clean-up as listed in the stage reports.                                              |

## Declined by Stage 8

- **D5:** `set -e` and the user-agent check. Item 39's `&&` chain and the exact-origin pick already cover them.
- **D2 (optional part):** branch dispatch without an alias. The phone needs `stage--`.
- **C5:** renaming the `environment` input.
- **The `run_id` concurrency group (Z1 as written):** replaced by decision A.

## Author decision A: how to stop the release commit's run from cancelling its parent (R2)

| Option   | Change                                                                                                                                                      | Cost                                                                                                                                                                                       |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| A1 (IZ1) | Delete the new `concurrency` block in `update-staging.yml` and rely on `e2e.yml`'s existing group. `report`'s `if` adds `needs.deploy.result != 'skipped'`. | Fewest lines. [INFERENCE] It depends on a called workflow's `concurrency` running in the caller's context; if it doesn't, two `main` runs overlap, which is harmless with per-deploy URLs. |
| A2 (Z1)  | Keep the group, but give release commits a unique one (`github.sha`/`run_id`). Repeat the release-commit condition in `report`'s `if`.                      | One more expression. No reliance on how a called workflow's concurrency behaves.                                                                                                           |

**Decision (author):** A1. The release-commit run skips `deploy`, so it cancels nothing; `report` adds `needs.deploy.result != 'skipped'`. The author, the only maintainer, does not merge the release PR while a staging run is in flight. The residual race (release merged mid-run) is accepted as low-likelihood; recovery is to rerun the parent's `update-staging` run, then `gh run rerun` the `update-release` run. Overlapping `main` runs are harmless because each tests its own per-deploy URL (R3).

## Resolution

| ID  | Result  | Note                                                                                                                                                                                                                                                      |
| --- | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R1  | Applied | `client_id` assertion guarded by `isDeployed` (§5, item 26).                                                                                                                                                                                              |
| R2  | Applied | A1: no `concurrency` block in `update-staging.yml`; `report` skips when `deploy` was skipped; "superseded" renamed "run cancelled"; race and recovery recorded (§4, CUJ 3, Risks).                                                                        |
| R3  | Applied | Tests `https://<deploy_id>--gamma-expense-tracker.netlify.app` via `jq -re .deploy_id`; Open Question widened; README sentence in item 28.                                                                                                                |
| R4  | Applied | Item 25 changes `??` to `\|\|` on `env.ts:14`.                                                                                                                                                                                                            |
| R5  | Applied | `isTouchSupported` flag, `click()` on the phone; CDP session call named (§7, items 35–37).                                                                                                                                                                |
| R6  | Applied | Keys read from `process.env`; `util.parseEnv` and the "untouched" claim removed; local exposure added to Risks.                                                                                                                                           |
| R7  | Applied | `staging-suite` merged into the `local` matrix job; ships with R4 in PR 4 (§4, item 23).                                                                                                                                                                  |
| R8  | Applied | `test.skip(browserName === "webkit", …)` in item 16; tag, filter half, README rule and grep check removed; Alternative 13 rewritten as the rejected tag option.                                                                                           |
| R9  | Applied | Goal 2 and §2 state two rules; item 8 has a Status legend.                                                                                                                                                                                                |
| R10 | Applied | CI timings marked expected; failures mapped to items in §3; stress settings recorded as unknown with a PR 3 rerun command; one result format; sizes in KiB with the cap.                                                                                  |
| R11 | Applied | "spare" dropped; installed-app journey in Terms; `@desktop` defined once in §3; Goal 8 and Goal 9 narrowed; "fully specified" replaced.                                                                                                                   |
| R12 | Applied | "PR Checks green" instead of "CI matrix"; item 27 split into steps.                                                                                                                                                                                       |
| R13 | Applied | Item 20 targets the next unreleased version (1.10.0 while `package.json` is 1.9.1).                                                                                                                                                                       |
| R14 | Applied | `pending` post, token cache, `E2E_DEVICE_CDP_URL` and `jq 'keys'` removed; CDP URL hardcoded.                                                                                                                                                             |
| R15 | Applied | §4 and §7 keep data flow and invariants; commands live in items 19, 22–25, 27, as fenced blocks.                                                                                                                                                          |
| R16 | Applied | §5 "Token lifetime" and item 33: publishing status checked before PR 5 (not recorded yet), 7-day consequence, token steps.                                                                                                                                |
| R17 | Applied | `deploy`: `ubuntu-latest`, `timeout-minutes: 10`; the suite inherits `local`'s 30 minutes.                                                                                                                                                                |
| R18 | Applied | Socket check in the item 40 runbook.                                                                                                                                                                                                                      |
| R19 | Applied | Item 28 now also updates `package.json:25` and `README.md:122`.                                                                                                                                                                                           |
| R20 | Applied | PR 0 lists `549a253`, `7740839`, `1aaec4b` and `f18b8fb`; item 1 marked done by `f18b8fb`.                                                                                                                                                                |
| R21 | Applied | Item 7 reads `"tests/e2e"` relative to the working directory.                                                                                                                                                                                             |
| R22 | Applied | Diagram labels "GitHub Environment" and "input environment"; input not renamed.                                                                                                                                                                           |
| R23 | Applied | Superseded notes in the untested rule; Terms add `fixtures.ts`, installed-app journey, EGM, production check; `isCodeChanged` and merge mode explained; Goal 1 says what `--list` shows.                                                                  |
| R24 | Applied | §N references, `---` before Risks, table spacing, lead-in punctuation, Terms heading, NFR points to Risks, "exceeds", "no `pending`", line 328 rewrite, Drive growth, measurement and inference marks, Verification split by PR with the lint rule named. |

Declined (unchanged): D5, the optional part of D2, C5's rename, the `run_id` group, A2, IZ4's optional two-state collapse, and ST10 beyond line 328.
