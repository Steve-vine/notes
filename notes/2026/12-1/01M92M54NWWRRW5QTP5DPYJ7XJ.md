---
id: 01M92M54NWWRRW5QTP5DPYJ7XJ
created: 2026-12-05T08:12:00.572943Z
updated: 2026-12-05T09:24:43.947457Z
type: task
title: The "I understand, move it anyway" tick clears whenever the sync-scope warning goes away
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2445
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: medium
task_status: active
---
**Fix-forward on COM-2430**, found in pre-UAT on staging (a143ce52e). Steve decided 5 Dec: make the tick clear.

## What happens
On a mover (or any request that moves an account) whose primary role would put a synced account in an OU that doesn't sync to Entra ID:
1. The red warning appears, and the person ticks **"I understand, move it anyway"**.
2. They change the primary role to one whose OU is fine. The warning disappears.
3. They switch back to the first role. The warning comes back **already ticked**.

So a move that deletes someone's cloud account can be raised without being confirmed afresh.

## What people see
- **The tick clears whenever the warning goes away**, or whenever what it warns about changes: a different person, primary role or target OU. Each time the warning appears, it starts unticked and must be ticked again before the request can be raised.
- The same applies to every place the tick appears: the request form, and anywhere a request is corrected or amended before approval.
- If the approver's side has its own acknowledgement, it behaves the same way.

## Done when
- On staging (E2E Test Company), the steps above leave the box **unticked** at step 3, and raising is blocked until it's ticked again.
- Vitest covers: tick → warning goes → warning returns → unticked; and tick → change person or OU while the warning stays but its subject changes → unticked.

Independent: frontend only (unless the tick is held on the server), no migration.