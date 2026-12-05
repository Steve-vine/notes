---
id: 01M92WG1HGC8F18X27RBMGA96Z
created: 2026-12-05T10:37:46.41606Z
updated: 2026-12-05T13:12:00.654683Z
type: task
title: CI's SQL Server test image is pinned to a build Microsoft has withdrawn, so every backend PR fails
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2451
sprint: s5b5ggc
comments:
- id: 01M92XF6MVEDHB2YXYF0TV4T8M
  author: Steve Vine
  at: 2026-12-05T10:54:47.451034Z
  text: 'Merged: PR #2446 (squash e6c67c30b). CI, the SQL Server test helper and the infra test manifest now pin mcr.microsoft.com/mssql/server:2022-CU27-GDR2-ubuntu-22.04, the newest SQL Server 2022 build Microsoft still publishes (every CU28 tag was withdrawn). backend-test pulled the image and passed on the PR. PR #2445 (COM-2446) has been brought up to date with main and is re-running on the fix. Nothing changes for people using Compass; there''s nothing to check on staging.'
- id: 01M935AEWEJPM5SRVC6NDXBCYK
  author: Steve Vine
  at: 2026-12-05T13:12:00.654439Z
  text: 'Pre-UAT: PASSED. With the repinned SQL Server image, CI''s backend-test pulled and ran on every PR in this batch (#2445–#2452) and on main 850b3a4af. Nothing to see on screen.'
assignee: steve
label:
- bug
priority: high
task_status: review
---
Found 5 Dec while merging COM-2446 (PR #2445). The backend-test job pulls `mcr.microsoft.com/mssql/server:2022-CU28-ubuntu-22.04`. Microsoft has withdrawn every CU28 tag from its registry ("manifest unknown"). Runs only passed while runners still had it cached, and now every PR that runs backend tests fails before testing anything.

## Fix
Pin `2022-CU27-GDR2-ubuntu-22.04`, the newest build still published, in `.github/workflows/ci.yml`, `app/backend/tests/sql_server_support.py` and `scripts/infra/sqlserver-test.yaml`.

## Done when
- backend-test pulls the image and passes on the fix PR.
- PR #2445 (COM-2446) goes green on it.

Independent; CI only, no migration.