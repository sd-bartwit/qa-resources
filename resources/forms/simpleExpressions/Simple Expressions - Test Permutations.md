# Simple Expressions – Regression Test Permutations

> 💡 This document is essentially a set of test cases which can be manually executed with Form JSON responses created specifically for simple expression regressions.

## How to use this document

Each section matches one section (Simple layout) / step (Wizard layout) of the regression form and has two tables:

1. **Test script** – follow the rows top to bottom on the open section/step. Row 0 is the state right after opening; every next row changes **only the drivers listed** and keeps the result of the previous row.
2. **Reference** – the expression behind each SE-id (the field labels in the app start with the same SE-id).


> Required state is not visible until validation runs – always "type a character, clear it" in the target field to check it. When a field stops being required, edit it once more to clear a stale error (known observation O1).

## Known engine limitations (confirmed during testing)

Since app 5.5.0 (US-1351012) expressions are parsed and evaluated by the `simple_expressions` 2.0.0 package.

- **Symbol operators not supported** (`!`, `&`, `|`, `>`, `>=`, `<`, `<=`) — use the function forms.
- **A syntax error in any expression fails the whole form load** — there is no per-field fallback.
- **Runtime errors do not crash the form** — maths on an empty value, division by zero or an invalid argument (e.g. `contains` on a list) make the expression `false`.
- **Circular references** — two fields referencing each other caused an infinite load before 5.5.0; not retested with the new package.

---

## 1. Constants (non-expression values)

No drivers – values are fixed in the JSON.

### Test script

| Step | Action | Check | Expected |
|--|--|--|--|
| 0 | Open section/step | SE-001, SE-002, SE-005, SE-007 | SE-001 shown · SE-002 hidden · SE-005 locked · SE-007 locked, value "Prefilled" |
| 1 | Tap SE-005, then type in SE-006 | SE-005, SE-006 | SE-005 does not open the keyboard · SE-006 accepts the text |
| 2 | Type in SE-003 and SE-004, clear both, press Submit/Confirm | SE-003, SE-004, SE-007 | SE-003 required · SE-004 optional · SE-007 no error |
| 3 | Reopen the section, leave SE-003 untouched and empty, press Submit/Confirm | SE-003 | Submit/Confirm blocked by SE-003 (known F1: currently not validated when untouched) |

### Reference

| ID | Field | Property | Value |
|--|--|--|--|
| SE-001 | const-visible-true | visible | `true` |
| SE-002 | const-visible-false | visible | `false` |
| SE-003 | const-required-true | required | `true` |
| SE-004 | const-required-false | required | `false` |
| SE-005 | const-readonly-true | readOnly | `true` |
| SE-006 | const-readonly-false | readOnly | `false` |
| SE-007 | const-required-readonly | required + readOnly | `true` + `true` |

## 2. Single reference & boolean logic

Drivers: `toggle-a` (Boolean, starts **on**), `toggle-b` (Boolean, starts **off**).

### Test script

| Step | Set drivers | Check | Expected |
|--|--|--|--|
| 0 | – (A on, B off) | SE-201…SE-211 | SE-201 shown · SE-203 locked · SE-204 hidden · SE-205 hidden · SE-206 shown · SE-207 shown · SE-208 shown · SE-209 shown · SE-210 shown · SE-211 shown |
| 1 | – (type in SE-202, clear it) | SE-202 | SE-202 required |
| 2 | B → **on** (A on, B on) | SE-205…SE-211 | SE-205 shown · SE-206 shown · SE-207 hidden · SE-208 hidden · SE-209 hidden · SE-210 shown · SE-211 hidden |
| 3 | A → **off** (A off, B on) | SE-201…SE-211 | SE-201 hidden · SE-202 optional (edit once to clear stale error) · SE-203 editable · SE-204 shown · SE-205 hidden · SE-206 shown · SE-207 shown · SE-208 hidden · SE-209 hidden · SE-210 shown · SE-211 shown |
| 4 | B → **off** (A off, B off) | SE-205…SE-211 | SE-205 hidden · SE-206 hidden · SE-207 shown · SE-208 hidden · SE-209 hidden · SE-210 hidden · SE-211 hidden |

