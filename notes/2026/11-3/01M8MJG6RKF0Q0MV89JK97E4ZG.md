---
id: 01M8MJG6RKF0Q0MV89JK97E4ZG
created: 2026-11-29T21:13:43.955085Z
updated: 2026-11-29T21:48:00.487279Z
type: task
title: 'Saving a custom server check updates its company panel at once: no "A Draft can''t be switched on" after it''s Saved'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2298
sprint: srsrrbg
comments:
- id: 01M8MMEVDBGRDNPTW64D5VVVPP
  author: Steve Vine
  at: 2026-11-29T21:47:56.715832Z
  text: |-
    Built: PR #2306, merged to main (goes to staging with the next deploy).

    What people now see:
    - On a custom server check's page, pressing Save on a tried Draft refreshes the "For <company>" panel straight away: "A Draft can't be switched on: try it and save it first." goes and the On/Off switch can be used, with no reload.
    - The same happens after any change to the check, so the panel never lags behind it: editing the question or rule (which takes it back to Draft) greys the switch again at once.

    Tests: a Draft's panel says it can't be switched on with the switch greyed out; after Save the line is gone and the switch is usable without reloading. The test fails without the fix.
assignee: steve
label:
- bug
priority: low
task_status: review
---
**Independent** (screen only). Fix forward for COM-2254. Found in the pre-UAT pass on 29 Nov.

## What went wrong
On a custom server check's page (CHC-28), after its trial came back I pressed **Save**. The top of the page changed to **Saved**, and its history recorded "State: Draft → Saved". But the "For E2E Test Company" panel lower down still read "**A Draft can't be switched on: try it and save it first.**", with its On/Off switch greyed out. Only reloading the page made the switch usable.

Someone following the screen would think the save hadn't worked, or that something more was needed.

## After the fix
- Pressing Save on a Draft check refreshes the company panel straight away: the "A Draft can't be switched on" line goes and the switch can be used, without reloading.

**Done when:** on staging, saving a tried Draft check lets you switch it on for the company at once, without reloading.

Screenshots: ~/compass-uat/133/COM-2254/ (draft-saved, switch-on-before-save).