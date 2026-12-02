---
id: 01M8WA63ZRZMJG6X5WJDJPW4EP
created: 2026-12-02T21:22:20.280289Z
updated: 2026-12-02T21:23:07.276068Z
type: task
title: 'Asset page layout (6 of 7): Data asset page on the same design — facts row, Needs attention, and Overview / Privacy / Relationships / Access / History tabs'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2379
sprint: s5b5ggc
blocked_by:
- 01M8WA5TGPPR8XXRDBTCQM9YSX
assignee: steve
label:
- feature
priority: medium
task_status: backlog
---
**Stacked on task 5.** Screen only. Same design as the Technology asset page (https://claude.ai/artifact/YJuP5eQ7Guu7EtjqGoHr3m) and COM-2374's layout.

## Header
- Ref, name, status dot, controlled-data pills.
- Actions: **Confirm accurate**, **Edit**, **⋯ menu** (Mark live / cold storage / deprecated, Decommission, Reopen, Delete, Delete as a duplicate, moved out of Lifecycle).

## Facts row (each once)
- **Classification** (pill, "highest of N data types")
- **Controlled data** (pills, or None)
- **Lawful basis** (as controller / processor)
- **Held in** (N systems)
- **Data entities** (count)
- **Owner**

## Tabs
- **Overview**
- **Privacy**
- **Relationships** (count)
- **Access** (holders)
- **History**

## Overview
- **Needs attention** rows that apply:
  - **Not screened for a DPIA** (Start screening)
  - **DPIA required/recommended but not started** (Start DPIA)
  - **Not held in any technology asset** (Edit to map it)
  - **No lawful basis recorded**
  - **A transfer abroad with no mechanism**
  - **Nobody holds access** (Add access)
  - **No recertification schedule** (Add schedule)
  - **Review overdue / never confirmed** (Confirm)
  - **Owner has left**
- Main column: **Details** (description in the header; role, volume, processing purpose, retention), **Data types and entities** (today's Classification card, without repeating the classification itself), **Held in** (technology assets, with status and role), Notes.
- Side column: **Lifecycle** (status, since, review facts, reopenings, co-owners; buttons now in ⋯).

## Privacy tab
- **Controlled data and processing**: third-party recipients (vendor, tier, DPA) and the cross-border transfers table.
- **DPIA** card, as today, with its permissions.

## Relationships tab
Risks, Supports services, Decisions, Incidents, In registers. Each keeps its Link action and permissions.

## Access tab
Access and Recertification, as today.

## History tab
Audit trail.

## Done when
- In E2E Test Company, a data asset page shows the above in light and dark.
- Every card from today's page has exactly one home.
- Actions and permissions are unchanged.
- The portal's data asset page still works.