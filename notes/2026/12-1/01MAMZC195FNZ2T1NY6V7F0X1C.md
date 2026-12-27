---
id: 01MAMZC195FNZ2T1NY6V7F0X1C
created: 2026-12-24T21:30:02.405123Z
updated: 2026-12-27T09:48:49.092379Z
type: task
title: A Polaris value-rule test fails on main since COM-2714 and COM-2715 landed together
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2719
sprint: shmmcvn
comments:
- id: 01MAN1S8NYNYYAA04DMNX7E34A
  author: Steve Vine
  at: 2026-12-24T22:12:13.117871Z
  text: 'Merged as #2706 (2ca442aef). The test now hands both assets'' owners back to the rules first, which is what COM-2714 intends for an owner set when an asset is added. Both value-rule test files passed locally against real Postgres (6 tests). COM-2717''s pull request then passed the full suite on the fixed main. Test-only: nothing on screen changes, so there''s nothing to check on staging.'
assignee: steve
label: null
priority: high
task_status: done
---
Found 24 Dec: COM-2718's pull request is red on `test_polaris_previews_adds_and_removes_value_rules`, and so is main.
- COM-2715's test adds web-01 without naming an owner, so whoever added it owns it. It then expects a value rule to set web-01's owner.
- Since COM-2714, an owner given when an asset is added by hand counts as set by hand, so the rule holds it instead. Each PR passed on its own; together they fail.
- The product behaves as COM-2714 intends. Only the test is out of date.

**Done when:** the test hands web-01's and db-01's owners back to the rules first, still checks that a rule sets an owner by name and that a person's criticality holds, and main's integration suite is green again. No change anyone would notice.