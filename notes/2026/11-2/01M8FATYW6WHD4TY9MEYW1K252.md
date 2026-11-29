---
id: 01M8FATYW6WHD4TY9MEYW1K252
created: 2026-11-27T20:23:35.558518Z
updated: 2026-11-29T11:28:50.124732Z
type: task
title: 'Patch level: each reporting server shows its build and revision, its installed updates and when it was last updated, and is Behind after a company''s number of days (default 35)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2206
sprint: smfrbak
blocked_by:
- 01M8FATKBRPVSNTVEM5E7C89ZT
comments:
- id: 01M8FWT929MRT7DCQZ3NPT5NAW
  author: Steve Vine
  at: 2026-11-28T01:37:47.593162Z
  text: |-
    Built: PR #2219, merged to main (not on staging yet; it goes with the sprint's deploy).

    What's there:
    - Each server reporting through the agent now has a patch level: its build and revision, the updates it has installed (Windows) and the date of its last update (Windows, or when a Linux package was last installed or upgraded).
    - A technology asset with such a server shows a Patch level card: "Build 20348.2849 · last update installed 12 Nov 2026 · 41 updates installed", Up to date or Behind ("Last update installed 52 days ago; this company expects one every 35 days"), the updates newest first, and when the agent said so.
    - The server agent card gets "Expect an update at least every [35] days", a Patch level column with Behind, and a "Behind on updates only" switch to list just those.
    - Updates never appear in the Software register.

    A detail worth knowing: Windows writes an update's installed date as text in the server's own locale. Compass reads it month first, as Windows does, and never guesses when it can't be sure. Windows Update's own history, which has exact dates, fills in or confirms it.

    For you to look at:
    - A Windows server's KB list and last update date once one reports (Couldn't check for me).
- id: 01M8HQPTAS7A52MQGKVGW0ZY67
  author: Steve Vine
  at: 2026-11-28T18:47:00.185058Z
  text: |-
    Pre-UAT (28 Nov, staging 193ce3633, as E2E Admin A): **Passed for Linux**, after fix-forward COM-2245. **Couldn't check Windows.**

    - srv-rig-ubuntu's Patch level card (AST-69) reads "24.04.5 LTS (Noble Numbat) · last package change 28 Nov 2026" and, since sprint 131, "Behind" by missing fixes.
    - srv-rig-rocky reads its release and last package change the same way.
    - What failed first: Linux servers said "Build … · 0 updates installed", as though never patched. COM-2245 (deployed 18:41) removes the count and the "Build" prefix for Linux.

    Couldn't check: a Windows server's build and revision, its installed updates (KB list) and last update. There's no Windows server on staging, so please look at one. Screenshot: ~/compass-uat/130/COM-2206/.
- id: 01M8KH17EC9BW3Y0JMM7X0N35J
  author: Steve Vine
  at: 2026-11-29T11:28:50.124524Z
  text: |-
    Follow-up (29 Nov, Windows): **Passed for Windows**, on Steve's real test server mpwxautomate (AST-71).
    - **Card:** the Patch level reads build 17763.9487, last update installed 14 Nov 2026, and 44 updates installed.
    - **Updates:** listed newest first with their kind and date, from KB5131084 and KB5131085 (Security Update, 14 Nov) back to KB4470788 (12 Mar 2019). Windows writes those dates in the server's locale; all 44 read correctly.
    - **Judgement:** Up to date, judged by fixes (sprint 131), with nothing missing.

    Watch-out found while checking: reading a Windows server's patch level cost the API about 265 MB a time and got staging's API OOM-killed. Fixed forward in COM-2269, now on staging.
assignee: steve
label:
- feature
priority: high
task_status: done
---
**On the chain** (new table and API). ADR 0187 §7. After COM-2205.

## What people see
- A **Patch level** section on a reporting server and its technology asset: "Build 20348.2849 · last update installed 12 Nov 2026 (KB5044284) · 41 updates installed", with the list of installed updates (KB number, description, installed on), newest first.
- **Up to date** or **Behind** ("Last update installed 52 days ago; this company expects one every 35 days"). A server not reporting shows its last known patch level with "as of 3 Oct".
- **Inventory ▸ Discovery settings ▸ Servers from the agent** gains **Expect an update at least every [35] days**.
- **Inventory** gets a way to list servers that are Behind (a filter on technology assets, or a column; pick what fits the existing list).
- Updates still never appear in the Software register (ADR 0114).
- Linux servers: build/revision is the kernel and distribution version; "last update" is the newest package install date where the package manager records it, otherwise "Not reported".

## Notes (technical)
- New table of installed updates per discovered resource, replaced whole on each read (same rule as software). Windows: osquery `patches` (hotfix_id, description, installed_on) plus `os_version.revision`; consider `windows_update_history` where present for a more reliable last-installed date — decide in the PR. Parse `installed_on` defensively (locale formats).
- Per-company setting on the agent connection (days, default 35).
- The built-in check that judges this lands with the checks task; this task gives it its facts.

**Done when:** on staging, the test-rig server shows a patch level and flips to Behind when the company's number of days is set below its last update's age; a Windows server Steve installs shows its KBs and last update date (Couldn't check for me).