### Reference

| ID | Field | Property | Expression | Covers |
|--|--|--|--|--|
| SE-201 | ref-visible | visible | `#toggle-a` | field reference |
| SE-202 | ref-required | required | `#toggle-a` | field reference |
| SE-203 | ref-readonly | readOnly | `#toggle-a` | field reference |
| SE-204 | ref-not | visible | `not( #toggle-a )` | `not` |
| SE-205 | logic-and | visible | `and( #toggle-a, #toggle-b )` | `and` |
| SE-206 | logic-or | visible | `or( #toggle-a, #toggle-b )` | `or` |
| SE-207 | logic-not-and | visible | `not( and( #toggle-a, #toggle-b ) )` | `not` + `and` |
| SE-208 | logic-and-notb | visible | `and( #toggle-a, not( #toggle-b ) )` | `and` + `not` |
| SE-209 🆕 | logic-and-3args | visible | `and( #toggle-a, not( #toggle-b ), true )` | `and` with 3 arguments |
| SE-210 🆕 | logic-or-upper-3args | visible | `OR( #toggle-a, #toggle-b, false )` | `or` with 3 arguments, upper-case operator name |
| SE-211 🆕 | logic-if | visible | `if( #toggle-a, not( #toggle-b ), #toggle-b )` | `if` (condition, then, else) |

## 3. Numeric comparison

Driver: `age` (Numeric, starts **30**).

### Test script

| Step | Set drivers | Check | Expected |
|--|--|--|--|
| 0 | – (age 30) | SE-301…SE-305 | SE-301 shown · SE-302 shown · SE-303 shown · SE-304 shown · SE-305 shown |
| 1 | age → **18** (lower boundary) | SE-301…SE-305 | SE-301 hidden · SE-302 shown · SE-303 hidden · SE-304 hidden · SE-305 hidden |
| 2 | age → **65** (upper boundary) | SE-301…SE-305 | SE-301 shown · SE-302 hidden · SE-303 hidden · SE-304 hidden · SE-305 shown |
| 3 | age → **empty** | SE-301…SE-305 | all hidden, no crash · SE-305 hidden because `add` cannot calculate with an empty age – the app treats that error as `false` |

### Reference

| ID | Field | Property | Expression | Covers |
|--|--|--|--|--|
| SE-301 | num-gt | visible | `gt( #age, 18 )` | `gt`, empty value → `false` |
| SE-302 | num-lt | visible | `lt( #age, 65 )` | `lt`, empty value → `false` |
| SE-303 | num-eq | visible | `eq( #age, 30 )` | `eq` on a number |
| SE-304 🆕 | num-eq-string | visible | `eq( #age, "30" )` | `eq` matches a number with number-like text |
| SE-305 🆕 | num-add | visible | `gt( add( #age, 5 ), 25 )` | maths operator; runtime error → `false` |

## 4. String / empty / contains

Drivers: `name` (Text, starts **"Anna"**), `email` (Text, starts **"test@test.com"**), `color` (Select Red=1 / Green=2 / Blue=3, starts **Green**).

### Test script

| Step | Set drivers | Check | Expected |
|--|--|--|--|
| 0 | – (name "Anna", email filled, color Green) | SE-401…SE-412 | SE-401 hidden · SE-403 shown · SE-404 shown · SE-408 shown · SE-409 shown · SE-410 hidden · SE-411 shown · SE-412 shown |
| 1 | name → **"Ana"** | SE-401, SE-404, SE-408, SE-409, SE-411 | SE-401 hidden · SE-404 hidden · SE-408 shown · SE-409 shown · SE-411 hidden |
| 2 | name → **empty** | SE-401, SE-408, SE-409 | SE-401 shown · SE-408 hidden · SE-409 hidden |
| 3 | color → **Blue**, email → **"abc"** | SE-403, SE-410, SE-412 | SE-403 hidden · SE-410 shown · SE-412 hidden |

### Reference

