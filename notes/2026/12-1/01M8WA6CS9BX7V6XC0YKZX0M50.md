---
id: 01M8WA6CS9BX7V6XC0YKZX0M50
created: 2026-12-02T21:22:29.289375Z
updated: 2026-12-02T21:23:07.939409Z
type: task
title: 'Asset page layout (7 of 7): Software asset page on the same design — facts row, Needs attention, and Overview / Deployed on / Relationships / History tabs'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2380
sprint: s5b5ggc
blocked_by:
- 01M8WA63ZRZMJG6X5WJDJPW4EP
assignee: steve
label:
- feature
priority: medium
task_status: backlog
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