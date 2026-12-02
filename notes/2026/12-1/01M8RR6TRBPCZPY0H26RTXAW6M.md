---
id: 01M8RR6TRBPCZPY0H26RTXAW6M
created: 2026-12-01T12:10:25.931282Z
updated: 2026-12-02T01:16:08.144764Z
type: task
title: The technology asset list shows a pill for each source that discovered an asset (Agent, Azure, AWS, GCP, AD, a Collection service) instead of a Resources count
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2334
sprint: s5b5ggc
comments:
- id: 01M8S659H050CV7MKZWM2SPW6E
  author: Steve Vine
  at: 2026-12-01T16:14:15.584421Z
  text: |-
    Built and merged: PR #2348 (62d86a3f6 on main). Screen only, no migration or API change.

    What people now see on Inventory ▸ Technology:
    - The **Resources** column, which showed a bare number, is now **Discovered by**, with a pill for each source that found the asset: Agent, Azure, AWS, GCP, AD, and a Collection service by its own name.
    - Pills always appear in that order (Collection services after AD, alphabetically), so rows line up. A source that found the asset more than once shows a count, e.g. "Azure ×2".
    - Hovering a pill lists the resources behind it.
    - When every resource from a source is gone or no longer read, its pill stays but dims, and hovering shows "Gone since 3 Nov 2026" or "No longer read".
    - Hand-entered assets stay blank.
    - The source filter is now **Discovered by**. It lists each source found among the company's assets, plus **Not discovered** for hand-entered ones, and the choice stays in the address.
    - Sorting the column orders rows by their first pill, with blank rows last.

    Notes:
    - The technology list has no export today (only the import template), so there was nothing to carry the sources into. An export of the list would be a new task.
    - The filter offers only sources actually present, rather than all five.
    - Links using the old filter's values stop matching. None were found in the app.
    - Covered by new Vitest tests. The staging steps come with the pre-UAT pass.
- id: 01M8T55G2GZ6PZ7HY80N2GV8CK
  author: Steve Vine
  at: 2026-12-02T01:16:08.144469Z
  text: |-
    Pre-UAT: **Passed, except** Azure, AWS, GCP, AD and the dimmed "gone" pill: Couldn't check, because E2E Test Company has no such sources (staging 958a8994e, E2E Admin A, E2E Test Company).

    - The column is headed **Discovered by**. mpwxautomate, srv-rig-rocky and srv-rig-ubuntu show an **Agent** pill. The other 26 hand-entered assets are blank.
    - **A Collection service's pill: Passed.** I attached two CRM-account sightings from the "E2E test CRM database (read, UAT 132)" Inventory feed to AST-62. The asset showed a pill named after the service, then "E2E TEST CRM DATABASE (READ, UAT 132) ×2" once both were attached.
    - **Hover: Passed.** Agent on srv-rig-ubuntu lists "srv-rig-ubuntu". The ×2 pill lists both account names.
    - **Filter: Passed.** Discovered by offers only the sources present (All, Agent, the CRM service, Not discovered). Agent gives exactly the 3 agent servers (source=agent stays in the address). Not discovered gives the other 26.
    - **Sort: Passed.** Ascending puts Agent before the Collection service. Descending reverses them. Blank rows stay last both ways.
    - Other sources, and a dimmed "Gone since …" / "No longer read" pill: Couldn't check, with nothing of that kind in E2E Test Company. Steve should look at Moneypenny's list in production.
    - Browser smoke on this build is green.

    I undid the two attachments afterwards ("Take out of Inventory"), but the two sightings didn't go back to awaiting a decision: they vanished. I've reported that separately as a defect. It isn't caused by this task.

    Screenshots: ~/compass-uat/sprint-136/COM-2334/
assignee: steve
label:
- improvement
priority: medium
task_status: review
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