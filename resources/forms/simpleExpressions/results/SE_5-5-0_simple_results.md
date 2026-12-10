# Simple Expressions – Regression results, app 5.5.0, Simple layout (2026-12-09)

Test cases: [Simple Expressions - Test Permutations.md](../Simple%20Expressions%20-%20Test%20Permutations.md) (mirror of the ADO wiki page *Simple Expressions – Regression*).
Companion run (Wizard layout): [SE_5-5-0_wizard_results.md](SE_5-5-0_wizard_results.md).
Reference for the expected Simple vs Wizard behaviour: ADO wiki *Forms | Analyze current implementation of Wizard and Simple lay outs* (page 49027).

| Item | Value |
|--|--|
| Date | 2026-12-09, 14:35–15:12 |
| App | mysdworx in-house `be.sdworx.sdwa.inhouse`, app version 5.5.0 (header `sdworx-simon-app-version`) |
| Device | Android, adb id `RZCX11MXGXT` |
| Environment | Acceptance – `https://api.acc.sdworx.com/mysdworxappgateway` |
| Form | Simple layout hub `GET /api/1.0/forms/3693839/simpleExpressionSimpleAdvanced`, sections `se-1-constants` … `se-8-negative` (no HTTP Toolkit mock rules active for forms – live backend responses) |
| Method | Drivers changed on device via adb (tap / text input / select). Expected state taken from the section JSON read in HTTP Toolkit (`required` / `readOnly` / `visible` expressions); actual state from screenshot + accessibility tree (`enabled=false` + lock icon = readOnly, field absent = hidden). `required` verified by touching/clearing the target and pressing **Submit changes** (submits are real POSTs to acceptance). |
| Evidence | [evidence/](evidence/simple/) – files are prefixed with the test-case id |
| Interruptions | App logged out once (~15 min) during section 5; tester re-logged in, section 5 was re-run from a fresh form. |

## Summary

| Status | Count |
|--|--|
| ✅ PASS | 33 (incl. SE-702 by design) |
| ⚠️ PASS with observation | 4 (SE-202, SE-402, SE-506, SE-601) |
| ❌ FAIL | 1 (SE-003) |
| ⛔ Not testable | 2 (SE-605, SE-606 – not present in served form) |
| N/A | 3 (SE-604b/c/d – crash cases, out of scope) |

## Findings

1. **❌ F1 – Untouched required Text field is not validated on Submit (SE-003).** With `const-required-true` (`"required": true`) left untouched and empty, Submit stayed enabled and the app posted `POST /forms/3693839/se-1-constants` with `{"id":"const-required-true","value":""}` → 200 *"Posted form with 0 attachment(s) successfully!"*. Validation ("Required field" + banner *Please review the indicated fields.*) only appears once the field has been focused/edited. Inconsistent with DateTime: in section 5 an untouched empty required DateTime (SE-506) disables Submit immediately. Contradicts wiki 49027 §1.3: Simple Submit is *enabled when all visible required fields are filled*.
2. **⚠️ O1 – Stale required state when a `required` expression turns false.** Seen in SE-202, SE-402, SE-506, SE-601: after the driver makes the target *not* required, the "Required field" error stays and Submit stays disabled until the target field is edited again. The re-evaluated state is correct once the field is touched.
3. **ℹ️ O2 – Hidden fields keep their value, submit it and still drive dependants (SE-702) – by design.** With `chain-a=false`, `chain-b` is hidden but keeps "B2"; `chain-c` (`not( empty( #chain-b ) )`) therefore stays visible, and the POST contains `chain-b="B2"`. Matches wiki 49027 §1.6: *without `changesOnly`, all regular items with an id are sent, including hidden items*.
4. **ℹ️ O3 – Numeric value reformatting.** In section 5 the Numeric driver typed as `2` was later displayed as `2.0`. Cosmetic, outside SE scope.
5. **⛔ SE-605 / SE-606 are not in the served `se-6-nested` form** (only SE-601…SE-604). The form JSON needs `nested-and-and` and `nested-not-not` fields added before these can be executed.

## Results

### 1. Constants