| ID | Field | Property | Expression | Covers |
|--|--|--|--|--|
| SE-401 | str-empty | visible | `empty( #name )` | `empty` |
| SE-403 | str-eq-select | visible | `eq( #color, "2" )` | `eq` on a Select id |
| SE-404 | str-contains | visible | `contains( #name, "nn" )` | `contains` |
| SE-408 🆕 | str-truthy-ref | visible | `#name` | text reference as condition (filled = true, empty = false) |
| SE-409 🆕 | str-startswith-lower | visible | `startswith( lower( #name ), "an" )` | `startswith`, `lower` |
| SE-410 🆕 | str-in-list | visible | `in( #color, ['1','3'] )` | `in`, list literal, single quotes |
| SE-411 🆕 | str-len | visible | `gt( len( #name ), 3 )` | `len` |
| SE-412 🆕 | str-match | visible | `match( #email, "@" )` | `match` (regex) |

## 5. Field type coverage

Drivers: `type-bool-driver` (Boolean, **on**), `type-num-driver` (Numeric, **5**), `type-date-driver` (DateTime, **01-01-2026**), `type-select-driver` (Select, **Option 1**), `type-textarea-driver` (TextArea, **"Anna / Second line"**), `type-multi-driver` (MultiSelect, **Option A**). Targets cover every field type and all three properties.

### Test script

| Step | Set drivers | Check | Expected |
|--|--|--|--|
| 0 | – (start values) | SE-502…SE-511 | SE-502 locked · SE-503 shown · SE-504 shown · SE-505 locked · SE-506 required (Submit/Confirm disabled while empty) · SE-507 shown · SE-508 hidden · SE-509 hidden · SE-510 hidden · SE-511 hidden |
| 1 | Boolean → **off** | SE-502, SE-504 | SE-502 editable · SE-504 hidden |
| 2 | Numeric → **2**, Select → **Option 2**, TextArea → **"Ana"** | SE-503, SE-505, SE-507 | SE-503 hidden · SE-505 editable · SE-507 hidden |
| 3 | MultiSelect → **Option A + Option B** | SE-508, SE-510 | SE-508 shown · SE-510 hidden |
| 4 | MultiSelect → **nothing selected** | SE-508, SE-509 | SE-508 hidden · SE-509 shown |
| 5 | Date → **01-12-2026** | SE-506, SE-511 | SE-506 required · SE-511 shown |
| 6 | Date → **empty** | SE-506, SE-511 | SE-506 optional (edit once to clear stale error) · SE-511 hidden |

### Reference

| ID | Field | Target type | Property | Expression | Covers |
|--|--|--|--|--|--|
| SE-502 | type-multiline-target | TextArea | readOnly | `#type-bool-driver` | Boolean → TextArea |
| SE-503 | type-numeric-target | Numeric | visible | `gt( #type-num-driver, 3 )` | Numeric → Numeric |
| SE-504 | type-bool-target | Boolean | visible | `#type-bool-driver` | Boolean → Boolean |
| SE-505 | type-select-target | Select | readOnly | `eq( #type-select-driver, "opt-1" )` | Select → Select |
| SE-506 | type-date-target | DateTime | required | `not( empty( #type-date-driver ) )` | DateTime → DateTime |
| SE-507 | type-comment | Comment | visible | `contains( #type-textarea-driver, "nn" )` | TextArea → Comment |
| SE-508 🆕 | type-multi-in | Text | visible | `in( "ms-2", #type-multi-driver )` | MultiSelect value is a list → `in` |
| SE-509 🆕 | type-multi-empty | Text | visible | `empty( #type-multi-driver )` | empty MultiSelect → `empty` |
| SE-510 🆕 | type-multi-contains | Text | visible | `contains( #type-multi-driver, "ms-1" )` | `contains` on a list → runtime error → always hidden |
| SE-511 🆕 | type-date-gt | Text | visible | `gt( #type-date-driver, "2026-06-01" )` | `gt` on a date (compared as ISO text) |

## 6. Nested expression

