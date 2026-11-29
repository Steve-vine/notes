---
id: 01M8M3QWYM52WQQH626ZK9D68X
created: 2026-11-29T16:55:47.412214Z
updated: 2026-11-29T16:55:49.724298Z
type: task
title: Add with Polaris hides a password in what a person types, rather than refusing the whole description
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2283
sprint: stm49ky
assignee: steve
label:
- improvement
priority: low
task_status: active
---
**Independent** (follows COM-2263). Steve, 29 Nov 2026.

## What's wrong
Add with Polaris ▸ Server refuses any description that mentions a password or looks like a key, even a harmless one ("the login's password is in 1Password"), so the person has to start again.

## What changes
- A password, key or token in what the person types is hidden before anything reaches Polaris ("(hidden)"), and the rest goes on: Polaris still drafts the integration from the address and database.
- The screen says it hid something and that the password is entered on screen after saving, never told to Polaris.
- Nothing hidden is kept: not in the draft, the job, or the activity log.

**Done when:** on staging, "our CRM database at sqlserver-test, CRM_TEST, login compass_reader password Tr0ub4dor&3" drafts the integration, the draft and the job hold "(hidden)" in place of the password, and the screen says so.