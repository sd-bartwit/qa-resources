# Simple Expressions – new operators (simple_expressions 2.0.0), app 5.5.0, Wizard layout (2026-12-09)

Scope: only the cases added after US-1351012 (🆕 in [Simple Expressions - Test Permutations.md](../Simple%20Expressions%20-%20Test%20Permutations.md)) plus SE-604b–d, which were expected to crash before 5.5.0.
Form: local `Form_Wizard_SimpleExpression.json` loaded via HTTP Toolkit overwrite · acceptance · Android `RZCX11MXGXT` · 19:53–20:17 (one logout in step 5, step re-run from a fresh page).
Evidence: [evidence/wizard-new/](evidence/wizard-new/) – multi-page screenshots are stitched side by side.

| ID | Expression | Steps (test script row) | Result | Evidence |
|--|--|--|--|--|
| SE-209 | `and( #toggle-a, not( #toggle-b ), true )` | 2: rows 0, 2, 3, 4 | ✅ shown only for A on / B off | [0](evidence/wizard-new/S2-0_A-on_B-off.png), [2](evidence/wizard-new/S2-2_A-on_B-on.png), [3](evidence/wizard-new/S2-3_A-off_B-on.png), [4](evidence/wizard-new/S2-4_A-off_B-off.png) |
| SE-210 | `OR( #toggle-a, #toggle-b, false )` | 2: rows 0, 2, 3, 4 | ✅ hidden only for A off / B off | same as SE-209 |
| SE-211 | `if( #toggle-a, not( #toggle-b ), #toggle-b )` | 2: rows 0, 2, 3, 4 | ✅ shown for A on/B off and A off/B on | same as SE-209 |
| SE-304 | `eq( #age, "30" )` | 3: rows 0–3 | ✅ shown only at 30 | [30](evidence/wizard-new/S3-0_age30.png), [18](evidence/wizard-new/S3_age18.png), [65](evidence/wizard-new/S3_age65.png) |
| SE-305 | `gt( add( #age, 5 ), 25 )` | 3: rows 0–3 | ✅ shown 30/65, hidden 18; age empty → hidden, no crash, form recovers when age is set again | [empty](evidence/wizard-new/S3_ageempty.png) |
| SE-408 | `#name` | 4: rows 0–2 | ✅ shown for "Anna"/"Ana", hidden when empty | [0](evidence/wizard-new/S4-0_start.png), [1](evidence/wizard-new/S4-1_name-Ana.png), [2](evidence/wizard-new/S4-2_name-empty.png) |
| SE-409 | `startswith( lower( #name ), "an" )` | 4: rows 0–2 | ✅ shown for "Anna"/"Ana", hidden when empty | same as SE-408 |
| SE-410 | `in( #color, ['1','3'] )` | 4: rows 0, 3 | ✅ hidden for Green, shown for Blue | [3](evidence/wizard-new/S4-3_Blue_email-abc.png) |
| SE-411 | `gt( len( #name ), 3 )` | 4: rows 0–1 | ✅ shown for "Anna", hidden for "Ana" | [1](evidence/wizard-new/S4-1_name-Ana.png) |
| SE-412 | `match( #email, "@" )` | 4: rows 0, 3 | ✅ shown for test@test.com, hidden for "abc" | [3](evidence/wizard-new/S4-3_Blue_email-abc.png) |
| SE-508 | `in( "ms-2", #type-multi-driver )` | 5: rows 0, 3, 4 | ✅ shown only with Option B selected | [3](evidence/wizard-new/S5-3_multi-A+B.png), [4](evidence/wizard-new/S5-4_multi-cleared.png) |
| SE-509 | `empty( #type-multi-driver )` | 5: rows 0, 4 | ✅ shown only when nothing is selected | [4](evidence/wizard-new/S5-4_multi-cleared.png) |
| SE-510 | `contains( #type-multi-driver, "ms-1" )` | 5: rows 0, 3 | ✅ always hidden (runtime error → false), no crash | [3](evidence/wizard-new/S5-3_multi-A+B.png) |
| SE-511 | `gt( #type-date-driver, "2026-06-01" )` | 5: rows 0, 5, 6 | ✅ hidden for 01-01-2026, shown for 01-12-2026, hidden after clearing (see note) | [5](evidence/wizard-new/S5-5b_date-set.png), [6](evidence/wizard-new/S5-6b_date-cleared_focus-moved.png) |
| SE-604b | `or( or(…), gt(…) )` | 6: rows 0, 2–4 | ✅ form loads (no crash, unlike before 5.5.0); shown/hidden as expected | [0](evidence/wizard-new/S6-0_start.png), [2](evidence/wizard-new/S6-2_Man.png), [3](evidence/wizard-new/S6-3_Man_age10.png), [4](evidence/wizard-new/S6-4_sex3_age10.png) |
| SE-604c | `or( and(…), eq(…) )` | 6: rows 0, 2–4 | ✅ as expected | same as SE-604b |
| SE-604d | `or( not(…), gt(…) )` | 6: rows 0, 2–4 | ✅ as expected | same as SE-604b |
| SE-607 | `if( eq(sex,"sex-1"), gt(age,18), not( empty(name) ) )` | 6: rows 0, 2–4 | ✅ shown Woman/30, Man/30, sex-3/10; hidden Man/10 | same as SE-604b |
| SE-802 | `defined( #ghost )` | 8: row 0 | ✅ hidden, no crash | [0](evidence/wizard-new/S8-0_start.png) |
| SE-803 | `not( gt( div( 10, 0 ), 1 ) )` | 8: row 0 | ✅ hidden (division by zero → false), no crash | [0](evidence/wizard-new/S8-0_start.png) |

**Result: 20/20 pass.** Confirmed on device: the app passes DateTime values to expressions as ISO text, so `gt`/`lt` on dates work.

**Note (test technique, not a defect):** a cleared Date driver is only picked up after focus leaves the field. The first SE-511 check, read while the date field still had focus, showed SE-511 as still visible ([S5-6_date-empty](evidence/wizard-new/S5-6_date-empty.png)); after moving focus to another field it was hidden.