---
id: 01MAFPCNN7RKDN2Q1Q6GMPYWV0
created: 2026-12-22T20:16:53.927729Z
updated: 2026-12-23T09:35:51.595339Z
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
- id: 01MAH43KSBAR4V5M8E00XT10WK
  author: Steve Vine
  at: 2026-12-23T09:35:51.595137Z
  text: |-
    Pre-UAT check, 23 Dec, staging 0b0f84ec6, signed in as E2E Admin A. I checked in E2E Test Company, and also looked (read only) at Test Company to see real volume. **Passed**, with one new small defect on the asset page: COM-2699.

    1. Tab: Inventory has "Code and images" between Technology assets and Devices, with a count. It's 0 in E2E Test Company and 134 in Test Company.
       - In E2E Test Company it's empty and says "No code repositories or container images yet. An asset rule on Vulnerabilities ▸ Settings makes them from what a scanner reports.", with the page bar showing "0 of 0".
    2. Standard list: it has the frame, then the views (All 134 · Code repositories 122 · Container images 12). Under them come search, then the filters, then the result line ("134 code repositories and images"), then Columns ▸ Standard, then the page bar ("1–50 of 134", pages, Per page).
    3. Columns: Ref, Name, Kind, Owner, Business service, Sources, Open vulnerabilities and Status. All are in the column chooser.
       - Sources: an "Aikido · Issues in code repositories · 23 Dec 2026" pill. Api.DigitalNumbers (11 Nov) and every image (14 Nov) are amber and read stale.
       - Open vulnerabilities: one pill per severity, e.g. CRITICAL · 1, HIGH · 6, MEDIUM · 4, LOW · 3. Clicking HIGH · 2 on Android.App.TAS opened the Register on that system: 10 open, which matches HIGH · 2 plus MEDIUM · 8.
       - All of Test Company's rows are Unassigned, with no business service, so I couldn't see "Set by …" or a list of business services.
    4. Sorting: every heading sorts except Business service, which has no sort button and shows in the plain upper-case style. Open vulnerabilities puts the worst first when ascending, the same way Technology assets' Vulnerabilities column does.
    5. Filters, all checked in Test Company:
       - Owner offers All and No owner. Business service offers All and No business service. Seen by offers the two Aikido sources. Sources offers Stale source and No detecting source. Vulnerabilities offers Critical, High or above, Any open and None.
       - Critical gave 20 rows, every one with a CRITICAL pill, and the views recounted to 20, 20 and 0.
       - Stale source gave 21 rows, every one with an amber pill (9 repositories and 12 images).
    6. A row opens the asset: Android.App.PPS opened AST-96's page with the Overview, a Vulnerabilities tab (39) and History.
    7. Technology assets no longer lists repositories or images. In Test Company it counts 42: 7 systems, 8 applications, 25 cloud accounts and 2 datastores. Its Kind filter offers All, System, Application, Datastore and Cloud account. Choosing Cloud account gives the 25 cloud accounts.
    8. In the Register, choosing On ▸ Images shows the line "The container images are listed on Inventory ▸ Code and images." The link opened Inventory ▸ Code and images on the Container images view.

    The asset page itself is still what COM-2697 describes, so I haven't repeated that here. Beyond it: under Specification, a repository or image shows a web app's hosting fields (Runtime, Web address, HTTPS only, Minimum TLS, Scales from–to). That's logged as COM-2699.

    Screenshots: ~/compass-uat/sprint-144/COM-2694/ (01–08).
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