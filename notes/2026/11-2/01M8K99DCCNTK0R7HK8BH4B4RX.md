---
id: 01M8K99DCCNTK0R7HK8BH4B4RX
created: 2026-11-29T09:13:29.740743Z
updated: 2026-11-29T14:41:34.05472Z
type: task
title: Polaris sets up and samples database sources, as it does web services
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2263
sprint: stm49ky
comments:
- id: 01M8KNR4ZMX5R2SQP6V1K50PGC
  author: Steve Vine
  at: 2026-11-29T12:51:15.572273Z
  text: |-
    Built and merged: PR #2266 (main 8a93fde76). On the chain (new endpoint; no migration).

    What people see:
    - **Add with Polaris** (Admin ▸ Integrations ▸ Collection) now asks Web/API or Server first, like Add.
    - **Server ▸ SQL Server database**: describe it in your own words ("our CRM database at sqlserver-test, CRM_TEST"); Polaris drafts the name and what Compass reads from it, the address and port, the database, encryption, and the steps for the DBA to make a read-only login. If an approved internal address is plainly the server named, it's used and said so under "Check before you save"; anything left out shows as a field to fill in. The person saves, then adds the login and its password on screen; Test connection proves it can only read. Polaris never sees a login or password: the screen doesn't ask, and a description that mentions a password or looks like a key is refused before it reaches Polaris.
    - **The first pass now covers databases**: once a login tests green, Polaris lists the tables and views (columns, rough row counts), reads a few rows of the likely ones, and names the table it found in each control's "why". Designing a check or setting up a feed on a database can list and sample too, and writes its SELECT only from tables and columns it saw.
    - Limits: same read-only path (login proved read-only, always rolled back); at most 5 rows from up to 5 tables per look, 10 looks per job; values cut to 120 characters; binary columns not read; a value is "(hidden)" if its column name says secret (password, hash, token, key…) or it's shaped like a key.
    - ADR 0189 amended (its §1 had said Polaris's wizard only set up Web/API integrations).

    Technical: core/collection/sql_read.py split into proved()/select_rows(); new sql_explore.py (INFORMATION_SCHEMA listing, bracket-escaped TOP-n sampling through check_select, redaction) and polaris_define_server.py (define_server_integration job). New POST /integrations/collection/with-polaris/server; ServerIntegrationIn.proposal_id. Tests against a real SQL Server with a fake AI provider (test_collection_sql_polaris.py) plus frontend tests.

    Calls I made (Steve may overturn): which column names hide values (leans to hiding too much); any mention of password/pwd/passphrase/secret in the description is refused, even a harmless one. Not changed: the chat assistant's add-integration tool still sets up Web/API only.

    Staging check needs Polaris's real AI provider and the read-only login (COM-2260) — part of pre-UAT.
- id: 01M8KW24B67Q99BPC71XXDTX52
  author: Steve Vine
  at: 2026-11-29T14:41:34.054495Z
  text: |-
    Pre-UAT (staging e7116a0b9, Polaris on Anthropic), as E2E Admin B: **Passed.**
    - Add with Polaris ▸ Server from "our CRM database at sqlserver-test, CRM_TEST": drafted "CRM database (test)", host sqlserver-test.compass.svc.cluster.local:1433 with the note "You said 'sqlserver-test'. I used the approved internal address … Please confirm", database CRM_TEST with a note that it looks like a test database, encrypt on, and DBA steps for a read-only login (db_datareader only). No login or password asked for. Saved it (with Polaris, no account), then removed it as a duplicate of the existing read integration.
    - First pass with the read-only login: Polaris proposed ACC.23 and CRD.1, each "why" naming dbo.Users and its columns.
    - Designing ACC.23's check: proposed a SELECT on dbo.Users through the read-only source (became CHC-16; see COM-2260), and said plainly what it can't cover.
assignee: steve
label:
- feature
priority: low
task_status: review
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