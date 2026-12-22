---
id: 01MAFPCNN7RKDN2Q1Q6GMPYWV0
created: 2026-12-22T20:16:53.927729Z
updated: 2026-12-22T20:53:01.536438Z
type: task
title: 'Inventory ▸ Code and images: a view of the code repositories and container images that are now assets (ADR 0202 §1.5)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2694
sprint: shmmcvn
assignee: steve
label:
- feature
priority: high
task_status: active
---
**Missed from the route.** ADR 0202 §1.5 decided on a new **Code and images** view beside Devices and Technology, but no task carried it, so it wasn't built. Steve noticed on 22 Dec that the sprint looks much the same on screen. Needs COM-2664 (images, repositories and cloud accounts become assets by rule), which is merged.

**Done when**
- Inventory has a **Code and images** tab, a standard list (frame, views, filters, result bar, PageBar), with one row per code repository or container image asset. Each row shows:
  - name and kind (Repository / Image);
  - owner, and the rule that set it;
  - business service;
  - its sources as pills, with the last time each saw it;
  - open vulnerabilities, by severity.
- Filters: kind, owner, business service, source, stale source, has open vulnerabilities.
- A row opens the asset's page, with the same Overview, findings and history as any asset.
- Cloud accounts and subscriptions made assets by rule appear here too, or in Technology. Choose one, say why, and make sure they're listed somewhere.
- The Vulnerabilities Register's "On" filter (Images, Repositories) links to this view.
- Polaris: the existing Inventory list tool gains a `kind` filter, rather than a new tool (the Inventory area is at 128 tools).