---
id: 01M8RV0HTT5Y6RGBVGB5TJ94GD
created: 2026-12-01T12:59:25.914554Z
updated: 2026-12-01T12:59:35.21063Z
type: task
title: Inventory ▸ Discovered ▸ Resources, when nothing is waiting, names every source that finds resources, not just AWS and Azure
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2337
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: low
task_status: backlog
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