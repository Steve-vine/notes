---
id: 01MA4G41HH0R21TCJ68EVE3BPT
created: 2026-12-18T11:55:40.977278Z
updated: 2026-12-18T15:33:14.076017Z
type: task
title: 'The Role matrix opens in under a second: each group''s member count is worked out once, not once per role'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2616
sprint: s7jttha
comments:
- id: 01MA4KH5AYFCXN6YQCVKJRJHD4
  author: Steve Vine
  at: 2026-12-18T12:55:16.574119Z
  text: |-
    Built and merged: PR #2603 (independent, no migration, no API change: same response, built faster).

    What changes: the Role matrix is built in a fixed number of database queries however many roles there are. A group many roles share (all staff) has its members worked out once, not once per role. Groups, mailboxes, list rights, watch settings, the roles' OUs and suggested replacements for vanished groups are each read once for the whole list. One role's own page uses the same builder, so the two can't drift. Replacements for vanished groups are matched in at most two queries, so no new index or migration was needed.

    Measured:
    - Staging can't show it: it has only 1–2 roles per company (E2E Test Company 1, Test Company 2), and the list answers in about 18 ms either way, before and after.
    - Locally, on production-sized data (60 roles, 1,100 people, shared nested groups), 5 reads each: main 353 ms median, this change 28 ms median (about 12× faster).
    - A test proves 5 roles and 50 roles cost the same number of queries, and that every listed role equals its own page (nested counts, the vanished group and its replacement).
    - Production's 7–8 s should drop accordingly once released; the real figure comes from Datadog on compass-prod after the release.
- id: 01MA4WJCPWKKHVPG6DMCHE3Y7S
  author: Steve Vine
  at: 2026-12-18T15:33:14.075803Z
  text: |-
    Pre-UAT, 18 Dec 15:22, staging 15e47d1c6, E2E Test Company, signed in as E2E Access Manager: **Passed**.

    Access Control ▸ Role matrix opened with its content unchanged:
    - 1 role · 0 groups: E2E Starter, owner E2E Admin A, "No groups mapped", Active.
    - The matrix read answered in 39 ms.

    E2E Test Company has only one role, so the speed gain shows on production's larger matrix rather than here. The fixed query count is held by the PR's test.

    Screenshot: ~/compass-uat/sprint-142/COM-2616/role-matrix.png
assignee: steve
label:
- improvement
priority: high
task_status: review
---
**Independent** (no migration, no API change: same response, built faster). Found on production, 18 Dec 2026.

## What happened
Access Control → Role matrix takes 7–8 seconds to show on production. To show each role's groups with their member counts, Compass works out every group's full membership (nested groups included) separately for each role, one role at a time. A group used by many roles, such as all-staff, is worked out again for every role that has it. Several other small lookups (the role's groups again, the watch settings, mailbox grants, list rights, replacements for vanished groups) are also repeated once per role. That adds up to hundreds of database round trips and tens of thousands of membership rows read, only to count them. On a busy day it also ties up the API, so other people's screens wait behind it.

## What people see after the fix
- The Role matrix opens in well under a second for the production company (dozens of roles, ~1,100 people).
- Everything on it reads exactly as before: the same roles, groups, member counts, mailboxes, list rights, "gone" groups and suggested replacements, and the same watch flags.
- Searching, filtering by owner, sorting and paging stay as they are (they already happen in the browser once the list has loaded).

## Done when
- [ ] Opening the Role matrix makes a fixed number of database queries, however many roles there are (a test counts them: 5 roles and 50 roles take the same number).
- [ ] Member counts match today's for nested groups, shared groups, users, devices and contacts (a test compares old and new on the same data).
- [ ] Vanished groups and their suggested replacements, mailbox grants, list rights and watch flags are unchanged.
- [ ] A single role (opening one role) still shows the same thing.
- [ ] Measured on staging before and after, with the time put on this task.

## Notes (technical)
- `api/v1/business_roles.py` `list_roles` (:341–360) calls `_out` (:275) once per role. `_out` → `_groups_out` (:158) → `member_counts` (:165) → `effective_members_bulk` (`core/directory_graph.py:198`): the nested walk (up to 6 levels) plus three membership-table reads, merged in Python for `len()`.
- Fix: collect every group id across all the roles first, then work out the counts once (one `effective_members_bulk`, or better a SQL count with `GROUP BY`), and pass a lookup into a batch version of `_out`. Do the same for `_unwatched_group_ids` (:322/:326, re-reads the groups and the watch settings per role; reuse the per-session `is_watched` cache), `_mailbox_grants_out` (:232), `_list_rights_out` (:197) and `_replacements_out` (:254). Keep the single-role path using the same builder so they can't drift.
- `replacement_for` (`core/business_role_groups.py:91`) searches `lower(mail)` on `directory_groups` with no index, once per vanished group. Match all vanished groups in one query. (A functional index would need a migration, so only add it if it's still needed after batching, and if so the task joins the chain.)
- The other two calls the screen makes (`/business-roles/without-primary`, `/users/directory`) are cheap; leave them.
- Server-side paging isn't needed: the list is dozens of rows. The cost is the number of queries.
- Related: the production sizing task logged alongside this one. On 18 Dec the API pods ran at their 1-CPU limit from 07:30 and the database touched its 2-CPU limit at 08:30–09:00.
