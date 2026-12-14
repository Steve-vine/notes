---
id: 01M9THG38D1E9BCGDBDDRVHC2P
created: 2026-12-14T15:07:20.205745Z
updated: 2026-12-14T17:14:12.843498Z
type: task
title: A new starter whose role changes before their account reaches Entra keeps the new role, not the one they started with
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2558
sprint: sb9n123
comments:
- id: 01M9TRRBZRNT5R0BZYHV3CE29V
  author: Steve Vine
  at: 2026-12-14T17:14:11.320027Z
  text: |-
    Merged (#2548, 5c623ddd6) and on staging (047b81e2c). Browser smoke green: 13 + 43 passed.

    Reproduced by tests before fixing. Two further faults found and fixed here:
    - A starter who left before their account reached Entra was still given their cloud access afterwards.
    - A starter who waited for Entra never got their roles' distribution lists.

    Pre-UAT: Couldn't check on staging (it needs a real new starter in AD and an Entra Connect run). Covered by automated tests: a role change during the wait, two in a row, a leaver (including one that failed part way), an account created by hand in AD, and no change during the wait.

    How it behaves: a role change made during the wait goes through at once and shows "Waiting for Entra" for its cloud half; before, it failed if the new role gave any cloud access. The starter's own request ends with "ACR-n changed their access since, so nothing more is given here".

    What to check: raise a test starter as role A, move them to role B before the account reaches Entra, then wait for it to arrive. They should hold role B and only B's access.
assignee: steve
label:
- bug
priority: high
task_status: review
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