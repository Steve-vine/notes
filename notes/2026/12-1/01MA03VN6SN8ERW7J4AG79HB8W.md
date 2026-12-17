---
id: 01MA03VN6SN8ERW7J4AG79HB8W
created: 2026-12-16T19:04:25.561477Z
updated: 2026-12-17T03:01:39.750654Z
type: task
title: 'Technology asset ▸ Patching: one list of the security fixes missing across all its machines, with Instance, Source, Severity and Overdue filters, like the Vulnerabilities and Software tabs'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2584
sprint: szastez
comments:
- id: 01MA0RF09BS1S1PVX5B87JSBVH
  author: Steve Vine
  at: 2026-12-17T01:04:31.019747Z
  text: |-
    Done — merged in PR #2578 (4cc9a9b37).

    An asset's Patching tab is now one list of every security fix its live machines lack, one row per fix however many machines lack it (an "N instances" column says which).
    - Deadline views: All / Overdue / Within deadline, using the fix-by targets from COM-2586 (overdue once past its target; "Due within N days · Fix-by targets" links to Admin ▸ Rubrics).
    - Filters: Severity, Known exploited and search; with several machines also Instance (each showing its overdue count), Source and Cloud platform.
    - Above the list, never silence: a machine that needs a reboot to finish, and any machine whose fixes can't be checked, with why.
    - Overview ▸ Instances: each machine's panel has a Patching line — "Missing N security fixes · N overdue" (red when overdue), "No security fixes missing", or why it can't be checked — and its Patch level details.
    - Polaris can read an asset's list with the same filters ("what's overdue on Twingate Connectors?").

    For pre-UAT (once on staging): open Twingate Connectors ▸ Patching — one row per fix across the machines, the Overdue view, the Instance filter, and the panels' Patching lines in Overview.
- id: 01MA0Z5G96VWB090CV6FTS5A6D
  author: Steve Vine
  at: 2026-12-17T03:01:39.750435Z
  text: |-
    Pre-UAT (staging fffb4e7a8, 17 Dec, E2E Test Company, E2E Admin A): **Passed**.

    - **AST-71 (mpwxautomate) ▸ Patching:** one list of 654 missing fixes, one row per fix, with these columns:
      - Fix
      - Severity
      - What fixes it (e.g. "10.0.17763.9487 → KB5134640")
      - Released
      - Due by ("Overdue · 15 Dec 2026 · Due within 7 days")

      ✔
    - **Views:** All 654 · Overdue 58 · Within deadline 596. Severity and Known exploited filters, a Patch level details button, and the line "Due: Critical 7 · High 14 · Medium 30 · Low 90 days. Fix-by targets", which comes from COM-2586's rubric. ✔
    - **AST-70 (srv-rig-rocky, Linux):** the same list (57: Overdue 14 / Within deadline 43). Package fixes read "curl-minimal … → … (RLSA-2026:100686)". ✔
    - **Overview:** the asset's Patching line reads "Behind: missing 654 security fixes". ✔
    - **Couldn't check:** the Instance, Source and Cloud filters and the Instances column need an asset of several machines, and E2E has none (its 3 servers are one machine each). Worth a look on production's Twingate Connectors after release.

    Screenshot: ~/compass-uat/sprint-141/COM-2584/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Asked for by Steve testing v0.50.0 on production, 16 Dec 2026, on AST-183 Twingate Connectors. Follows COM-2571 (Patching tab) and COM-2575 (instance filters).

## What's wrong
The Patching tab doesn't read like its neighbours:
- It opens with **one summary line per server**: a green "Up to date" pill beside "missing 12 security fixes". It reads as a contradiction because the line leaves out why: none is past the company's deadline yet.
- Below that, the missing fixes are listed **one server at a time**, chosen with a Server view. You can't see what's missing across the whole asset in one list.
- Machines Compass can't judge, here the two Azure connectors whose installed software Azure doesn't report, are **left out without a word**.

The Vulnerabilities and Software tabs are each one list across all the asset's machines, with filters to narrow it. Patching should work the same way.

