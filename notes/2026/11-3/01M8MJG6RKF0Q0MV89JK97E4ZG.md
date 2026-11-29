---
id: 01M8MJG6RKF0Q0MV89JK97E4ZG
created: 2026-11-29T21:13:43.955085Z
updated: 2026-11-29T21:33:24.524831Z
type: task
title: 'Saving a custom server check updates its company panel at once: no "A Draft can''t be switched on" after it''s Saved'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2298
sprint: srsrrbg
assignee: steve
label:
- bug
priority: low
task_status: active
---
**Independent** (screen only). Fix forward for COM-2254. Found in the pre-UAT pass on 29 Nov.

## What went wrong
On a custom server check's page (CHC-28), after its trial came back I pressed **Save**. The top of the page changed to **Saved**, and its history recorded "State: Draft → Saved". But the "For E2E Test Company" panel lower down still read "**A Draft can't be switched on: try it and save it first.**", with its On/Off switch greyed out. Only reloading the page made the switch usable.

Someone following the screen would think the save hadn't worked, or that something more was needed.

## After the fix
- Pressing Save on a Draft check refreshes the company panel straight away: the "A Draft can't be switched on" line goes and the switch can be used, without reloading.

**Done when:** on staging, saving a tried Draft check lets you switch it on for the company at once, without reloading.

Screenshots: ~/compass-uat/133/COM-2254/ (draft-saved, switch-on-before-save).