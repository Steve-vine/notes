---
id: 01M8K99DCCNTK0R7HK8BH4B4RX
created: 2026-11-29T09:13:29.740743Z
updated: 2026-11-29T11:59:06.946592Z
type: task
title: Polaris sets up and samples database sources, as it does web services
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2263
sprint: stm49ky
assignee: steve
label:
- feature
priority: low
task_status: active
---
**On the chain if it changes the API**, otherwise independent. From sprint 132 (COM-2226, COM-2228).

## What's missing
- **Add with Polaris** (Admin ▸ Integrations ▸ Collection) only sets up Web/API integrations. A SQL Server database has to be added by hand.
- When Polaris designs a check or a feed on a new source, its first pass samples a web service's endpoints but skips a database. It can still write a SELECT, but without having looked at the tables.

## What changes
- Add with Polaris offers Server ▸ SQL Server database. Polaris asks for the address and database and drafts the integration. The person enters the login and its password on screen; Polaris never sees or holds them.
- Once an account is connected, Polaris's first pass on a database lists its tables and views and reads a few rows of the likely ones, through the same read-only check, always rolled back, so it can propose a real check or feed.
- As everywhere, Polaris proposes and a person approves and saves.

**Done when:** on staging, Add with Polaris sets up a SQL Server Collection integration from "our CRM database at sqlserver-test, CRM_TEST", and after the read-only login is added (COM-2260), Polaris proposes a check on its users based on the table it found.