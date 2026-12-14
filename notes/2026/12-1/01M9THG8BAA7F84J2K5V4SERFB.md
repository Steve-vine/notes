---
id: 01M9THG8BAA7F84J2K5V4SERFB
created: 2026-12-14T15:07:25.418592Z
updated: 2026-12-14T17:14:27.050063Z
type: task
title: An older role change that runs late never undoes a newer one
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2559
sprint: sb9n123
comments:
- id: 01M9TRRJRAXJSM5FHPHHYWBV6R
  author: Steve Vine
  at: 2026-12-14T17:14:18.249974Z
  text: |-
    Merged (#2549, 047b81e2c) and on staging. Browser smoke green: 13 + 43 passed.

    Pre-UAT: Couldn't check on staging (it needs approved role changes against the real directory). Every "Done when" is covered by an automated test: a retry after a newer change, one scheduled before it and due after it, a role edit's catch-up for somebody who has moved off the role, and a retry with nothing newer.

    How it behaves:
    - The older request isn't run for that person. They read "Refused", with "Not run for them: ACR-n changed their roles since this was raised. To go back to these roles, raise a new role change". Retry is gone.
    - "Newer" means raised later. So a change scheduled for Friday won't run if a different one is raised and run on Tuesday.
    - One that only adds or removes a role still runs.
    - After a leaver has run, role changes, starter requests and group changes raised before it don't run for that person.
    - A catch-up raised by a membership rule does only what the rules still say for the roles the person holds.

    What to check: schedule a role change for a test person a few minutes ahead and approve it, then raise and approve a different one straight away. When the first falls due it should read Refused and name the second, and the person should stay on the second role.
assignee: steve
label:
- bug
priority: high
task_status: review
---
Follows COM-2555 and COM-2557. Found by reading the code on 14 Dec 2026; not yet reproduced. The catch-up case still needs confirming.

## What happens
A role change sets the whole list of roles named on the request. If it runs late (a failed one retried, or one scheduled or approved later) and the person's roles have changed since it was raised, it puts them back on the older roles and their access. Catch-up requests raised by editing a role look to have the same weakness: somebody who has since left that role may still be given its new access.

## What people should see
- Before an older role change runs, Compass checks whether a newer one has already run for that person. If so it doesn't run for them, and says which request overtook it.
- It doesn't keep offering Retry for something overtaken; to go back to the old roles, raise a new role change.
- A catch-up skips anyone who no longer holds the role, and says so.
- A request that only adds or removes one role still works against what the person holds now.

## Done when
- [ ] Role change A fails, role change B runs, A is retried: the person stays on B's roles and A says B overtook it
- [ ] The same for one scheduled before B and due after it
- [ ] A catch-up for a role skips somebody who has since moved off it
- [ ] Retrying a failed role change with nothing newer still works