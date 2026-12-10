# Simple Expressions – Regression results, app 5.5.0, Wizard layout (2026-12-09)

Test cases: [Simple Expressions - Test Permutations.md](../Simple%20Expressions%20-%20Test%20Permutations.md) (mirror of the ADO wiki page *Simple Expressions – Regression*).
Companion run (Simple layout): [SE_5-5-0_simple_results.md](SE_5-5-0_simple_results.md).
Reference for the expected Simple vs Wizard behaviour: ADO wiki *Forms | Analyze current implementation of Wizard and Simple lay outs* (page 49027).

| Item | Value |
|--|--|
| Date | 2026-12-09, 15:23–16:02 |
| App | mysdworx in-house `be.sdworx.sdwa.inhouse`, app version 5.5.0 |
| Device | Android, adb id `RZCX11MXGXT` |
| Environment | Acceptance – `https://api.acc.sdworx.com/mysdworxappgateway` |
| Form | `GET /api/1.0/forms/3693839/simpleExpressionWizardAdvanced` – `type: Wizard`, 8 steps, all groups `isExpanded:false`, `changesOnly: true`. Same items and expressions as the Simple sections (no HTTP Toolkit mock rules active). |
| Method | Same as the Simple run: each step page opened from the overview, groups expanded, drivers changed via adb; expected state from the form JSON, actual state from screenshot + accessibility tree. `required` verified by touching/clearing the target (field error + banner) and by the **Confirm** button state. |
| Evidence | [evidence/wizard/](evidence/wizard/) – files prefixed with the test-case id; `B1_*` = Confirm blocker |
| Interruptions | App logged out twice (session expiry); tester re-logged in, interrupted steps (2, 6) were re-run from a fresh step page. |

## Summary

| Status | Count |
|--|--|
| ✅ PASS | 33 (incl. SE-007 behaviour confirmed, SE-702 by design) |
| ⚠️ PASS with observation | 3 (SE-202, SE-402, SE-601 – O1) |
| ❌ FAIL | 2 (SE-003, SE-506 – Confirm enabled while a required field is empty) |
| ⛔ Not testable | 2 (SE-605, SE-606 – not present in served form) |
| N/A | 3 (SE-604b/c/d – crash cases, out of scope) |

Expression evaluation (`visible` / `readOnly` / `required`) behaves identically to the Simple layout for every test case. Differences are in the step **Confirm** behaviour.

## Findings

1. **⛔ B1 – Wizard step Confirm validates required fields of the whole form and fails silently.**
   - **Root cause (code `mysdworx-app` main + confirmed on device 17:02):** `WizardFormsServiceImpl.confirmChangesInForm()` re-validates *all steps* (`_copyItems`: `required.value && isValueEmpty`, no step scope, no visibility check) and throws `FormHasErrorsException`. `FormStepViewModel.submitForm()` catches it, only redraws the current step and never calls `pop()` – so if the error is in another step, Confirm looks dead.
   - In this form the only such error is **SE-506** (step 5, required DateTime, empty at load because the date driver is set). Empty required *Text* fields (SE-003, SE-202, SE-402, SE-601) are not counted (same `""` handling as Simple F1).
   - Proof: after a failed Confirm on step 3, only the step 5 card shows the error icon ([overview](evidence/wizard/RC_overview_after-failed-confirm.png)). After filling SE-506 and confirming step 5, Confirm returns to the overview and **Submit changes** appears ([result](evidence/wizard/RC_step5_confirm_result.png)); step 3 then confirms and keeps its value ([step 3](evidence/wizard/RC_step3_value-kept.png)); step 1 confirms even with SE-003 empty ([step 1](evidence/wizard/RC_step1_confirm_SE-003-empty.png)).
   - Original observation:  Expected (wiki 49027 §1.2/§1.3): *Confirm keeps the step's changes and returns to the overview*; the overview then shows Submit. Actual: tapping an enabled Confirm stays on the step page, nothing is kept, no request is sent, and leaving the step shows *"Are you sure you want to cancel? Any unsaved data will be lost."*. Reproduced on step 1 (all required filled), step 2 (no required fields, A=B=false), step 3 (age changed) and step 6 (only required field SE-601 filled). App log stops after `FormGroupViewModel: submitForm()` → `FormsService: confirmChangesInForm()` → `FormsService: getTemporaryForm()`. Consequence: overview Submit never appears, so the Wizard form cannot be submitted end-to-end. Evidence: [step 2](evidence/wizard/B1_step2_valid_confirm.png), [step 6](evidence/wizard/B1_step6_all-required-filled_confirm.png), [step 1](evidence/wizard/SE-003_filled_confirm.png), [overview without Submit](evidence/wizard/B1_overview_no-submit.png).
