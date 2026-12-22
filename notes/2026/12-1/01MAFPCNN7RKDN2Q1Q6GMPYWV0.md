---
id: 01MAFPCNN7RKDN2Q1Q6GMPYWV0
created: 2026-12-22T20:16:53.927729Z
updated: 2026-12-22T23:00:55.47065Z
type: task
title: 'Inventory ▸ Code and images: a view of the code repositories and container images that are now assets (ADR 0202 §1.5)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2694
sprint: shmmcvn
comments:
- id: 01MAFZRZYN84MEN135JA4KYCEJ
  author: Steve Vine
  at: 2026-12-22T23:00:54.869421Z
  text: |-
    Merged in PR #2684 (0b0f84ec6) on 22 Dec. Not on staging yet.

    What's on screen:
    - Inventory has a new tab, Code and images, between Technology assets and Devices, with a count. It lists every code repository and container image that asset rules make, one row each, as a standard list.
    - Views across the top: All, Code repositories and Container images, each with a count.
    - Columns: Ref; Name, which opens the asset's page; Kind; Owner, with "Set by …" underneath; Business service, one per line; Sources; Open vulnerabilities; and Status.
      - "Set by" names a value rule as "Rule N", the asset rule that made the asset, or the person who set the owner. Hovering shows the rule in full. If the rule no longer matches, it says "A rule that no longer applies".
      - Sources: one pill per source, each showing the date that source last saw the asset. Stale sources are marked.
      - Open vulnerabilities: one pill per severity. Clicking a pill opens the Register on that asset. People who can't see vulnerabilities don't get this column or its filter.
    - The headings sort, the columns are in the column chooser, and the page bar is at the foot.
    - Filters: Owner (including No owner), Business service (including No business service), Seen by (pick a source), Sources (Stale source, or No detecting source), and Vulnerabilities (Critical, High or above, Any open, None). You can also search by name or alias.
    - Technology assets no longer lists repositories and images, and its count leaves them out.
    - Cloud accounts stay on Technology assets. A cloud account is infrastructure that holds systems and cloud resources, owned and reviewed like a system; it isn't code that someone ships. ADR 0202 names only repositories and images for this tab. Technology's Kind filter now offers Cloud account, so they're easy to find.
    - These links now open the new tab: the Inventory tile's repository and image links, the coverage figures for images and repositories on Vulnerabilities, and the Register's On filter. Choosing Images or Repositories there shows a line under the filters linking to Inventory ▸ Code and images.
    - Polaris: the existing Inventory list tool can now filter by kind for images, repositories and cloud accounts. No new tool was added.

    Not checked in a browser. The checks were automated tests: backend tests on a real database, and screen tests.
assignee: steve
label:
- feature
priority: high
task_status: review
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