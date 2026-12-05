---
id: 01M92WG1HGC8F18X27RBMGA96Z
created: 2026-12-05T10:37:46.41606Z
updated: 2026-12-05T10:37:49.387438Z
type: task
title: CI's SQL Server test image is pinned to a build Microsoft has withdrawn, so every backend PR fails
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2451
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: high
task_status: active
---
Found 5 Dec while merging COM-2446 (PR #2445). The backend-test job pulls `mcr.microsoft.com/mssql/server:2022-CU28-ubuntu-22.04`. Microsoft has withdrawn every CU28 tag from its registry ("manifest unknown"). Runs only passed while runners still had it cached, and now every PR that runs backend tests fails before testing anything.

## Fix
Pin `2022-CU27-GDR2-ubuntu-22.04`, the newest build still published, in `.github/workflows/ci.yml`, `app/backend/tests/sql_server_support.py` and `scripts/infra/sqlserver-test.yaml`.

## Done when
- backend-test pulls the image and passes on the fix PR.
- PR #2445 (COM-2446) goes green on it.

Independent; CI only, no migration.