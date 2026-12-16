---
id: 01M9XXHDR2354JKAE72NZMCZY2
created: 2026-12-15T22:35:29.922789Z
updated: 2026-12-16T02:31:44.190964Z
type: task
title: 'Technology asset: Configuration checks and Patch level move off the Security tab to their own tabs, Configuration and Patching, in the standard list layout'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2571
sprint: szastez
blocked_by:
- 01M9XXC1QAJJ4ZVJKNCE9YVHS1
comments:
- id: 01M9Y5E7XVNAFKJAJ7AKFC98BJ
  author: Steve Vine
  at: 2026-12-16T00:53:34.267346Z
  text: |-
    Done — merged in PR #2563. Not on staging yet; it goes with the rest of the sprint.

    What people see on a technology asset:
    - **Configuration** is its own tab, a list in the register frame: one row per check per server.
      - Views: All · Failing · Couldn't tell · Not checked yet · Excluded · Passing, each counted.
      - Search, and sortable Result, Check, Server and Seen columns. Server only shows when there's more than one server.
      - Exclude and include work as before, and the note about checks for another platform stays.
    - **Patching** is its own tab.
      - The head has one summary line per server and a "Patch level details" button, which opens the full patch level.
      - Below that is the list of missing fixes, with a Server view when several servers are judged and Severity views (All, Known exploited, Critical…Low) with counts.
      - Columns: CVE (opens the security feed item), Severity, Exploited, Fixed by, Released. It pages 50/100/200.
    - The Overview's configuration and patch health lines open these tabs.

    Checks: front-end typecheck, lint and format clean; 584 tests passed; CI green.
- id: 01M9YB1ZSYY95FR072X7V36V89
  author: Steve Vine
  at: 2026-12-16T02:31:44.190747Z
  text: |-
    Pre-UAT on staging afa60011d (E2E Test Company): **Passed, with one gap noted.**
    srv-rig-ubuntu (AST-69):
    - **Configuration 4** (red): views All 15 · Failing 4 · Couldn't tell 3 · Not checked yet 0 · Excluded 2 · Passing 6, which add up. Failing comes first, e.g. "CHB-17 · Administrators hold only allowed members — Not on the allowed list: ubuntu (member of sudo)". "Checked or excluded" is the last column.
    - **Patching 56**: "BEHIND — missing 56 security fixes; the oldest was released 686 days ago · last update 3 Dec 2026", with "Patch level details" on the right.
      - Views: All 56 · Known exploited 0 · Critical 3 · High 25 · Medium 12 · Low 9.
      - Pages 1–50 of 56, with the page bar fixed at the foot.
    - A hand-entered asset (AST-32) shows neither tab.

    **Gap:** Patching has no search box (CVE / KB / package). The missing-fixes read can't search, and adding one would have put the task on the chain, so I left it out. Patching's headings also don't sort; it keeps worst-first order. Say if you want either as a follow-up.
    Screenshots: ~/compass-uat/sprint-141/COM-2571/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Asked for by Steve testing Technology Assets, 15 Dec 2026. Follows COM-2570 (the Software tab's list layout).

## What's wrong
A technology asset's Security tab stacks four cards: Vulnerabilities, then Configuration checks (wide) beside Patch level (narrow), then Secrets. Configuration and Patch level are long lists in cards. A server can fail many checks, and lack hundreds of security fixes, shown 50 at a time behind "Show more". So they scroll the whole page, and Patch level is squeezed into a third of the width.

## What people see
### Two new tabs
They sit after Security: **Overview · Software · Security · Configuration · Patching · Relationships · Access · History**. Each shows only when the asset has a server reporting through the agent, the same rule as the cards now. Each uses the standard list layout from COM-2570: the header, tabs, views and search **stay put**, the rows **scroll** under sticky column headings, and the page bar is **fixed at the bottom** ("1–50 of 63", page numbers, Per page). Views, search, sort and page are kept in the address, each tab under its own key.

### Configuration tab
- **Tab count:** the failing checks, in red ("Configuration 12"), or none when nothing fails.
- **Views:** All · Failing · Couldn't tell · Not checked yet · Excluded · Passing, each with its count. This replaces the summary pills and "+ N more passing". The default is **All**, in the current order: failing, then couldn't tell, not checked yet, excluded, then passing.
- **Search:** a check's reference or name, or what was seen.
- **Columns:**
  - Result (pill);
  - Check (CHB-13 · Servers' system drives are encrypted, linking to the check);
  - **Server**, shown only when the asset has more than one agent server;
  - What was seen;
  - Checked or excluded (the switch, and who excluded it and why).
- **Excluding** a check for this server, with a reason, and setting it back to Checked work as now.
- The note "10 Linux-only checks don't apply" shows as a quiet line under the views.

### Patching tab
- **Tab count:** the missing security fixes ("Patching 214"), red when any is known exploited or past the company's days.
- **At the top, staying put:** each server's patch level, one line each. For example: "MPWXDATAWH: missing 214 security fixes; the oldest was released 412 days ago · last update 23 Nov 2026", the Linux kernel and reboot notice, or "judged by its last update: …" where fixes can't be told.
- **Views:** All · Known exploited · Critical · High · Medium · Low, with counts.
- **Search:** a CVE, a KB or a package name.
- **Columns:**
  - CVE;
  - Severity;
  - Exploited;
  - Fixed by (KB5046616, or package from → to with its advisory, or the SQL Server / Exchange build);
  - Released;
  - Server, when more than one.
- The order is worst first, as now. The fixes come in pages from the server, so a server lacking thousands still opens quickly. "Show more" goes, because the page bar replaces it.

### Security tab
- It keeps **Vulnerabilities** and **Secrets**.
- Its count no longer includes checks or patching.
- It's hidden when it has neither, as now.

### Elsewhere
- On Overview, the Security health lines **Configuration** and **Patching** open the new tabs.
- CHB check pages and Polaris links that pointed at the old cards land on the new tabs.

## Done when
- [ ] On production, an agent server (e.g. MPWXDataWH, AST-14) shows Configuration and Patching tabs with the standard layout and fixed page bar. Its Security tab shows only Vulnerabilities and Secrets.
- [ ] A hand-entered asset with no agent shows neither new tab.
- [ ] Configuration's views and counts add up to the same results the old card showed. Exclude and set back to Checked still work and update the counts and the check's own page.
- [ ] Patching pages through all missing fixes from the server (no "Show more"). The views filter by severity and known exploited, and the per-server summary stays at the top.
- [ ] Security health lines and old links land on the right tab.
- [ ] `brief/information-architecture.md` (*An asset page*) lists the tabs. `screen-conventions` and the Browser smoke pass every tab for each test account.

## Notes
- Front end, using the existing reads. The missing fixes list already pages (`offset` / `limit`) and filters by `severity`, `exploited_only` and `server`. A search by CVE / KB / package isn't in that read. If it's added, the task joins **the chain** (API change). Otherwise it's independent.
- Stacks on **COM-2570**, which makes a list tab use the fixed-bar frame on an asset page. Build after it.
- Code: `inventory/SecurityTab.tsx` (cards and the Grid), `inventory/ServerConfigurationCard.tsx` (verdicts, `LISTED` order, exclude / include, Linux-only note), `inventory/PatchLevelCard.tsx` (per-server facts, `MissingFixes`, paging 50 at a time from `/inventory/server-agent/missing-fixes`), `pages/ContainerDetailPage.tsx` (tabs, `securityTab` count), `inventory/TechnologyOverview.tsx` `SecurityHealthPanel` (landing tab/anchor), `ANCHORS` in `technologySignals.tsx`.
