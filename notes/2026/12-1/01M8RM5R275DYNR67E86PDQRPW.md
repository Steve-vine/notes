---
id: 01M8RM5R275DYNR67E86PDQRPW
created: 2026-12-01T10:59:56.103567Z
updated: 2026-12-02T01:16:01.84468Z
type: task
title: A technology asset's empty make, model, serial number and form are filled from its server agent; a different value asks to Update or Discard, and the asset list's new Info column shows an Updates pill
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2333
sprint: s5b5ggc
comments:
- id: 01M8S6QD6P0ZQ0XAV12745EJHZ
  author: Steve Vine
  at: 2026-12-01T16:24:09.17413Z
  text: |-
    Built and merged: PR #2345 (dab2efda1 on main). Migration 0984_container_discarded_values (after 0983).

    What people now see:
    - **Empty fields fill themselves.** A technology asset's empty Make, Model, Serial number and Form are filled from its server agent on each read, with no button. The activity log records it as done by Compass ("Make filled from WRX-SQL01's server agent: Dell Inc."). Clearing a field means it's filled again at the next read.
    - **A different value asks.** Where the asset already holds a value and the agent reports another, the asset's own field reads "Server agent reports 'PowerEdge R900'" with **Update** and **Discard**. Update replaces the value. Discard keeps it, and Compass doesn't ask about that value again, though a new value asks again. Both are in the activity log.
    - Only people who can manage the Inventory see the buttons. Everyone else sees the asset's value.
    - **Several servers under one asset:** an empty field fills only when they all agree. Otherwise each value is offered with its server's name.
    - The **Reported by the server** box is now a read-only record, with no buttons.
    - **Inventory ▸ Technology has an Info column, last in the table.** An asset with anything waiting shows an **Updates** pill that opens it, and an **Info** filter ("Updates waiting") narrows the list to those assets.
    - Polaris shows waiting updates when reading an asset, and can Update or Discard one.
    - Decommissioned assets are left alone.
    - **On release**, existing assets' empty fields are filled once from each server's latest read, with the same activity log lines.

    Decisions:
    - Values are compared ignoring case and extra spaces ("Dell Inc." = "DELL  INC.").
    - Firmware filler values ("Unknown", "To be filled by O.E.M.", "System Serial Number", "Default string", "0"…) never fill or prompt.
    - **Form also prompts when it differs.** The agent's form is a guess (Virtual if the make or model names a hypervisor, otherwise Physical), so a "Virtual" asset on an unrecognised hypervisor may get one Physical prompt, which Discard settles.
    - Make, model and serial are filled whatever the form, but stay hidden on a non-physical asset unless a value is waiting on them.
    - The Updates pill shows to everyone; only the buttons need the manage permission.
    - ADR 0187 has an Amended block under §6.

    For pre-UAT: E2E Test Company's agent runs in a container, so the read-and-fill steps depend on what it reports and may need a real server.
