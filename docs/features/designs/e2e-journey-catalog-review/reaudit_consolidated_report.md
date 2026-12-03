Status: open (re-audit complete; resolution pending)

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
| R4  | `E2E_BASE_URL=""` on a manual dispatch breaks the run, because `env.ts:14` uses `??`.                                                                                                                                                              | Z2, IR-3, CD3, IZ2          | Change `??` to `                                                                                                                                                        |     | ` (item 25). |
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
