---
id: 01M8YGXVPBPRV3W5TD197TQHJG
created: 2026-12-03T17:58:38.539273Z
updated: 2026-12-31T09:46:01.686323Z
type: task
title: 'In-person resets and the Identity checks record: a reset after seeing the badge in person, and one list of every check and reset (who, how, the result) for audit'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2423
sprint: s6a1ryb
blocked_by:
- 01M8YGXJ68N3KW7N744PV075KR
assignee: steve
label:
- feature
priority: medium
task_status: cancelled
---
**On the chain** (migration + API). Stacks on COM-2422. Sprint 138 "Password Reset". ADR 0194 §8.

## Why
People who opt out, or have no card, still get reset, in person as today. Every reset, by either route, should leave the same record, so an auditor can see that identity was confirmed before a credential was changed.

## What people see
- **Reset in person** on the person's page. It's offered when the card state is In person only, and also available otherwise. The service desk person confirms "I have seen [name]'s photo badge in person and it matches them" and adds a note (where, when). Compass then sets a **temporary password**, shown once to the service desk person to hand over. The person must change it at next sign-in. The account is unlocked, and the same emails as COM-2422 go out, saying "in person".
- The same refusals apply as for Check identity (privileged accounts, outside Compass's part of AD, Never reset groups).
- **Access ▸ Identity checks:** every check and reset, newest first. Columns: when, person, started by, route (Face check / In person), result (Matched with score / Not matched / Expired / Cancelled / Refused, with why), and password changed (yes, at what time / no). Filters: route, result, date range, person. Open one to see its steps with times. Export to CSV and as audit evidence.
- **Counts at the top** for the period: checks, matched, not matched, in person, refused. A person with **3 or more Not matched checks in 24 hours** is flagged.

## Notes (technical)
- The record holds no image and no password, only outcomes and scores. Kept as long as the activity log. The DPIA (COM-2425) confirms or changes this.
- The export works as evidence for the identity-verification-before-credential-reset control, through the existing evidence linking.
- The temporary password is generated server-side and shown once. On the AD path, `pwdLastSet` is set to 0.
- Screen conventions: SortableTh, page header, tab titles.

**Done when:** on staging, an in-person reset of an opted-out test account gives a temporary password that must be changed at sign-in. Identity checks lists that reset and the face checks from COM-2421/2422 with the right route and result. Export works. The Browser smoke is green, with the new page added to it.