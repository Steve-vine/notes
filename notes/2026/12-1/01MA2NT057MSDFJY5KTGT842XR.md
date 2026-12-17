---
id: 01MA2NT057MSDFJY5KTGT842XR
created: 2026-12-17T18:56:34.471636Z
updated: 2026-12-17T19:01:00.332309Z
type: task
title: A PIM role that runs out says it ended on its own, even when Entra names "Azure AD PIM" as the one who ended it
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2605
sprint: s7jttha
assignee: steve
label:
- bug
priority: high
task_status: active
---
Found in Claude's pre-UAT pass of COM-2594 on staging, 17 Dec 2026.

## What's wrong
Resdiary Booking was given Cloud Application Administrator for an hour on 8 Dec. When the hour was up, Validation said **Ended by Azure AD PIM**, with the reason typed when it was assigned. Nobody ended it: it ran out. Entra's entry puts PIM itself where a person would be.

## What people see after the fix
- A role that runs out reads **Ended on its own**, with no name and no reason.
- PIM is never named as a person, for any route.
- The one on staging is looked up again and corrected.

## Done when
- [ ] Resdiary Booking's 8 Dec change on staging reads Ended on its own.
- [ ] A role a person ends early still names them.
- [ ] A test uses the real shape: PIM as the initiating user, with an object id and no sign-in name.