2. **❌ F2 – Confirm is enabled while a required field is still empty (SE-003, SE-506).** Expected (tester): Confirm is enabled only when all required fields are filled. Actual: Confirm is enabled as soon as the step has any change; an untouched empty required field does not block it (step 1: edit SE-006 only → Confirm enabled with SE-003 empty; step 5: date driver set again → Confirm enabled with SE-506 required and empty, validation only appears after pressing Confirm). Note: wiki 49027 §1.3 documents the current gate as *"the step changed and has no errors"*, so this matches today's implementation but not the expected rule. Same root behaviour as Simple F1.
3. **⚠️ O1 – Stale required state when a `required` expression turns false** (SE-202, SE-402, SE-601; also seen on SE-506). Identical to the Simple layout: the "Required field" error and disabled Confirm remain until the target field is edited again.
4. **ℹ️ Hidden fields keep their values (SE-702).** Hidden `chain-b` keeps "B2" and keeps `chain-c` visible. Matches wiki 49027 §1.6 (hidden items are retained/sent) – by design. Payload could not be checked because of B1.
5. **ℹ️ O3 – Hidden fields leave extra blank space inside Wizard groups** (e.g. [step 2 A0B0](evidence/wizard/SE-201-208_A0B0_p2.png), [step 4 Red](evidence/wizard/SE-403-406_color-Red.png)). Cosmetic.
6. **⛔ SE-605 / SE-606 are not in the served Wizard form** (step 6 only contains SE-601…SE-604).

## Results

### 1. Constants

| ID | Steps | Expected | Actual | Status | Evidence |
|--|--|--|--|--|--|
| SE-001 | Open step 1, expand group | shown | Shown | ✅ | [initial](evidence/wizard/SE-001-007_initial.png) |
| SE-002 | Open step 1, expand group | hidden | Not rendered | ✅ | [initial](evidence/wizard/SE-001-007_initial.png) |
| SE-003 | (a) Edit SE-006 only, SE-003 untouched → Confirm. (b) Type, clear SE-003 | empty triggers validation | (a) **Confirm enabled**, no error; tap does nothing (B1). (b) "Required field" + banner, Confirm disabled | ❌ F2 | [a](evidence/wizard/SE-003_untouched_confirm.png), [b](evidence/wizard/SE-003_touched-cleared_confirm.png) |
| SE-004 | Validation with SE-004 empty | optional | No error on SE-004 | ✅ | [b](evidence/wizard/SE-003_touched-cleared_confirm.png) |
| SE-005 | Inspect | not editable | Lock icon, `enabled=false` | ✅ | [initial](evidence/wizard/SE-001-007_initial.png) |
| SE-006 | Tap, type `X` | editable | "Editable valueX"; Confirm becomes enabled | ✅ | [edit](evidence/wizard/SE-005-006_edit_confirm-state.png) |
| SE-007 | Inspect + validation | edge case – confirm behaviour | Locked, prefilled, never flagged | ✅ (behaviour confirmed) | [initial](evidence/wizard/SE-001-007_initial.png), [filled](evidence/wizard/SE-003_filled_confirm-state.png) |

### 2. Single reference & boolean logic

| ID | Steps | Expected | Actual | Status | Evidence |
|--|--|--|--|--|--|
| SE-201 | A/B: 1/0 → 1/1 → 0/1 → 0/0 | shown when A=true | Shown A=1, hidden A=0 | ✅ | [A1B0](evidence/wizard/SE-201-208_A1B0_p2.png), [A1B1](evidence/wizard/SE-201-208_A1B1_p2.png), [A0B1](evidence/wizard/SE-201-208_A0B1_p2.png), [A0B0](evidence/wizard/SE-201-208_A0B0_p2.png) |
| SE-202 | A=1 touch+clear; A→0; re-edit | required when A=true | A=1: "Required field", Confirm disabled. A=0: stale until re-edit, then cleared | ⚠️ O1 | [A=1](evidence/wizard/SE-202_A1_touched-cleared.png), [stale](evidence/wizard/SE-201-208_A0B1_p2.png), [re-edit](evidence/wizard/SE-202_A0_after-reedit.png) |
| SE-203 | A=1 vs A=0 | locked when A=true | Lock A=1; editable A=0 | ✅ | [A1B0](evidence/wizard/SE-201-208_A1B0_p2.png), [A0B1](evidence/wizard/SE-201-208_A0B1_p2.png) |
| SE-204 | A=1 vs A=0 | shown when A=false | Hidden A=1, shown A=0 | ✅ | [A1B0](evidence/wizard/SE-201-208_A1B0_p2.png), [A0B0](evidence/wizard/SE-201-208_A0B0_p2.png) |
| SE-205 | 4 states | shown only if both true | Shown only A1B1 | ✅ | [A1B1](evidence/wizard/SE-201-208_A1B1_p2.png) |
| SE-206 | 4 states | shown if either true | Hidden only A0B0 | ✅ | [A0B1](evidence/wizard/SE-201-208_A0B1_p2.png), [A0B0](evidence/wizard/SE-201-208_A0B0_p2.png) |
| SE-207 | 4 states | hidden only if both true | Hidden only A1B1 | ✅ | [A1B1](evidence/wizard/SE-201-208_A1B1_p2.png), [A0B0](evidence/wizard/SE-201-208_A0B0_p2.png) |
| SE-208 | 4 states | shown if A=true & B=false | Shown only A1B0 | ✅ | [A1B0](evidence/wizard/SE-201-208_A1B0_p2.png), [A1B1](evidence/wizard/SE-201-208_A1B1_p2.png) |