Drivers: `person-name` (Text, **"Anna Nowak"**), `person-age` (Numeric, **30**), `person-sex` (Select Man=sex-1 / Woman=sex-2 / Prefer not to say=sex-3, **Woman**).

### Test script

| Step | Set drivers | Check | Expected |
|--|--|--|--|
| 0 | – (Anna Nowak, 30, Woman) | SE-602…SE-607 | form loads (no crash) · SE-602 shown · SE-604 shown · SE-604b shown · SE-604c shown · SE-604d shown · SE-606 hidden · SE-607 shown |
| 1 | – (type in SE-601, clear it) | SE-601 | SE-601 required |
| 2 | sex → **Man** | SE-601…SE-607 | SE-601 optional (edit once to clear stale error) · SE-602 hidden · SE-604 shown · SE-604b shown · SE-604c shown · SE-604d shown · SE-606 shown · SE-607 shown |
| 3 | age → **10** | SE-604…SE-607 | SE-604 shown · SE-604b shown · SE-604c shown · SE-604d hidden · SE-606 shown · SE-607 hidden |
| 4 | sex → **Prefer not to say** | SE-604…SE-607 | SE-604 hidden · SE-604b hidden · SE-604c hidden · SE-604d shown · SE-606 hidden · SE-607 shown |
| 5 | sex → **Woman**, age → **30**, name → **empty** | SE-601…SE-607 | SE-601 optional · SE-602 hidden · SE-604 shown · SE-604b shown · SE-604c hidden · SE-604d shown · SE-607 hidden |

### Reference

| ID | Field | Property | Expression | Covers |
|--|--|--|--|--|
| SE-601 | nested-required | required | `and( not( empty( #person-name ) ), and( gt( #person-age, 18 ), eq( #person-sex, "sex-2" ) ) )` | nested `and` on `required` |
| SE-602 | nested-visible | visible | same as SE-601 | nested `and` on `visible` |
| SE-604 | nested-or | visible | `or( eq( #person-sex, "sex-1" ), gt( #person-age, 18 ) )` | `or` of comparisons |
| SE-604b | nested-or-or | visible | `or( or( eq( #person-sex, "sex-1" ), eq( #person-sex, "sex-2" ) ), gt( #person-age, 18 ) )` | `or` inside `or` (crashed the form before 5.5.0) |
| SE-604c | nested-or-and | visible | `or( and( gt( #person-age, 18 ), not( empty( #person-name ) ) ), eq( #person-sex, "sex-1" ) )` | `and` inside `or` |
| SE-604d | nested-or-not | visible | `or( not( eq( #person-sex, "sex-1" ) ), gt( #person-age, 18 ) )` | `not` inside `or` |
| SE-606 | nested-not-not | visible | `not( not( eq( #person-sex, "sex-1" ) ) )` | double `not` |
| SE-607 🆕 | nested-if | visible | `if( eq( #person-sex, "sex-1" ), gt( #person-age, 18 ), not( empty( #person-name ) ) )` | `if` with nested conditions |

## 7. Cascading dependencies

Drivers: chain `chain-a` (Boolean, **on**) → `chain-b` (Text, **"B value"**) → `chain-c` (Text, **"C value"**).

### Test script

| Step | Set drivers | Check | Expected |
|--|--|--|--|
| 0 | – (A on, B and C filled) | SE-701, SE-702 | B shown · C shown |
| 1 | B → **empty** | SE-701, SE-702 | B required · C hidden |
| 2 | B → **"B2"** | SE-702 | C shown, keeps "C value" |
| 3 | C → **empty** | SE-702 | C required |
| 4 | C → **"C2"**, A → **off** | SE-701, SE-702 | B hidden · C stays shown (hidden B keeps "B2" – by design) |

### Reference

| ID | Field | Property | Expression |
|--|--|--|--|
| SE-701 | chain-b | required + visible | `#chain-a` |
| SE-702 | chain-c | required + visible | `not( empty( #chain-b ) )` |

## 8. Negative / error handling

### Test script

| Step | Action | Check | Expected |
|--|--|--|--|
| 0 | Open section/step | SE-801…SE-803 | form loads, no crash · SE-801, SE-802, SE-803 hidden · only the error comment is shown |

