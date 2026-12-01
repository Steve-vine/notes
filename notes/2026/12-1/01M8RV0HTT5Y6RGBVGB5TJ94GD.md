---
id: 01M8RV0HTT5Y6RGBVGB5TJ94GD
created: 2026-12-01T12:59:25.914554Z
updated: 2026-12-01T16:37:32.090685Z
type: task
title: Inventory ▸ Discovered ▸ Resources, when nothing is waiting, names every source that finds resources, not just AWS and Azure
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2337
sprint: s5b5ggc
comments:
- id: 01M8S7FWC3TTJR167K6T9ME9NX
  author: Steve Vine
  at: 2026-12-01T16:37:31.138801Z
  text: |-
    Built and merged: PR #2344 (a1135274d on main). Wording only. I resolved one test-file conflict with COM-2336 before it merged.

    What people now see:
    - With nothing awaiting a decision, Inventory ▸ Discovered ▸ Resources reads: "Nothing is awaiting a decision. Resources appear here when Compass reads a connected AWS account, Azure subscription or Google Cloud project, the directory, a server reporting through the agent, or a Collection integration's Inventory feed. Connections are set up under Settings."
    - **Settings** links to Inventory ▸ Settings, shown to people who can see that tab (Inventory admins).
    - Everyone else sees just "Nothing is awaiting a decision." (read literally from the task: the first sentence only).
    - Polaris's "List discovered resources" tool, its "found in" filter and its overview of Inventory now name every source, including the server agent and Collection feeds.
    - A search of the screens and Polaris's Inventory tools found no other text naming only AWS and Azure as discovery sources.

    Left alone, for Steve to say:
    - The discovery rule window's "Found in" placeholder still reads "Any account or subscription". It names no provider but reads cloud-only; changing it to "Any source" is a one-word change.
    - Polaris's evidence-collection tool that lists what each connection is used for mentions AWS and Azure. It's about evidence, not discovery, so it was left as is.
    - Connections are now actually set up under Admin ▸ Integrations, and Inventory ▸ Settings points there. The task's wording "set up under Settings" was kept as decided.
assignee: steve
label:
- bug
priority: low
task_status: review
---
**Independent** (wording only). Steve, 1 Dec, testing production.

## What's there now
With nothing awaiting a decision, Inventory ▸ Discovered ▸ **Resources** says: "Nothing is awaiting a decision. Resources appear here when a connected AWS account or Azure subscription is read — both are connected under Settings." That's out of date: Google Cloud projects, the directory (on-premises Active Directory and Entra ID), the server agent and Collection integrations' Inventory feeds all find resources now.

## What people see
- With nothing waiting, it reads: "Nothing is awaiting a decision. Resources appear here when Compass reads a connected AWS account, Azure subscription or Google Cloud project, the directory, a server reporting through the agent, or a Collection integration's Inventory feed. Connections are set up under **Settings**."
- **Settings** links to Inventory ▸ Settings for whoever can see it. Everyone else gets the first sentence only.
- Any other place that names only AWS and Azure as sources of discovered resources, such as help text or Polaris's Inventory tool descriptions, gets the same list.
- No em dashes in the new wording.

**Done when:** on staging, as E2E Admin A in E2E Test Company, the Resources view with nothing awaiting shows the new wording, and Settings opens Inventory ▸ Settings; a viewer sees the first sentence without the Settings line; and a search of the screens finds no other text that lists only AWS and Azure as discovery sources.