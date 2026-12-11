---
id: 01M9J33H8RRVY8JPCZ9SRKGA9N
created: 2026-12-11T08:21:53.048029Z
updated: 2026-12-11T11:57:23.450846Z
type: task
title: 'Merge with another device…: two choices that read the same say what tells them apart (gone, last seen)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2530
sprint: sajrxtp
assignee: steve
label:
- bug
priority: low
task_status: active
---
Found in Claude's staging check of COM-2511 on staging 31446d289 (10 Dec, E2E Test Company, E2E Admin A). Screenshot: ~/compass-uat/sajrxtp/COM-2511/merge-window.png.

## What's wrong
On E2E-LT-09's window, Merge with another device… and a search for "E2E-LT-09" list two choices with exactly the same label: "E2E-LT-09 (from Fake SentinelOne (staging test, COM-2502))". Neither has a serial number and both come from the same source, so nothing else names them. Only the small line beneath differs ("Last seen 10 Dec 2026" against "Gone from every source"). On screen they can be told apart. A screen reader hears the same name twice, so someone could merge the wrong record. The same tie can show in the window's title once one is picked, and on two "Same device?" pills on one row (COM-2516).

## Done when
- [ ] When two choices would still read the same after serial number and source, each label adds what differs, gone or when last seen (e.g. "E2E-LT-09 (from Fake SentinelOne, gone)"). The same naming is used in the window's title and on the pills.
- [ ] A screen reader names each choice differently (the accessible name, not only the line beneath).
- [ ] Test: two same-named, same-source devices without serials, one gone, get different labels.
- [ ] Staging: the E2E-LT-09 search above shows two different labels.

Independent (front end only, no API change).

Steve, 11 Dec: log it, don't start the work yet.