### Reference

| ID | Field | Property | Expression | Covers |
|--|--|--|--|--|
| SE-801 | ghost-ref | visible | `not( empty( #ghost ) )` | unknown field = empty |
| SE-802 🆕 | ghost-defined | visible | `defined( #ghost )` | `defined` on an unknown field |
| SE-803 🆕 | runtime-div-zero | visible | `not( gt( div( 10, 0 ), 1 ) )` | division by zero → runtime error → `false` (no crash) |

---

## Expression reference

How each operator used in this document works (`simple_expressions` 2.0.0). "Empty" means the field has no value (`null`), an empty text or an empty MultiSelect.

| Operator | What it does | Example | Result in example | Used in |
|--|--|--|--|--|
| `true` / `false` | Fixed value, no driver | `true` | always true | SE-001…SE-007 |
| `#fieldId` | Uses the value of another field. A Boolean is used as is; any other value counts as true when filled and false when empty or `0` | `#toggle-a` | true when toggle A is on | SE-201, SE-408 |
| `not( x )` | Reverses true and false | `not( #toggle-a )` | true when toggle A is off | SE-204 |
| `and( x, y, … )` | True only when **all** arguments are true; accepts 2 or more | `and( #toggle-a, #toggle-b )` | true when both toggles are on | SE-205, SE-209 |
| `or( x, y, … )` | True when **at least one** argument is true; accepts 2 or more | `or( #toggle-a, #toggle-b )` | true when at least one toggle is on | SE-206, SE-210 |
| `if( condition, then, else )` | If the condition is true, returns the *then* result, otherwise the *else* result | `if( #toggle-a, not( #toggle-b ), #toggle-b )` | A on: true when B is off · A off: true when B is on | SE-211, SE-607 |
| `eq( a, b )` | True when both values are equal. A number also equals the same number written as text | `eq( #age, "30" )` | true when age is 30 | SE-303, SE-304, SE-403 |
| `gt( a, b )` / `lt( a, b )` | Greater than / less than. Numbers are compared as numbers, texts and dates alphabetically. False when a value is empty | `gt( #age, 18 )` | true when age is 19 or more | SE-301, SE-302, SE-511 |
| `contains( text, part )` | True when the text contains the part. Works on text only; on a list it is an error, so false | `contains( #name, "nn" )` | true for "Anna", false for "Ana" | SE-404, SE-507, SE-510 |
| `startswith( text, part )` | True when the text starts with the part | `startswith( lower( #name ), "an" )` | true for "Anna" | SE-409 |
| `lower( text )` | Converts the text to lower case | `lower( "Anna" )` | "anna" | SE-409 |
| `len( value )` | Number of characters of a text or items in a list; 0 when empty | `gt( len( #name ), 3 )` | true for "Anna" (4), false for "Ana" (3) | SE-411 |
| `match( text, pattern )` | True when the text matches the regular expression | `match( #email, "@" )` | true when the email contains "@" | SE-412 |
| `in( value, list )` | True when the value is one of the list items | `in( #color, ['1','3'] )` | true for Red or Blue | SE-410, SE-508 |
| `[ … ]` | List of values written in the expression | `['1','3']` | list with "1" and "3" | SE-410 |
| `empty( x )` | True when the value is empty | `empty( #name )` | true when the name is cleared | SE-401, SE-506, SE-509, SE-801 |
| `defined( x )` | True when the value exists and is not null; false for a field that is not in the form | `defined( #ghost )` | false | SE-802 |
| `add( a, b, … )` | Adds numbers. Error when a value is empty or not a number, so the expression is false | `gt( add( #age, 5 ), 25 )` | true when age is more than 20 | SE-305 |
| `div( a, b )` | Divides numbers. Dividing by 0 is an error, so the expression is false | `gt( div( 10, 0 ), 1 )` | error → false | SE-803 |

Operator names are case-insensitive (`OR` = `or`). Text values can use double, single or backtick quotes (`"2"`, `'2'`).