---
id: 01M8YGY4YXRQPF7EW7NWTGFN12
created: 2026-12-03T17:58:48.02941Z
updated: 2026-12-31T09:46:01.700362Z
type: task
title: 'Staff card rollout: everyone in scope is asked to collect their card or opt out, with a coverage view of who has, who hasn''t and who can''t (no badge photo or employee ID)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2424
sprint: s6a1ryb
blocked_by:
- 01M8YGXVPBPRV3W5TD197TQHJG
assignee: steve
label:
- feature
priority: medium
task_status: cancelled
---
**On the chain** (API). Stacks on COM-2423. Sprint 138 "Password Reset". ADR 0194 §2–§3.

## Why
Remote reset only helps people who collected a card before they forgot their password. Rollout has to reach everyone in scope, and someone has to see who's left.

## What people see
- **Access ▸ Identity checks ▸ Staff cards** tab (permission "Check identity and reset passwords"):
  - **Counts:** Collected, Opted out, Not collected, Can't issue (no badge photo / no employee ID / employee ID shared), Revoked, Expiring in 30 days, Out of scope (privileged).
  - A list of people with their card state, sortable and filterable by state, exportable.
- **Ask everyone to collect** (once switched on by an admin): everyone in scope who has neither collected nor opted out gets a to-do on Actions, **Collect your staff card or choose in-person resets**. It opens the staff portal's Staff card page (COM-2419), with the usual Actions reminder emails. Collecting or opting out completes it.
- New joiners get the same to-do once their account and badge photo exist.
- **Can't issue** people get no to-do. They're listed so the service desk can fix the photo folder or employee ID.

## Notes (technical)
- An Actions source (ADR 0055) for the to-do. Mail comes from Actions, never a notify().
- Coverage counts come from the staff card records and the scope rules in COM-2421, so the numbers match what Check identity would say.

**Done when:** on staging, switching on Ask everyone to collect gives the to-do to test accounts without a card. Collecting or opting out clears it. The Staff cards tab counts match the people listed under each state. The Browser smoke is green.