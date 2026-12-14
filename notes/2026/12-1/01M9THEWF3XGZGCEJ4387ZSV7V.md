---
id: 01M9THEWF3XGZGCEJ4387ZSV7V
created: 2026-12-14T15:06:40.48379Z
updated: 2026-12-14T15:07:15.585985Z
type: task
title: A to-do left by an earlier request is withdrawn when a later role change or leaver means it's no longer wanted
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2557
sprint: sb9n123
assignee: steve
label:
- bug
priority: high
task_status: active
---
Follows COM-2555. Found by reading the code on 14 Dec 2026; not yet reproduced.

## What happens
When a role needs access somebody has to give by hand (a group, a list right or a mailbox's send on behalf), the to-do stays open when the person changes role again or leaves. Whoever picks it up later gives the old role's access, and if Compass can make the change itself by then, it does so without anyone asking. A live example when checked: Dave Lister's CEO request (ACR-305) still waiting on VPN Group after later role changes.

## What people should see
- When a role change runs, open to-dos to give access that came from a role, and that the new roles don't give, are withdrawn. They leave the Actions list.
- When a leaver runs, every open to-do to give that person access the company's roles manage is withdrawn.
- A to-do to take access away is withdrawn if the new roles give that access, so nobody removes something now wanted.
- The earlier request shows the to-do as "No longer needed" with the request that ended it. The request isn't marked failed, and completes if nothing else is outstanding.
- To-dos for access approved for that person individually are left alone by a role change. To-dos raised by another company's request are left alone.

## Done when
- [ ] Role A needs a by-hand group; the person moves to role B before it's done: the to-do is withdrawn and nobody, Compass included, adds the group
- [ ] The same for a list right and a mailbox's send on behalf
- [ ] The same when the person leaves
- [ ] A removal to-do is withdrawn when the next role gives the group back
- [ ] A to-do still wanted by the new role, and one for an individual exception, stay open
- [ ] The request page, the Actions list and Polaris say "No longer needed" and name the request

On the chain: migration and API change.