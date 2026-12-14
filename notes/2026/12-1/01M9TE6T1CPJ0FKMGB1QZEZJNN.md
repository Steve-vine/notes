---
id: 01M9TE6T1CPJ0FKMGB1QZEZJNN
created: 2026-12-14T14:09:50.124851Z
updated: 2026-12-14T15:01:36.175213Z
type: task
title: A role change takes away everything the old roles gave, even when somebody changes role again before the next directory sync
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2555
sprint: sb9n123
comments:
- id: 01M9TH5HNRY8K03GEGPP2P7PT6
  author: Steve Vine
  at: 2026-12-14T15:01:34.520627Z
  text: |-
    Merged (PR #2545) and on staging at 373d116e2, 14 Dec 2026. Browser smoke green (13 + 43 passed).

    Pre-UAT: Couldn't check the three real role changes. Staging's directory is the real tenant, so test accounts never approve access requests there.

    Checked instead:
    - Automated tests run the three changes with no sync between, for a group, a shared mailbox and a list right. All three fail on the old code and pass on the new. The group test also checks that the form's preview matches the run, that an approved exception in a group an old role also grants survives, and that unexplained access no role grants is kept and listed.
    - On staging, the role change preview for Compass Test (E2E Test Company) opens without error. That person's only role grants nothing, so it doesn't prove the fix.

    For Steve to check: give a test person three roles one after another within a few minutes, where the first two share groups the third doesn't grant. Before approving the third, its preview should list the shared groups under what goes. Afterwards the person should hold only what the third role grants, plus anything approved for them individually.

    Not released to production. Access already left behind (Dave Lister's 57 groups) is not cleaned up by this change.
assignee: steve
label:
- bug
priority: high
task_status: review
---
Found by Steve on production, 14 Dec 2026, with the test account Dave Lister.

## What happens
Dave was given Finance Director, then CEO, then Marketing Director, two minutes apart (ACR-304, 305, 306). As Marketing Director he still had 15 groups no current role of his grants (Directors Security Group, DBWriter_Billing, Power BI - Finance App…). All 15 are granted by both Finance Director and CEO. Nothing on the request said they were left behind, and the next sync marked them "unexplained", which later moves leave alone. After two more moves the account held 57.

## Why
Each membership records one role as its reason. When a new role also grants a group the person already has, the move keeps the group but leaves the reason naming the old role. The next move removes only what the roles being left are recorded as giving, so the group is missed. The directory sync corrects the reason every 15 minutes (mailbox access and list rights hourly), so only moves between two syncs go wrong.

## What people should see
- Changing role any number of times, however close together, leaves the person with what their current roles grant, plus approved exceptions and unexplained access no role they are leaving grants.
- The same for shared mailbox access and the right to send as or on behalf of a list.
- The move form's preview agrees with what the run does.

## Not included
Clean-up of access already left behind (Dave's 57 groups), and looking for other people affected: production is still being tested.

## Done when
- [ ] Finance Director → CEO → Marketing Director with no sync between leaves only what Marketing Director grants
- [ ] The same three steps for a shared mailbox and a list right
- [ ] An approved exception in a group a role being left also grants still survives
- [ ] Deployed to staging

Independent: no migration, no API change.

## Notes (technical)
`_execute_mover` grants only `desired - current`, so a held, still-desired membership is never re-recorded. `plan_mover` (groups, mailbox_grants, list_rights) keys removals on `business_role_id in lost_roles`. Fix: the plan also takes away what the roles held now give and the new ones don't, whatever role the record names; exceptions still win.