- id: 01M8T559XMQJ2BW1YSNKW4TBWY
  author: Steve Vine
  at: 2026-12-02T01:16:01.844503Z
  text: |-
    Pre-UAT: **Passed, except** the read-and-fill step and the viewer step: Couldn't check (staging 958a8994e, E2E Admin A, E2E Test Company).

    - **Empty fields fill on a read: Couldn't check.** The two container servers (srv-rig-ubuntu, srv-rig-rocky) report no make, model, serial number or form at all, and the Windows test server (mpwxautomate, AST-71) is parked, last read 30 Nov, and its fields were already filled. Steve: on a real server whose asset has an empty Make, check it fills at the next read and the activity log says "Make filled from …'s server agent: …".
    - **A different value asks: Passed.** On AST-71 I set Form to Physical and changed Make and Model. Straight away each field in the Hosting and supplier card read "Server agent reports 'Virtual'" / "'Microsoft Corporation'" / "'Virtual Machine'" with Update and Discard.
    - **Update: Passed.** Update on Make put back "Microsoft Corporation" and the prompt went. The activity log: "updated technology asset AST-71 … (from mpwxautomate.moneypenny.local's server agent)", Make before → after.
    - **Discard: Passed, as far as staging allows.** Discard on Model kept my value, the prompt went and stayed gone after a reload. The activity log: "discarded Model Virtual Machine from …'s server agent … keeping …". "Doesn't ask again at the next read" couldn't be checked because that server doesn't read.
    - **Reported by the server box: Passed.** It has no buttons and no "Use the server's" anywhere on the page.
    - **Info column: Passed.** It's last in Inventory ▸ Technology. AST-71 showed an **Updates** pill while anything was waiting, and the pill opens the asset. Info ▸ "Updates waiting" narrowed the list to AST-71 alone. The Info filter also offers "Agent out of date".
    - **A viewer sees values without buttons: Couldn't check.** E2E Viewer, E2E Analyst and E2E Access Manager all get "You need permission to view the inventory", and no test account can view the Inventory without managing it.
    - Browser smoke on this build is green (it walks the asset page).
    - Small cosmetic point: in the card, Discard wraps onto its own line under Update when the reported value is long (see the prompts screenshot).

    Afterwards AST-71 was put back exactly as it was (Microsoft Corporation / Virtual Machine / Virtual, nothing waiting).

    Screenshots: ~/compass-uat/sprint-136/COM-2333/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**On the chain** (fill on each read, remember a discarded value per field, and a new list column with its filter: a migration and an API change). Steve, 1 Dec, testing production. Follows COM-2277 (ADR 0187 Server Agent).

## What's there now
On a technology asset, the **Reported by the server** box shows what the agent reads (make, model, serial number, form and more). Beside Make, Model, Serial number and Form it offers **Use the server's** wherever the asset's own value is empty *or* differs. Nothing is filled in automatically, so an asset whose fields are empty shows the buttons until someone clicks each one. The asset list gives no sign that anything is waiting.

## What people see
- **Empty fields fill themselves.** When an asset's Make, Model, Serial number or Form is empty and its server agent reports a value, Compass fills it in on that read, with no button. The activity log records it ("Make filled from WRX-SQL01's server agent: Dell Inc."). On release, existing assets with empty fields are filled from their latest read. Clearing a field means it's filled again at the next read.
- **A different value asks.** Only where the asset already holds a value and the agent reports a different one, the asset's own field (in its details, not the Reported by the server box) reads, for example:
  **Make** Virtual Machine · *Server agent reports 'PowerEdge R900'* **[Update] [Discard]**
  - **Update** replaces the asset's value with the agent's, and the prompt goes.
  - **Discard** keeps the asset's value and the prompt goes. Compass remembers the discarded value and doesn't ask about it again. If the agent later reports something different again, it asks again.
  - Both are in the activity log. Only someone who can manage the Inventory sees the buttons. Everyone else sees the asset's value without the prompt.
- **More than one server agent** beneath an asset: an empty field is filled only when they all report the same value. Where they disagree, each agent's value is offered with its server's name.
- The **Reported by the server** box stays as a read-only record of what the agent says. Its "Use the server's" buttons go.
- Nothing changes on a **decommissioned** asset.
- **Inventory ▸ Technology gets an Info column**, last in the table. An asset with any field waiting for Update or Discard shows an **Updates** pill there, and the column can be filtered to just those assets. The pill opens the asset. Info is a general column for pills like this one, so later signs can go in it too.
- **Polaris**: reading a technology asset shows any waiting updates, and Polaris can Update or Discard one under the same permission as on screen.

**Done when:** on staging, as E2E Admin A in E2E Test Company, an agent-reporting asset with empty make/model/serial is filled after a read with no button, and the activity log says so; an asset whose Make holds a different value shows "Server agent reports '…' [Update] [Discard]" on its Make field; Update replaces it, and Discard keeps it and doesn't ask again at the next read with the same value; the Reported by the server box has no buttons; Inventory ▸ Technology shows Info last, with an Updates pill on the asset waiting, and the filter narrows to it; a viewer sees the values but no buttons; and the Browser smoke crawl still walks the asset page. A real agent read may be needed: if E2E Test Company has no reporting server, mark the read steps Couldn't check and say so.