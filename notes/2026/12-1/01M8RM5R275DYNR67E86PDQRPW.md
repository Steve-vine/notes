---
id: 01M8RM5R275DYNR67E86PDQRPW
created: 2026-12-01T10:59:56.103567Z
updated: 2026-12-01T10:59:58.046178Z
type: task
title: A technology asset's empty make, model, serial number and form are filled from its server agent; a different value asks to Update or Discard, and the asset list's new Info column shows an Updates pill
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2333
sprint: s5b5ggc
assignee: steve
label:
- improvement
priority: medium
task_status: backlog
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