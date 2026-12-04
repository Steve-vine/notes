---
id: 01M90T9FAMAHHW59VXNYCDV406
created: 2026-12-04T15:20:45.140989Z
updated: 2026-12-04T15:20:52.485318Z
type: task
title: The Active Directory card warns when its default new-starter OU doesn't sync to Entra ID, and says which roles fall back to it
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2432
sprint: s5b5ggc
blocked_by:
- 01M90T938GDVCJF59BB1C1EX02
assignee: steve
label:
- improvement
priority: medium
task_status: backlog
---
**From Steve's testing on production, 4 Dec (ACR-42).**

## What happened
- The Active Directory card's **default new-starter OU is Users**, which is outside Entra Connect's sync scope.
- Every role with no starters OU of its own sends people there. ACR-42 did, and Entra deleted Joe Newton's cloud account.

## What people see
- On **Admin ▸ Integrations ▸ Active Directory**, beside the default new-starter OU:
  - if that OU is **Not synced** to Entra ID (as learned or set in the sync-scope task), a red warning: "Users doesn't sync to Entra ID: anyone placed here loses their cloud account (mailbox, licences, sign-in). 3 roles fall back to it: …", naming each role;
  - if its state is **not known yet**, an amber note saying so.
- Picking a default shows each OU's sync state in the picker, so a Not-synced one is plainly marked. It can still be chosen, deliberately.
- The warning also shows where integration problems are listed (the integrations overview), so it's seen without opening the card.

## Done when
- On staging, with the default set to an OU marked Not synced, the card shows the red warning and names the roles that fall back to it.
- Changing the default to a synced OU clears it.
- Tests cover the warning and the list of roles.

**Depends on** the sync-scope task logged alongside this one, which gives each OU its sync state.