| ID | Steps | Expected | Actual | Status | Evidence |
|--|--|--|--|--|--|
| SE-001 | Open section 1 | shown | Field shown | ✅ | [initial](evidence/simple/SE-001-007_initial.png) |
| SE-002 | Open section 1; check screen + accessibility tree | hidden | Not rendered (6 of 7 fields); JSON `visible:false` | ✅ | [initial](evidence/simple/SE-001-007_initial.png) |
| SE-003 | (a) Leave SE-003 untouched, Submit. (b) Type `a`, clear, Submit | empty triggers validation | (a) **No validation** – POST sent with empty value, 200 success. (b) "Required field" + banner, Submit disabled | ❌ F1 | [a – posted](evidence/simple/SE-003-004-007_submit-empty.png), [b – touched](evidence/simple/SE-003_touched-cleared.png), [b – after submit](evidence/simple/SE-003_touched-cleared_after-submit.png) |
| SE-004 | Submit with SE-004 empty | optional | No error on SE-004 | ✅ | [after submit](evidence/simple/SE-003_touched-cleared_after-submit.png) |
| SE-005 | Tap SE-005 | not editable | Lock icon, `enabled=false`, no focus | ✅ | [edit attempt](evidence/simple/SE-005-006_edit-attempt.png) |
| SE-006 | Tap SE-006, type `X` | editable | Value "Editable valueX" (also in POST body) | ✅ | [edit attempt](evidence/simple/SE-005-006_edit-attempt.png) |
| SE-007 | Inspect + Submit | edge case – confirm behaviour | Locked, prefilled "Prefilled", no validation error, value posted | ✅ (behaviour confirmed) | [initial](evidence/simple/SE-001-007_initial.png), [after submit](evidence/simple/SE-003_touched-cleared_after-submit.png) |

### 2. Single reference & boolean logic

Drivers `toggle-a` / `toggle-b` cycled through A1B0 (initial) → A1B1 → A0B1 → A0B0.

| ID | Steps | Expected | Actual | Status | Evidence |
|--|--|--|--|--|--|
| SE-201 | 4 driver states | shown when A=true | Shown for A1B0, A1B1; hidden for A0B1, A0B0 | ✅ | [A1B0](evidence/simple/SE-201-208_A1B0_p1.png), [A1B1](evidence/simple/SE-201-208_A1B1_p2.png), [A0B1](evidence/simple/SE-201-208_A0B1_p1.png), [A0B0](evidence/simple/SE-201-208_A0B0_p1.png) |
| SE-202 | A=1: touch+clear, Submit. A→0. Re-edit. A0B0: Submit empty | required when A=true | A=1: "Required field", Submit disabled. A=0 after re-edit: no error, POST 200 with empty value | ⚠️ O1 | [A=1](evidence/simple/SE-202_A1_touched-cleared_submit.png), [stale](evidence/simple/SE-201-208_A0B1_p1.png), [re-edit](evidence/simple/SE-202_A0_after-reedit.png), [submit ok](evidence/simple/SE-202_A0_submit-ok.png) |
| SE-203 | A=1 vs A=0 | locked when A=true | A=1 lock + `enabled=false`; A=0 editable | ✅ | [A1B0](evidence/simple/SE-201-208_A1B0_p2.png), [A0B1](evidence/simple/SE-201-208_A0B1_p1.png) |
| SE-204 | A=1 vs A=0 | shown when A=false | Hidden for A=1, shown for A=0 | ✅ | [A1B0](evidence/simple/SE-201-208_A1B0_p2.png), [A0B0](evidence/simple/SE-201-208_A0B0_p1.png) |
| SE-205 | 4 driver states | shown only if both true | Shown only for A1B1 | ✅ | [A1B1](evidence/simple/SE-201-208_A1B1_p2.png), [A1B0](evidence/simple/SE-201-208_A1B0_p2.png) |
| SE-206 | 4 driver states | shown if either true | Shown for A1B0, A1B1, A0B1; hidden for A0B0 | ✅ | [A0B1](evidence/simple/SE-201-208_A0B1_p2.png), [A0B0](evidence/simple/SE-201-208_A0B0_p1.png) |
| SE-207 | 4 driver states | hidden only if both true | Hidden only for A1B1 | ✅ | [A1B1](evidence/simple/SE-201-208_A1B1_p2.png), [A0B0](evidence/simple/SE-201-208_A0B0_p1.png) |
| SE-208 | 4 driver states | shown if A=true & B=false | Shown only for A1B0 | ✅ | [A1B0](evidence/simple/SE-201-208_A1B0_p2.png), [A1B1](evidence/simple/SE-201-208_A1B1_p2.png) |

