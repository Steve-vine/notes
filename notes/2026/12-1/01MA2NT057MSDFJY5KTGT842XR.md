---
id: 01MA2NT057MSDFJY5KTGT842XR
created: 2026-12-17T18:56:34.471636Z
updated: 2026-12-17T20:11:04.008383Z
type: task
title: A PIM role that runs out says it ended on its own, even when Entra names "Azure AD PIM" as the one who ended it
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2605
sprint: s7jttha
comments:
- id: 01MA2Q7GC4QCYQPTKS7ZEKHJKJ
  author: Steve Vine
  at: 2026-12-17T19:21:25.636041Z
  text: |-
    Built and merged: PR #2592.

    - An admin role that ran out now reads "Ended on its own". PIM itself is never named as the person behind a change.
    - Changes already showing "Azure AD PIM" are looked up again at the next directory sync, so the Resdiary one corrects itself.

    Not on staging yet: it goes with COM-2606.
- id: 01MA2T2CY8N36Y3QREQ8J2J6TG
  author: Steve Vine
  at: 2026-12-17T20:11:04.008214Z
  text: |-
    Pre-UAT on staging (fc30462ec), 17 Dec, as E2E Admin A.

    PASSED: after the first directory sync on the new build, Resdiary Booking's 8 December change reads "Ended on its own", with no name and no reason. The row for when it was given still names who assigned it and why. No change on the list names PIM as the person, and the role somebody ended early still names them.

    Screenshot: ~/compass-uat/sprint-142/COM-2605/
assignee: steve
label:
- bug
priority: high
task_status: review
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