---
id: 01M9THG8BAA7F84J2K5V4SERFB
created: 2026-12-14T15:07:25.418592Z
updated: 2026-12-14T15:30:10.774885Z
type: task
title: An older role change that runs late never undoes a newer one
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2559
sprint: sb9n123
assignee: steve
label:
- bug
priority: high
task_status: active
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