### 3. Numeric comparison

| ID | Steps | Expected | Actual | Status | Evidence |
|--|--|--|--|--|--|
| SE-301 | age = 30, 10, 70, 18, 65 | shown when age>18 | Shown 30/70/65; hidden 10/18 (strict boundary) | ✅ | [30](evidence/simple/SE-301-303_age30.png), [10](evidence/simple/SE-301-303_age10.png), [70](evidence/simple/SE-301-303_age70.png), [18](evidence/simple/SE-301-303_age18.png), [65](evidence/simple/SE-301-303_age65.png) |
| SE-302 | age = 30, 10, 70, 18, 65 | shown when age<65 | Shown 30/10/18; hidden 70/65 (strict boundary) | ✅ | same as above |
| SE-303 | age = 30, 10, 70, 18, 65 | shown when age=30 | Shown only at 30 | ✅ | same as above |

### 4. String / empty / contains

| ID | Steps | Expected | Actual | Status | Evidence |
|--|--|--|--|--|--|
| SE-401 | name: Anna → Ana → empty | shown when name empty | Hidden for Anna/Ana, shown when empty | ✅ | [initial](evidence/simple/SE-401-407_initial.png), [empty](evidence/simple/SE-401-402_name-empty_p2.png) |
| SE-402 | name=Anna: touch+clear, Submit. Clear name. Re-edit | required when name filled | Filled: "Required field", Submit disabled. Empty + re-edit: error cleared | ⚠️ O1 | [required](evidence/simple/SE-402_name-filled_touched-cleared_submit.png), [stale](evidence/simple/SE-401-402_name-empty_p2.png), [re-edit](evidence/simple/SE-402_name-empty_reedit.png) |
| SE-403 | color: Green → Blue → Red | shown when color=2 | Shown for Green only | ✅ | [Green](evidence/simple/SE-401-407_initial.png), [Blue](evidence/simple/SE-403-406_color-Blue.png), [Red](evidence/simple/SE-403-406_color-Red.png) |
| SE-404 | name: Anna → Ana | shown when name has "nn" | Shown for Anna, hidden for Ana | ✅ | [Anna](evidence/simple/SE-401-407_initial.png), [Ana](evidence/simple/SE-404_name-Ana_p2.png) |
| SE-406 | color: Green → Blue → Red | shown when color≠3 | Shown Green/Red, hidden Blue | ✅ | [Blue](evidence/simple/SE-403-406_color-Blue.png), [Red](evidence/simple/SE-403-406_color-Red.png) |
| SE-407 | email: filled → empty | shown when email empty | Hidden when filled, shown when empty | ✅ | [filled](evidence/simple/SE-401-407_initial.png), [empty](evidence/simple/SE-407_email-empty_p2.png) |

### 5. Field type coverage

| ID | Steps | Expected | Actual | Status | Evidence |
|--|--|--|--|--|--|
| SE-501 | Boolean driver on → off | Text shown when bool=true | Shown on, hidden off | ✅ | [on](evidence/simple/SE-501-507_initial_p2.png), [off](evidence/simple/SE-501-502-504_bool-off_p2.png) |
| SE-502 | Boolean driver on → off | TextArea locked when bool=true | On: lock; off: editable | ✅ | [on](evidence/simple/SE-501-507_initial_p2.png), [off](evidence/simple/SE-501-502-504_bool-off_p2.png) |
| SE-503 | Numeric driver 5 → 2 | Numeric shown when num>3 | Shown for 5, hidden for 2 | ✅ | [5](evidence/simple/SE-501-507_initial_p2.png), [2](evidence/simple/SE-503_num-2.png) |
| SE-504 | Boolean driver on → off | Boolean shown when bool=true | Shown on, hidden off | ✅ | [on](evidence/simple/SE-501-507_initial_p2.png), [off](evidence/simple/SE-501-502-504_bool-off_p2.png) |
| SE-505 | Select driver Option 1 → Option 2 | Select locked when select=opt-1 | opt-1 lock; opt-2 dropdown chevron | ✅ | [opt-1](evidence/simple/SE-501-507_initial_p2.png), [opt-2](evidence/simple/SE-505_select-opt2.png) |
| SE-506 | Date set → clear driver → fill/clear target → set driver | DateTime required when date set | Set: Submit disabled while empty. Cleared: Submit stayed disabled until target edited. Set again: Submit disabled immediately | ⚠️ O1 | [initial](evidence/simple/SE-501-507_initial_p1.png), [driver empty](evidence/simple/SE-506_date-driver-empty_p1.png), [target filled](evidence/simple/SE-506_target-filled.png), [target cleared](evidence/simple/SE-506_target-cleared_driver-empty.png), [driver set](evidence/simple/SE-506_driver-set_p1.png), [submit](evidence/simple/SE-506_driver-set_submit.png) |
| SE-507 | TextArea driver "Anna…" → "Ana" | Comment shown when TextArea has "nn" | Shown with "nn", hidden after change | ✅ | [nn](evidence/simple/SE-501-502-504_bool-off_p2.png), [no nn](evidence/simple/SE-507_textarea-no-nn.png) |

