---
id: 01M9THG38D1E9BCGDBDDRVHC2P
created: 2026-12-14T15:07:20.205745Z
updated: 2026-12-14T15:30:03.288983Z
type: task
title: A new starter whose role changes before their account reaches Entra keeps the new role, not the one they started with
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2558
sprint: sb9n123
assignee: steve
label:
- bug
priority: high
task_status: active
---
Follows COM-2555 and COM-2557. Found by reading the code on 14 Dec 2026; not yet reproduced.

## What happens
An account created in AD takes a while to reach Entra. Compass gives the rest of the new starter's access once it arrives. If their role is changed during that wait, Compass finishes the original request anyway: it sets them back to the role they started with and adds that role's cloud groups, mailboxes and list rights. Nothing says so.

## What people should see
- When the account arrives, Compass gives what the person's roles are now, not what the first request named.
- The role change made during the wait stays, and its own cloud access arrives too.
- Somebody who has left during the wait is given nothing.
- The starter request says it finished with the later roles, naming the request that changed them.

## Done when
- [ ] Join as role A, move to role B during the wait, account arrives: they hold role B and only B's access
- [ ] Join, then leave during the wait: nothing is given
- [ ] No role change during the wait: works as it does today
- [ ] The same for a starter whose account a person creates by hand in AD