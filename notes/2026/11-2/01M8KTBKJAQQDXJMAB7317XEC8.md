---
id: 01M8KTBKJAQQDXJMAB7317XEC8
created: 2026-11-29T14:11:47.402197Z
updated: 2026-11-29T14:11:54.210393Z
type: task
title: Journey 6's tidy-up sometimes leaves its draft behind, and the staging deploy shows red
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2273
sprint: stm49ky
assignee: steve
label:
- bug
priority: medium
task_status: active
---
**Independent** (test suite only). Found by the staging deploy of e7116a0b9 (29 Nov 2026), sprint 134's first deploy.

## What's wrong
The Browser smoke journey "6 · draft a policy, add and reorder its sections, draw a flowchart — never published" deletes its own draft at the end, then opens Content straight away and expects the draft gone. It clicks Delete and navigates before the delete has been sent, so sometimes the draft is never deleted: the check fails and the deploy shows red. Seven leftover "E2E … policy/flowchart" drafts on staging (18–29 Nov) show it has happened before.

## What changes
- The tidy-up waits for the delete to be answered before going on (and journey 6b's likewise, if it does the same).
- The leftover E2E drafts on staging are deleted.

**Done when:** the journey's tidy-up waits for the delete, staging has no leftover E2E drafts, and the next staging deploys' Browser smoke is green.