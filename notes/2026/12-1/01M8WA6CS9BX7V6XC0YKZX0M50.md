---
id: 01M8WA6CS9BX7V6XC0YKZX0M50
created: 2026-12-02T21:22:29.289375Z
updated: 2026-12-03T00:22:03.016808Z
type: task
title: 'Asset page layout (7 of 7): Software asset page on the same design — facts row, Needs attention, and Overview / Deployed on / Relationships / History tabs'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2380
sprint: s5b5ggc
blocked_by:
- 01M8WA63ZRZMJG6X5WJDJPW4EP
comments:
- id: 01M8WMF58ZKBNFQZY3GRAPGC51
  author: Steve Vine
  at: 2026-12-03T00:22:02.271766Z
  text: |-
    Merged: PR #2392 (8b7111832), 3 Dec 00:20. Screen only, no migration, no API change. Every card from the old software asset page has one home (checked against the COM-2374 survey).

    What people now see on a software asset
    - Header: ref, name, and what it is ("Database engine · Enterprise · 2022"); Confirm accurate, Edit and ⋯ (Delete, with its guard).
    - Facts row, each once: Support (pill, with "Mainstream ends …" / "Extended ends …" / "Ended …"), Deployment (Deployed / Not deployed, "On N live technology assets"), Licences ("5 used of 4" with the Over-allocated pill), Licence model, Annual cost, Owner.
    - Needs attention: "Out of support since …" or "Support ends …" (within six months), each with a Deployed on button; "Support dates not recorded", "Over-allocated: 5 used of 4", and "Published end of mainstream/extended support disagrees: endoflife.date says …, recorded …", each with Edit; then never confirmed / review overdue ("Paused while not deployed" as today) and owner has left. People who can't act see the rows without buttons.
    - Overview: Details (type, edition, version, publisher, vendor and tier, matched to discovery) and Notes; Lifecycle beside them (the two support dates with where each came from, review facts, co-owners). The Licensing and cost and Owners cards are gone, as everything on them is now in the facts row.
    - Deployed on tab (count): today's table plus a Version found column, the version discovery reports on each technology asset (shown only when at least one row has one; a dash otherwise). The "not deployed, so not checked for vulnerabilities" line stays.
    - Relationships tab (count): Risks, Supports services, Decisions, In registers. History: the audit trail.
    - The owner portal's software page is unchanged.

    For Steve
    - "Out of support" / "Support ends" rows only show while the software is installed somewhere: installed nowhere it puts nothing at risk. The facts row still says Out of support. "Support dates not recorded" shows either way.
    - "Support ends …" uses the date support stops altogether (extended support's end if there is one); a mainstream end alone doesn't raise a row.
    - Matched to discovery reads Yes / No, with no link to Discovered ▸ Software.
assignee: steve
label:
- feature
priority: medium
task_status: review
---
**Stacked on task 6.** Screen only. Same design as the Technology asset page (https://claude.ai/artifact/YJuP5eQ7Guu7EtjqGoHr3m) and COM-2374's layout. Software has no lifecycle status and is never decommissioned, so there's no status dot and its ⋯ menu holds only Delete (with its guard).

## Header
- Ref, display name, kind line (type · edition · version).
- Actions: **Confirm accurate**, **Edit**, **⋯** (Delete).

## Facts row (each once)
- **Support** (pill, with the date it ends or ended)
- **Deployment** (Deployed on N live assets / Not deployed)
- **Licences** (X used of Y, with the over-allocated pill)
- **Licence model**
- **Annual cost**
- **Owner**

## Tabs
- **Overview**
- **Deployed on** (count)
- **Relationships** (count)
- **History**

## Overview
- **Needs attention** rows that apply:
  - **Out of support**, or support ending within 6 months
  - **Support dates not recorded** (Edit)
  - **Over-allocated** (X used of Y)
  - **Published support date disagrees** with what's recorded (from today's note)
  - **Review overdue / never confirmed** (Confirm), "paused while not deployed" as today
  - **Owner has left**
- Main column: **Details** (type, edition, version, publisher, vendor and tier, matched to discovery), **Licensing and cost** (only what isn't in the facts row), Notes.
- Side column: **Lifecycle**: end of mainstream support, end of extended support (with source notes), review facts, co-owners.

## Deployed on tab
- Today's table: Ref / Name / Kind / Environment / Licences, with the Discovered badge and decommissioned rows greyed.
- Plus the found-on version per server, where discovery reports it.
- The "not deployed, so not checked for vulnerabilities" line stays.

## Relationships tab
Risks, Supports services, Decisions, In registers.

## History tab
Audit trail.

## Done when
- In E2E Test Company, a deployed out-of-support software entry and an undeployed one both read correctly, in light and dark.
- Every card from today's page has one home.
- The portal's software page (which reuses `LifecycleCard`) still works.