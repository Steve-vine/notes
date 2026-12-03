---
id: 01M8WA63ZRZMJG6X5WJDJPW4EP
created: 2026-12-02T21:22:20.280289Z
updated: 2026-12-03T02:50:51.178176Z
type: task
title: 'Asset page layout (6 of 7): Data asset page on the same design — facts row, Needs attention, and Overview / Privacy / Relationships / Access / History tabs'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2379
sprint: s5b5ggc
blocked_by:
- 01M8WA5TGPPR8XXRDBTCQM9YSX
comments:
- id: 01M8WMC0X1MC4S980984XQCAM9
  author: Steve Vine
  at: 2026-12-03T00:20:19.488928Z
  text: |-
    Merged: PR #2391 (fa4cd3d8c), 3 Dec 00:19. Screen only, no migration, no API change. Every card from the old data asset page has one home (checked against the COM-2374 survey).

    What people now see on a data asset
    - Header: ref, name, status dot, controlled-data pills, description under the name; Confirm accurate, Edit and ⋯ (lifecycle moves).
    - Facts row: Classification ("The highest of N data types"), Controlled data (pills, or None), Lawful basis (as controller / processor), Held in (number of technology assets), Data entities (count), Owner.
    - Tabs: Overview, Privacy, Relationships (count of linked items), Access (count of holders), History (people who can read the activity log).
    - Overview: Needs attention, then Details (role, volume, processing purpose, retention), Data types and entities, Held in, Notes; Lifecycle beside them, now listing co-owners. The Record and Owners cards are gone.
    - Needs attention rows: Not screened for a DPIA (Start screening), A DPIA is required / recommended but not started (Start DPIA), Not held in any technology asset (Edit), No lawful basis recorded (Edit), The transfer to X names no mechanism (Edit), Nobody is recorded as holding access (Add access), No recertification schedule (Add schedule), plus Never confirmed / Review overdue and owner-has-left. None on a decommissioned asset; people who can't act see the row without its button.
    - Privacy tab: Controlled data and processing (third-party recipients with tier and DPA, cross-border transfers), then the DPIA card as before.
    - Relationships: Risks, Supports services, Decisions, Incidents, In registers, each with its Link and permissions. Access: Access and Recertification, as before.
    - The owner portal's data asset page is unchanged.

    For Steve to check
    - Controlled-data pills show in both the header and the facts row because the task lists both; that breaks "a fact is shown once". Say which one should go.
    - "No lawful basis recorded" only shows for data holding controlled (personal) data.
    - "A transfer abroad with no mechanism" can't happen as written (Compass requires a mechanism), so the row fires for a transfer marked Other with nothing in its notes.
    - The Held in card is hidden when the asset is held nowhere; the Needs attention row says it instead.
- id: 01M8WWZMXAEXKNVV0DM0W970SC
  author: Steve Vine
  at: 2026-12-03T02:50:51.177973Z
  text: |-
    Pre-UAT: **Passed**, except two steps I couldn't check (below). Staging 89428eb1b, E2E Test Company, as E2E Admin A, and E2E Asset Owner for the portal. 3 Dec ~02:40.

    Test data: DAT-14 "COM-2379 pre-UAT customer records" (PII, Health data and Commercial data; held in AST-74 as Primary and AST-37 as Backup; Contract, as controller; a transfer to the US under IDTA / SCCs and one to India marked Other with no notes; recipient E2E Departments 1503 Vendor B with a DPA reference; a note).

    What I checked
    - Header: ref, Live dot, PII and Health data pills, description under the name; Confirm accurate, Edit, ⋯. The ⋯ menu holds Mark cold storage, Mark deprecated, Decommission…, Delete…, Delete as a duplicate….
    - Facts row: Classification Restricted, "The highest of 3 data types"; Controlled data PII and Health data; Lawful basis Contract, "As controller"; Held in 2 technology assets; Data entities 2; Owner E2E Admin A.
    - Tabs: Overview, Privacy, Relationships (count), Access (count), History.
    - Needs attention on DAT-14: Not screened for a DPIA (Start screening opens the screening window, prefilled with DAT-14), The transfer to India names no mechanism (Edit opens Edit DAT-14), Nobody is recorded as holding access, No recertification schedule, Never confirmed accurate. Once I added a local account on the Access tab, the access row went and the Access count read 1.
    - A second asset, DAT-16 (PII, no lawful basis, held nowhere), shows "No lawful basis recorded" and "Not held in any technology asset", each with Edit. The Held in card is hidden there, as the build comment says.
    - Overview cards: Details (Controller, Up to 10,000 records, purpose, "6 years, end of contract"), Data types and entities (each type with its level, no repeated classification), Held in (AST-37 Live Backup, AST-74 Live Primary), Notes. Lifecycle sits beside them.
    - Privacy tab: third-party recipients (vendor, Low tier, DPA DPA-2379), the cross-border transfers table, then the DPIA card with Start a DPIA screening.
    - Relationships: Risks, Supports services, Decisions, each with its Link. Linking RSK-26 worked and the count went to 1. Access: Access and Recertification as before. History: the audit trail.
    - Decommissioned (DAT-15, decommissioned through ⋯): no Needs attention, no Confirm accurate or Edit, and Next review reads —. The ⋯ menu now holds Reopen…, Delete… and Delete as a duplicate….
    - Light and dark both read cleanly.
    - Every card from the old page has one home, as the COM-2374 survey lists.
    - Owner portal (as E2E Asset Owner, made co-owner of DAT-14): the portal's data asset page still works in its old layout (Record, Access, Technology assets, Classification, Controlled data and processing with recipients and transfers, Recertification, Notes).

    Couldn't check
    - The reader's view (rows without buttons). On staging only the admin accounts can open Inventory.
    - "A DPIA is required/recommended but not started" / Start DPIA. It needs a completed screening that concludes a DPIA is needed, which I didn't do.

    For Steve (from the build comment, not defects): controlled-data pills show in both the header and the facts row.

    Screenshots: ~/compass-uat/sprint-136/COM-2379/
assignee: steve
label:
- feature
priority: medium
task_status: review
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