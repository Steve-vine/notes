---
id: 01M9THEWF3XGZGCEJ4387ZSV7V
created: 2026-12-14T15:06:40.48379Z
updated: 2026-12-14T17:14:04.980993Z
type: task
title: A to-do left by an earlier request is withdrawn when a later role change or leaver means it's no longer wanted
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2557
sprint: sb9n123
comments:
- id: 01M9TRR3V7X4V5FQJCXFFC4KHA
  author: Steve Vine
  at: 2026-12-14T17:14:02.9833Z
  text: |-
    Merged (#2547, 989475459) and on staging (047b81e2c, tag staging-20261214-1653). Browser smoke green: 13 + 43 passed.

    Pre-UAT: Couldn't check on staging. It needs approved role changes, and staging's directory is the real one, so I don't approve any there. Every "Done when" is covered by an automated test against the fake directory: a to-do withdrawn by a role change and by a leaver, list rights and mailbox send on behalf, a removal withdrawn when the group comes back, one still wanted or individually approved left open, another company's left alone, and the wording on the request page.

    Also built: if somebody had already made the change in AD when the to-do was withdrawn, Compass watches for two days and raises a to-do to undo it.

    What to check, with a test person and two roles, the first giving a group that's changed by hand in AD:
    1. Give them the first role. The request shows a to-do for the group.
    2. Before doing it, move them to the second role. The first request's to-do reads "No longer needed", with a link to the second request, and has left Actions.

    Note: this works when a role change or leaver runs. To-dos left behind earlier (e.g. VPN Group on ACR-305 on production) stay open until that person's next role change, or until somebody presses "Can't do this".
assignee: steve
label:
- bug
priority: high
task_status: review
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