## What people see after the fix

### The list
- **One list of every security fix missing on the asset's live machines**, in the standard list layout:
  - header, tabs, views, filters and search stay put;
  - rows scroll under sticky headings;
  - the page bar is fixed at the bottom.
- **One row per fix** (a CVE or advisory with the package or KB that fixes it). Where several machines miss the same fix, it's one row, with the Instances column saying how many.
- **Columns:**
  - Fix: CVE / advisory, with Known exploited marked;
  - Severity;
  - What fixes it: package from → to, KB, or build;
  - Released, and days since;
  - Due by: from the company's days, or the shorter deadline for known-exploited fixes; "Overdue" in red when past it;
  - Instances: one machine's name, or "7 instances" with the names on hover, as on Vulnerabilities.
- **Default order:** overdue first, then known exploited, then severity, then oldest.
- The tab's count is the missing fixes, coloured red when any is overdue.

### Views and filters (as on Vulnerabilities and Software)
- **Views:** All · **Overdue** · Within deadline, each counted.
- **Filters:**
  - Severity;
  - Known exploited;
  - **Instance:** live machines only, as COM-2578;
  - **Source:** server agent, AWS, Azure…;
  - **Cloud / platform**.
- **Search:** CVE, advisory, package or KB.
- Everything is kept in the address and survives a reload. Changing any goes back to page 1.
- Filtering to one instance shows exactly that machine's missing fixes. This replaces today's Server view.

### What goes, and where it goes
- **The per-server summary lines at the top go.** Overdue is now a view, and each instance's state shows in the Instance filter beside its name ("tgc-…zone-a · 2 overdue"). The **Overview's instance panels** (COM-2574) gain a **Patching** line per machine, with its **Patch level details** window: last update, kernel, reboot to finish, agent version, updates installed.
- **Reboot to finish** stays visible on this tab, as a single line above the list naming the machines: "Reboot to finish on 3 machines: tgc-…, …". It needs doing, and it isn't a missing fix.
- **Machines that can't be judged** get one quiet line above the list saying why, never silence: "2 machines can't be checked: Azure doesn't report their installed software. Switch on Change Tracking and Inventory to include them (aspiring-flamingo, bipedal-sawfish)." The same goes for a machine judged only by its last update.
- A single-machine asset gets the same list, without the Instance filter or column.
- Empty states: "No security fixes missing." / "None match."

## Done when
- [ ] On production, AST-183 ▸ Patching shows one list across its 7 judged AWS connectors. Fixes missing on several machines are one row with "N instances". Filtering to one instance shows only its fixes, and the counts add up.
- [ ] The Overdue view shows only fixes past the company's days (or the exploited deadline).
- [ ] The line about the two Azure connectors that can't be checked shows, with the reason.
- [ ] Reboot to finish, where any machine needs it, shows above the list.
- [ ] The Overview instance panels carry each machine's patch state and Patch level details.
- [ ] A single-machine Windows server (KB fixes) and Linux server (package fixes) both read correctly.
- [ ] Polaris's missing-fixes tool reads asset-wide, with the same filters.
- [ ] `brief/information-architecture.md` (*An asset page*), `screen-conventions` and the Browser smoke pass.

## Notes
- **On the chain:** today's missing-fixes read narrows to one server at a time (`/inventory/server-agent/missing-fixes`, `server=`). It needs an asset-wide read: grouped by fix, with the machines on each, paged on the server, with severity, exploited, overdue, instance, source and search filters, and counts per view and per option. Its parameters change.
- Live machines only, and the attached machines' identity as in `core/vulnerabilities/instances.py` (COM-2575, COM-2578).
- Code: `inventory/PatchingTab.tsx`, `inventory/PatchLevelCard.tsx` (`PatchSummary`, `JudgedBy`: its "None yet past the company's days" wording moves into the views and the instance panel), `serverAgentHooks` (`useServerMissingFixes`, `usePatchLevel`), the COM-2574 instance panels, `core/server_agent/` missing-fixes read.
