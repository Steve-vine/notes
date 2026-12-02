---
id: 01M8WA52TXZWFE84E4WST7ZMAW
created: 2026-12-02T21:21:46.333477Z
updated: 2026-12-02T22:47:20.345698Z
type: task
title: 'Asset page layout (2 of 7): Technology asset — new header, facts row and tabs, and the Overview tab (Needs attention, Specification, Hosting and access, Runs on and supports, Security health, Lifecycle)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2375
sprint: s5b5ggc
blocked_by:
- 01M8WA2DM8NK1FYGT995TJYXV2
comments:
- id: 01M8WF1RBY5WS85YTE62Z8SG6D
  author: Steve Vine
  at: 2026-12-02T22:47:20.19031Z
  text: |-
    Merged: PR #2379 (b77630fdc), 2 Dec 22:46. Screen only, no migration, no API change.

    What people now see on a technology asset
    - Header: the kind and form under the name ("System · Virtual"), the description, and Confirm accurate, Edit, Start a risk assessment (critical only), then ⋯.
    - Facts row: Environment, Criticality, Classification ("Not classified" when none), Vulnerabilities (the worst open one with "N open", or "None open"; hidden for people who can't see vulnerabilities), RTO / RPO (Update / Discard as before), Owner, Last seen (latest source and its name, or "Entered by hand").
    - Needs attention, in order: each open vulnerability by severity (View; "N more high vulnerabilities" with See all), each failing then couldn't-tell check (View check), software out of support, "needs completing" with Mark as complete (replaces the banner), each waiting value ("Make: Server agent reports 'X'", "RTO: BIA needs 1 hour") with Update / Discard, a changed AI impact (Reassess), and TO DOs: Nobody is recorded as holding access (Add access), No recertification schedule (Add schedule), No recovery runbook (Link runbook), Not linked to any business service (Link service); then review and owner-left rows. A decommissioned asset gets none of the TO DO, waiting, needs-completing or AI rows.
    - Specification replaces "Reported by the server": tiles for OS (with its support), processor, memory, IP addresses; then OS version, build, make, model, form, serial, OS installed, last started, agent and last read; the Entra ID device (Link / Change / Unlink) at its foot. A hand-entered asset shows only what was entered, or nothing.
    - Hosting and access, and Runs on and supports (one-line summaries with "All relationships →"), replace the Record and Hosting and supplier cards.
    - Side column: Security health (one coloured line each for vulnerabilities, configuration, patching, software support) and Lifecycle (status and since, overall support with "Own support: …" under it, review facts, co-owners, reopenings). The Owners card is gone.
    - The owner portal's page is unchanged.

    Decisions
    - A waiting RTO / RPO keeps Update / Discard on the fact and also gets a WAITING row; make, model, serial and form are settled from their rows.
    - Informational vulnerabilities get no row.

    Not done yet
    - Read now (COM-2372) goes in the header once that lands.
    - "Critical but no risk assessment" row: the page has no way to know whether a risk assessment exists without an API change, so it's left out.
    - The cards later tabs take (Software, Security, Relationships, Access, Seen by) stay below Overview until COM-2381 / 2377 / 2378 move them.
assignee: steve
label:
- feature
priority: medium
task_status: review
---
**Stacked on COM-2374** (layout). Screen only, so independent of the chain. Design: https://claude.ai/artifact/YJuP5eQ7Guu7EtjqGoHr3m. Tasks 3–5 fill in the other tabs. Until they land, the cards they move stay where they are today, below Overview.

## Header
- Ref badge, name, and a status dot.
- Line under the name: kind · form (e.g. "System · Virtual"), plus the AI system badge and the needs-completing pill as today.
- Actions, each with its permission rule unchanged:
  - **Confirm accurate**
  - **Edit**
  - **Start a risk assessment** (only when critical)
  - **Read now** (agent-reported servers, once COM-2372 lands)
  - **⋯ menu**: Mark live / offline / deprecated, Decommission, Reopen, Delete, Delete as a duplicate. These move out of the Lifecycle card.

## Facts row (each fact once on the page)
- **Environment**
- **Criticality**
- **Classification** (the existing sensitivity pill, from the data assets it holds; "Not classified" when none)
- **Vulnerabilities** (the most severe open, as COM-2370's pill; empty when none)
- **RTO / RPO** (with the BIA's Update / Discard as today)
- **Owner**
- **Last seen** (the latest of its sources; "Entered by hand" when nothing has seen it)

Location moves to Hosting and access. Status moves to the header dot. Owner isn't repeated in Lifecycle, but co-owners are listed there.

## Tabs
- **Overview**
- **Software** (count)
- **Security** (open vulnerabilities · failing checks, in the danger colour when any fail)
- **Relationships** (count)
- **Access** (holders)
- **History**

A tab is hidden when nothing on it applies. For example, Security has no checks or patch level for a hand-entered SaaS application, but still shows vulnerabilities if it has any.

## Overview: main column
1. **Needs attention**, with these rows (only those that apply):
   - Each **open vulnerability**, by severity (HIGH / CRITICAL…), with View.
   - Each **failing** configuration check (FAIL) and **couldn't tell** check, with View check (goes to Security).
   - **Software out of support** (once COM-2367 counts discovered software).
   - **Waiting values** from a source or the BIA (RTO/RPO, make, model, serial, form), with Update / Discard inline.
   - **Added from a pen test / a vulnerability: needs completing** (today's banner), with Mark as complete.
   - **Review overdue** / **never confirmed accurate**, with Confirm.
   - **Owner has left**, with Change owner.
   - **AI impact changed since approved**, with Reassess.
   - TO DO rows for gaps that are empty cards today:
     - Nobody holds access (Add access)
     - No recertification schedule (Add schedule)
     - No recovery runbook (Link runbook)
     - Not linked to any business service (Link service)
     - Critical but no risk assessment, where that applies today
   - A "None" that's a fact, not a gap (e.g. nothing depends on it), isn't a row.
2. **Specification**, for an agent-reported or cloud server:
   - Tiles: operating system (with edition and support), processor, memory, IP addresses.
   - Then a two-column list: OS version, build, make, model, form, serial, OS installed, last started, agent and last read.
   - This replaces "Reported by the server", and absorbs the **Entra ID device** card ("Not linked to an Entra ID device" with Link device, or the device's details).
   - For a hand-entered asset with no reported facts, it shows only what was entered (form, make, model, serial when physical, IP addresses), or is hidden if there's nothing.
   - Patch level isn't repeated here: it's on Security and in Security health.
3. **Hosting and access**, from today's Record and Hosting and supplier cards:
   - Hosting, Detail, Location, Supplier (vendor and tier), Access methods, Aliases, Configuration details.
   - "What the AI does" for AI systems.
   - The description is in the header.
4. **Runs on and supports**: Runs on / Depended on by (today's Dependencies), Services and Runbooks as one-line summaries, with "All relationships →" (goes to Relationships).
5. **Notes** (when there are any).

## Overview: side column
- **Security health**: one row each for Vulnerabilities, Configuration, Patching and Software support, with a coloured dot and a one-line summary. Each opens its tab. A row that doesn't apply (no agent) is left out.
- **Lifecycle**: Status and since; **Support, the asset's overall support with its reason** ("Out of support — .NET 8", the ADR 0150 rule, not its own N/A); Last verified, Review interval, Next review (Overdue); reopenings history; co-owners. The lifecycle buttons are gone (now in ⋯).

## Done when
- In E2E Test Company:
  - An agent-reported server shows the header, facts, tabs and Overview as above, in light and dark.
  - A hand-entered SaaS asset shows a sensible Overview with no empty cards and only the tabs that apply.
- Every action still works with its permissions.
- The portal's technology page is unchanged.