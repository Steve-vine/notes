---
id: 01M9G563ZFFR6PC1DX19BB1CC2
created: 2026-12-10T14:19:46.031982Z
updated: 2026-12-10T14:19:49.223223Z
type: task
title: 'Devices: two rows a person split or called "not the same" can be merged again by hand, with a reason (NEEDS STEVE''S YES)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2511
sprint: sajrxtp
assignee: steve
label:
- feature
priority: low
task_status: todo
---
Found in pre-UAT of COM-2498 (10 Dec). Once someone splits a device or says two rows are **Not the same**, Compass never suggests them together again. Nothing on screen joins them afterwards, because Merge is only offered on a suggestion. A slip is permanent unless someone edits the database. That's against the spirit of ADR 0163, where something closed by mistake can be reopened with a reason.

## Proposal (for Steve to accept or drop)
- On a device's pop-up: **Merge with another device…**: pick a row (search by name or serial), give a reason, and it's one row, joined "By hand". It's in Activity like any merge.
- Or, smaller: wherever a "not the same" pair is shown, a way to **Take back "not the same"** with a reason, which brings the suggestion back.

## Done when
- [ ] Steve has chosen one (or neither).
- [ ] A person can undo a mistaken split or "Not the same" on screen, with a reason in Activity.

Do not start until Steve says yes. On the chain only if it needs an API change (it would).