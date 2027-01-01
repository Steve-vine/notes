---
id: 01MB8D116AM023H4R4GGWFS2SP
created: 2027-01-01T10:34:16.138834Z
updated: 2027-01-01T11:34:49.510399Z
type: task
title: Four tests fail at the turn of a year or quarter, blocking every PR
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2802
sprint: st5307n
comments:
- id: 01MB8GFTP87Q5YQEMFAJ10CAWA
  author: Steve Vine
  at: 2027-01-01T11:34:46.728705Z
  text: 'Tests only, so nothing to see on screen. Four tests that assumed the date wasn''t at the turn of a year or quarter now pass on 1 January; the full CI run was green. PR #2771, merged.'
assignee: steve
label:
- bug
priority: high
task_status: review
---
## Why

On 1 Jan 2027 the backend tests failed on every PR, whatever it changed, so nothing could merge. Compass itself is fine: the tests assumed the wrong thing about dates.

## Cause

- Three took "a day or two ago" to be in the same year or quarter as today (`test_dsr_compliance`, `test_collection_quarterly_yearly_checks`, `test_sap_exercises`).
- One used a fixed date, 31 Jan 2027, as "a long way off" (`test_collection_keys_in_secrets`).

## Done when

- All four pass on 1 January and on any other day.
- Nothing in the app changes.