### 6. Nested expression

Initial drivers: name "Anna Nowak", age 30, sex Woman (sex-2) → nested `and(...)` = true.

| ID | Steps | Expected | Actual | Status | Evidence |
|--|--|--|--|--|--|
| SE-601 | True: touch+clear, Submit. Sex → Man. Re-edit | required when name filled, age>18 & sex=sex-2 | True: "Required field", Submit disabled. False + re-edit: cleared | ⚠️ O1 | [required](evidence/simple/SE-601_true_touched-cleared_submit.png), [stale](evidence/simple/SE-601-604_sex-Man_age30.png), [re-edit](evidence/simple/SE-601_false_reedit.png) |
| SE-602 | True; Man; restore; clear name | shown when expression true | Shown when true; hidden for Man and for empty name | ✅ | [true](evidence/simple/SE-601-604_initial.png), [Man](evidence/simple/SE-601-604_sex-Man_age30.png), [restored](evidence/simple/SE-601-604_restored-true.png), [name empty](evidence/simple/SE-602-603_name-empty.png) |
| SE-603 | True; Man; restore; clear name | locked when expression true | Locked when true; editable for Man / empty name | ✅ | same as SE-602 |
| SE-604 | Woman/30, Man/30, Man/10, Prefer not to say/10 | shown when sex=sex-1 OR age>18 | Shown for first three; hidden for sex-3/10 | ✅ | [Woman/30](evidence/simple/SE-601-604_initial.png), [Man/30](evidence/simple/SE-601-604_sex-Man_age30.png), [Man/10](evidence/simple/SE-604_sex-Man_age10.png), [sex-3/10](evidence/simple/SE-604_sex-3_age10.png) |
| SE-604b | – | crashes form | Out of scope (crash cases) | N/A | – |
| SE-604c | – | predicted crash | Out of scope (crash cases) | N/A | – |
| SE-604d | – | predicted crash | Out of scope (crash cases) | N/A | – |
| SE-605 | Checked `GET se-6-nested` | shown when all conditions met | Field not in served form | ⛔ | – |
| SE-606 | Checked `GET se-6-nested` | shown when sex=sex-1 | Field not in served form | ⛔ | – |

### 7. Cascading dependencies

| ID | Steps | Expected | Actual | Status | Evidence |
|--|--|--|--|--|--|
| SE-701 | A=true: clear B, Submit. Refill B. A=false, Submit | B shown+required when A=true | A=true: shown, "Required field" when empty. A=false: hidden, POST 200 | ✅ | [initial](evidence/simple/SE-701-702_initial.png), [B required](evidence/simple/SE-701_B-empty_submit.png), [A off](evidence/simple/SE-701-702_A-off.png), [posted](evidence/simple/SE-701-702_A-off_submit.png) |
| SE-702 | Clear B; refill B; clear C + Submit; refill C; A=false | C shown+required when B has value | B empty → C hidden; B filled → C shown; C empty → "Required field". With A=false, B is hidden but keeps "B2", so C stays visible and B is posted | ✅ (by design, O2) | [B empty](evidence/simple/SE-702_B-empty.png), [B filled](evidence/simple/SE-702_B-filled.png), [C required](evidence/simple/SE-702_C-empty_submit.png), [A off](evidence/simple/SE-701-702_A-off.png) |

### 8. Negative / error handling

| ID | Steps | Expected | Actual | Status | Evidence |
|--|--|--|--|--|--|
| SE-801 | Open section 8 | unknown field = empty → hidden, no crash | Form loaded (GET 200); `ghost-ref` not rendered; only the error comment shown | ✅ | [initial](evidence/simple/SE-801_initial.png) |
