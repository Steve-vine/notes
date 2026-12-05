---
id: 01M92M54NWWRRW5QTP5DPYJ7XJ
created: 2026-12-05T08:12:00.572943Z
updated: 2026-12-05T13:11:26.636669Z
type: task
title: The "I understand, move it anyway" tick clears whenever the sync-scope warning goes away
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2445
sprint: s5b5ggc
comments:
- id: 01M92SGXRTJ0QZJ06G8HF7SVRB
  author: Steve Vine
  at: 2026-12-05T09:45:49.594143Z
  text: |-
    Built and merged: PR #2444 (squash 6ac229692), frontend only, no migration. Every check green first time.

    What people now see:
    - The "I understand, move it anyway" tick clears as soon as the red warning goes away, and whenever what it warns about changes (a different person, primary role or target OU). Each time the warning appears it starts unticked, and the request can't be raised until it's ticked again, even for exactly the same move as before.
    - Applies on Move someone and on a business role's Add people and Remove windows. In Remove, changing the "New primary role" counts as a change.
    - New: correcting a move before approving (Edit details) and Amend & validate now show the sync warning for the corrected primary role, with the tick unticked. Before this, those editors had no tick, but the server asked for one when a correction left sync scope, so that correction could never be saved.
    - While the primary is still the one the request was raised with, the requester's tick stands ("Raised with "I understand, move it anyway" ticked."). If the approver changes the primary, their tick clears. If they change it back, the requester's original tick applies again, because it's the move the requester confirmed.
    - Add people: picking another person reloads what the change does, so the tick clears after each person is added. That's stricter than needed, but safe.

    Tests: Vitest covers tick → warning goes → returns → unticked; tick → person, role or OU changes while the warning stays → unticked; and raising blocked until ticked again. With the clearing switched off, 6 tests fail, so they catch this bug.

    Pre-UAT on staging (E2E Test Company) follows the batch deploy.
- id: 01M9359DNCBD9APWXDWYPSPY94
  author: Steve Vine
  at: 2026-12-05T13:11:26.636466Z
  text: |-
    Pre-UAT on staging 850b3a4af (5 Dec, as E2E Admin A, E2E Test Company): COULDN'T CHECK.

    Staging can't produce the red sync-scope warning, so the tick never appears:
    - Admin ▸ Integrations ▸ Active Directory: 90 OUs Synced to Entra ID, 364 Not known yet, 0 Not synced. The red warning needs a synced account moved into a Not synced OU.
    - E2E Test Company has one business role (E2E Starter). In Move someone for Compass Test, the only primary role on offer is the one he already holds, so nothing changes and no warning shows.
    - No open mover request exists to amend (all 206 are Rejected, Executed or Cancelled).

    For Steve to check (on a company with an OU marked Not synced): Move someone to a role whose new starters go in that OU → red warning → tick it. Switch back → warning goes. Switch to the role again → the box is unticked and Submit is blocked. Repeat in a role's Add people and Remove windows.

    Side note: after cancelling Move someone without submitting, leaving the page raised the browser's "leave site?" prompt once.
    Screenshots: ~/compass-uat/sprint-136/COM-2445/ (01–08).
assignee: steve
label:
- bug
priority: medium
task_status: review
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