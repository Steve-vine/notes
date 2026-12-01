---
id: 01M8RR6TRBPCZPY0H26RTXAW6M
created: 2026-12-01T12:10:25.931282Z
updated: 2026-12-01T12:10:29.422782Z
type: task
title: The technology asset list shows a pill for each source that discovered an asset (Agent, Azure, AWS, GCP, AD, a Collection service) instead of a Resources count
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2334
sprint: s5b5ggc
assignee: steve
label:
- improvement
priority: medium
task_status: backlog
---
**Independent** (screen only: the list already carries each asset's discovered resources and their source). Steve, 1 Dec, testing production.

## What's there now
Inventory ▸ Technology has a **Resources** column holding a bare number: how many discovered resources are attached to the asset. Moneypenny's two agent servers show "1", and assets added by hand are blank. The number doesn't say what discovered the asset, so it reads as meaningless.

## What people see
- The column is headed **Discovered by** and shows a pill for each source that has discovered the asset:
  - **Agent** (the server agent)
  - **Azure**
  - **AWS**
  - **GCP**
  - **AD** (on-premises Active Directory)
  - **a Collection service**, by its name
- One pill per source. If the same source has found the asset more than once, its pill shows a count (e.g. "Azure ×2"). Hovering a pill lists the resource names.
- Pills follow a fixed order, Agent, Azure, AWS, GCP, AD, then Collection services by name, so the rows line up down the column.
- A resource that's **gone** or **no longer read** keeps its pill, dimmed, and hovering it says "Gone since 3 Nov" or "No longer read". An asset whose only resources are gone still shows where it came from.
- Hand-entered assets stay blank.
- The **Has discovered resources** filter becomes **Discovered by**, with a choice of source. *Not discovered* finds hand-entered assets. Sorting the column orders by the first pill, with blank last.
- The pills come from the kit's pill and never truncate (Screen conventions). The export carries the sources as text ("Agent, Azure").

**Done when:** on staging, as E2E Admin A in E2E Test Company, Inventory ▸ Technology shows Discovered by with an Agent pill on an agent-reporting asset and pills matching each asset's sources elsewhere; hand-entered assets are blank; hovering a pill names its resources; the Discovered by filter narrows to one source and to Not discovered; the column sorts; and the Browser smoke crawl still walks the list. If E2E Test Company has no discovered assets of some source, check the ones it has and say which couldn't be checked.