### 3. Numeric comparison

| ID | Steps | Expected | Actual | Status | Evidence |
|--|--|--|--|--|--|
| SE-301 | age = 30, 10, 70, 18, 65 | shown when age>18 | Shown 30/70/65; hidden 10/18 | ✅ | [30](evidence/wizard/SE-301-303_age30.png), [10](evidence/wizard/SE-301-303_age10.png), [70](evidence/wizard/SE-301-303_age70.png), [18](evidence/wizard/SE-301-303_age18.png), [65](evidence/wizard/SE-301-303_age65.png) |
| SE-302 | age = 30, 10, 70, 18, 65 | shown when age<65 | Shown 30/10/18; hidden 70/65 | ✅ | same as above |
| SE-303 | age = 30, 10, 70, 18, 65 | shown when age=30 | Shown only at 30 | ✅ | same as above |

### 4. String / empty / contains

| ID | Steps | Expected | Actual | Status | Evidence |
|--|--|--|--|--|--|
| SE-401 | name: Anna → Ana → empty | shown when name empty | Shown only when empty | ✅ | [initial](evidence/wizard/SE-401-407_initial_p2.png), [empty](evidence/wizard/SE-401-407_name-email-empty.png) |
| SE-402 | name=Anna: touch+clear; clear name | required when name filled | Filled: "Required field", Confirm disabled. Empty: stale error | ⚠️ O1 | [required](evidence/wizard/SE-402_name-filled_touched-cleared.png), [stale](evidence/wizard/SE-401-407_name-email-empty.png) |
| SE-403 | color: Green → Blue → Red | shown when color=2 | Shown Green only | ✅ | [Green](evidence/wizard/SE-401-407_initial_p2.png), [Blue](evidence/wizard/SE-403-406_color-Blue.png), [Red](evidence/wizard/SE-403-406_color-Red.png) |
| SE-404 | name: Anna → Ana | shown when name has "nn" | Shown Anna, hidden Ana | ✅ | [Anna](evidence/wizard/SE-401-407_initial_p2.png), [Ana](evidence/wizard/SE-404_name-Ana.png) |
| SE-406 | color: Green → Blue → Red | shown when color≠3 | Hidden Blue only | ✅ | [Blue](evidence/wizard/SE-403-406_color-Blue.png), [Red](evidence/wizard/SE-403-406_color-Red.png) |
| SE-407 | email: filled → empty | shown when email empty | Shown only when empty | ✅ | [filled](evidence/wizard/SE-401-407_initial_p2.png), [empty](evidence/wizard/SE-401-407_name-email-empty.png) |

### 5. Field type coverage

| ID | Steps | Expected | Actual | Status | Evidence |
|--|--|--|--|--|--|
| SE-501 | Boolean driver on → off | Text shown when bool=true | Shown on, hidden off | ✅ | [on](evidence/wizard/SE-501-507_initial_p2.png), [off](evidence/wizard/SE-501-502-504_bool-off.png) |
| SE-502 | Boolean driver on → off | TextArea locked when bool=true | Locked on, editable off | ✅ | [on](evidence/wizard/SE-501-507_initial_p2.png), [off](evidence/wizard/SE-501-502-504_bool-off.png) |
| SE-503 | Numeric driver 5 → 2 | shown when num>3 | Shown 5, hidden 2 | ✅ | [5](evidence/wizard/SE-501-507_initial_p2.png), [2](evidence/wizard/SE-503_num-2.png) |
| SE-504 | Boolean driver on → off | Boolean shown when bool=true | Shown on, hidden off | ✅ | [on](evidence/wizard/SE-501-507_initial_p2.png), [off](evidence/wizard/SE-501-502-504_bool-off.png) |
| SE-505 | Select driver opt-1 → opt-2 | locked when select=opt-1 | Lock opt-1, chevron opt-2 | ✅ | [opt-1](evidence/wizard/SE-501-507_initial_p2.png), [opt-2](evidence/wizard/SE-505_select-opt2.png) |
| SE-506 | Date set → clear driver → fill/clear target → set driver → Confirm | DateTime required when date set | Date set: "Required field" shown. Driver cleared: stale until target re-edited. Driver set again: **Confirm stays enabled** with SE-506 empty; error only after pressing Confirm | ❌ F2 (+O1) | [required](evidence/wizard/SE-505_select-opt2.png), [driver empty](evidence/wizard/SE-506_date-driver-empty.png), [filled](evidence/wizard/SE-506_target-filled.png), [cleared](evidence/wizard/SE-506_target-cleared_driver-empty.png), [driver set](evidence/wizard/SE-506_driver-set.png), [after Confirm](evidence/wizard/SE-506_driver-set_confirm.png) |
| SE-507 | TextArea "Anna…" → "Ana" | Comment shown when "nn" | Shown with nn, hidden after | ✅ | [nn](evidence/wizard/SE-505_select-opt2.png), [no nn](evidence/wizard/SE-507_textarea-no-nn.png) |

### 6. Nested expression

| ID | Steps | Expected | Actual | Status | Evidence |
|--|--|--|--|--|--|
| SE-601 | True: fill + Confirm, clear; sex → Man; restore | required when name filled, age>18 & sex=sex-2 | True: "Required field", Confirm disabled. Man: stale error. Restored: required again | ⚠️ O1 | [required](evidence/wizard/SE-601_true_touched-cleared.png), [stale](evidence/wizard/SE-601-604_sex-Man_age30.png), [restored](evidence/wizard/SE-601-604_restored-true.png) |
| SE-602 | True; Man; restore; name empty | shown when expression true | Shown true; hidden Man / name empty | ✅ | [true](evidence/wizard/SE-601-604_initial_p2.png), [Man](evidence/wizard/SE-601-604_sex-Man_age30.png), [restored](evidence/wizard/SE-601-604_restored-true.png), [name empty](evidence/wizard/SE-602-603_name-empty.png) |
| SE-603 | True; Man; restore; name empty | locked when expression true | Locked true; editable Man / name empty | ✅ | same as SE-602 |
| SE-604 | Woman/30, Man/30, Man/10, sex-3/10 | shown when sex=sex-1 OR age>18 | Hidden only for sex-3/10 | ✅ | [Woman/30](evidence/wizard/SE-601-604_initial_p2.png), [Man/30](evidence/wizard/SE-601-604_sex-Man_age30.png), [Man/10](evidence/wizard/SE-604_sex-Man_age10.png), [sex-3/10](evidence/wizard/SE-604_sex-3_age10.png) |
| SE-604b | – | crashes form | Out of scope (crash cases) | N/A | – |
| SE-604c | – | predicted crash | Out of scope (crash cases) | N/A | – |
| SE-604d | – | predicted crash | Out of scope (crash cases) | N/A | – |
| SE-605 | Checked wizard JSON step 6 | shown when all conditions met | Field not in served form | ⛔ | – |
| SE-606 | Checked wizard JSON step 6 | shown when sex=sex-1 | Field not in served form | ⛔ | – |

### 7. Cascading dependencies

| ID | Steps | Expected | Actual | Status | Evidence |
|--|--|--|--|--|--|
| SE-701 | A=true: clear B, refill; A=false | B shown+required when A=true | A=true: "Required field" when empty, Confirm disabled. A=false: hidden | ✅ | [initial](evidence/wizard/SE-701-702_initial.png), [B required](evidence/wizard/SE-701-702_B-empty.png), [A off](evidence/wizard/SE-701-702_A-off.png) |
| SE-702 | Clear B; refill B; clear C; refill C; A=false | C shown+required when B has value | B empty → C hidden; B filled → C shown; C empty → "Required field". A=false: hidden B keeps "B2", C stays visible | ✅ (by design) | [B empty](evidence/wizard/SE-701-702_B-empty.png), [B filled](evidence/wizard/SE-702_B-filled.png), [C required](evidence/wizard/SE-702_C-empty.png), [A off](evidence/wizard/SE-701-702_A-off.png) |

### 8. Negative / error handling

| ID | Steps | Expected | Actual | Status | Evidence |
|--|--|--|--|--|--|
| SE-801 | Open step 8, expand group | unknown field = empty → hidden, no crash | Step loads; `ghost-ref` not rendered; only the error comment shown | ✅ | [initial](evidence/wizard/SE-801_initial.png) |
