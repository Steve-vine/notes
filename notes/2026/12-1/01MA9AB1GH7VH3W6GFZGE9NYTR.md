---
id: 01MA9AB1GH7VH3W6GFZGE9NYTR
created: 2026-12-20T08:50:51.025639Z
updated: 2026-12-20T15:15:49.271118Z
type: task
title: Software ▸ Security says, for each advisory, where it is patched and where it isn't, and lists advisories patched everywhere under their own Patched view
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2643
sprint: szastez
blocked_by:
- 01MA9AA5PVS4R4Z2GNH710VSBY
- 01MA9CG1KH253W787671M7R3WX
- 01MA9CQ0DPZV7P204G1V13QNWZ
comments:
- id: 01MA9CGHDJHMJ7X7NG0SEPZY0D
  author: Steve Vine
  at: 2026-12-20T09:28:48.306827Z
  text: 'Changed 20 Dec (Steve): the machine list goes in the window from COM-2644, not in an expanded row. Each row keeps one compact line ("Not patched on 6 of 11 servers, 158 of 1,142 devices" / "Patched everywhere") with the count as the link. The window gains Patched alongside Affected and To check, as a Found filter, with Not patched first. Now blocked by COM-2642 and COM-2644.'
- id: 01MA9CQF7C1PRK8G2NKJ4667W4
  author: Steve Vine
  at: 2026-12-20T09:32:35.436161Z
  text: 'Changed 20 Dec (Steve): Security becomes the standard lists Advisories and Vulnerabilities in COM-2645. This task now adds Not patched (default) / Patched next to that list''s views (All · Affected · To check), with counts, paged on the server like the rest of the list. Now blocked by COM-2642, COM-2644 and COM-2645.'
- id: 01MA9THZFZEFEMM4RSDYJJ8NZS
  author: Steve Vine
  at: 2026-12-20T13:34:15.55106Z
  text: |-
    Built and merged: PR #2639, 20 Dec 13:34 UTC (on top of COM-2642, 2644 and 2645).

    What changed:
    - Software ▸ Advisories now has the views Not patched (the default: affected or to check somewhere) · Affected · To check · Patched · All, each with its count. Patched lists the advisories every installed copy is past, newest first unless you sort.
    - Each row's Installed column says where it stands on every copy installed, e.g. "Not patched on 6 of 11 servers, 158 of 1,142 devices", "3 to check" (under the verdict for one to decide), or "Patched everywhere: 11 servers, 1,142 devices on 8.0.33 or later". Each phrase opens the assets window from COM-2644, which now groups machines as Not patched / Patched / To check, each counted. That is where you see, for example, MPATLHVHOST1 on 8.0.34 under Patched.
    - Not linked, Not tracked and not deployed read as before. The known-exploited vulnerabilities raised are unchanged: a patched advisory raises nothing.
    - Polaris (inventory_get_software_asset) gets the same per advisory: not patched / patched / to check / installed counts, the not-patched and patched totals, and a choice of which advisories to list (not_patched, patched or all). No new Copilot tool.

    Departures from the task text: Not patched and Patched are views on the COM-2645 list rather than a panel title, the machines are in the window rather than in an expanded row (as agreed in the comments), and the list pages on the server rather than stopping at 100.

    Tests: a backend test with two servers (one below the fix, one past it) plus an advisory fixed before either covers the views, counts, the Patched view and the order. Polaris counts have a unit test. Vitest covers the row phrases, the default view, Patched sent to the server, the window's Patched group, and a patched-everywhere row. The unit suite and the advisory, server-version and assistant integration tests pass, including after merging in COM-2649.

    What to check (production, after release): SFT-30 .NET 8 opens on Not patched, and each row reads "Not patched on x of 11 servers, y of 1,142 devices". CVE-2026-47304 sits under Patched once nothing older than 8.0.29 is left. For CVE-2026-105016 the window shows MPATLHVHOST1 under Patched.
- id: 01MAA0BYCQQVFMT7A78DMZANC9
  author: Steve Vine
  at: 2026-12-20T15:15:49.270838Z
  text: |-
    Pre-UAT on staging (0ebcb9987, 20 Dec ~15:20 UTC), E2E Test Company, as E2E Admin A: **Passed**.
    - SFT-32 .NET 8 ▸ Advisories opens on Not patched (17) by default.
    - Each row's Installed column says where the advisory isn't patched, e.g. "Not patched on 1 of 1 server" for the Visual Studio RCE advisories fixed in 8.0.34, where the server runs 8.0.33.
    - Patched (100) lists the advisories patched everywhere, shown as "Patched everywhere: 1 server". The URL carries adv=patched, and the default sort is newest first.
    - With Critical and Known exploited only, Not patched 0 and Patched 2: both known-exploited criticals are patched on E2E's copy.
    Still to see on production: SFT-30 .NET 8, where the device and server counts per advisory are larger.
    Screenshots: ~/compass-uat/141/COM-2643/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Asked by Steve on production, 20 Dec 2026, on Software ▸ SFT-30 .NET 8 ▸ Security: "all known vulnerabilities are displayed for that software but it's not known which ones have been patched and which haven't."

Build after **COM-2642**. Until then, most .NET advisories wrongly read as unpatched everywhere.

## Today
- An advisory shows only while at least one copy is on an affected version. Once every copy is past the fix, it disappears without saying so, so nobody can see it was dealt with.
- The Installed column says "Affected" and lists the machines still affected, one per line. It doesn't say how many are already on the fix. "6 servers, 158 devices on an affected version" doesn't tell you whether that is 6 of 11, or 158 of 1,142.

## What people see after
- **Views** over the advisories list: **Not patched** (the default: affected somewhere, today's list), **Patched** (every installed copy on a fixed version) and **All**, each with its count. The panel title keeps "Security advisories · n", counting the view shown.
- **Each row says where it stands**, in the Installed column:
  - "Not patched on 6 of 11 servers, 158 of 1,142 devices", with the known-exploited mark as today.
  - "Patched everywhere: 11 servers, 1,142 devices on 8.0.33 or later" (the fixed version for their line).
  - Copies that can't be judged are counted separately: "3 to check: versions can't be compared".
- **Open the row** to see each machine's name and version, grouped Not patched / Patched / To check. The Not patched group comes first, and each group is one machine per line (Steve's list rule). Server names link to the technology asset. A long device list shows the first 20 with "and 1,122 more", plus a link to Devices filtered to the software, as the Devices tab already does.
- The **Open vulnerabilities** panel is unchanged: it is the Register's view.
- Polaris (`inventory_get_software_asset`) reports the same: per advisory, how many are not patched, patched and to check, and it can be asked for the patched ones.

## Done when
- [ ] On production after release (with COM-2642), SFT-30 .NET 8 opens on **Not patched**, and each row reads "Not patched on x of 11 servers, y of 1,142 devices".
- [ ] The **Patched** view lists the advisories every copy is past (e.g. CVE-2026-47304, fixed in 8.0.29, once nothing older is left), each reading "Patched everywhere".
- [ ] Opening a row shows the machines in the three groups with their versions. MPATLHVHOST1 (8.0.34) is under Patched for CVE-2026-105016.
- [ ] Software that isn't linked to a Security Feed product, is marked Not tracked or isn't deployed reads as today.
- [ ] Pre-UAT on staging: an E2E Software entry linked to a feed product with one copy below the fix and one past it shows the advisory under Not patched as "1 of 2", the open row shows one machine under each group, and moving it to Patched works once both are past.

## Notes
- **On the chain**: the API has to return advisories patched everywhere (today `advisory_match.judge` drops them when the worst verdict is not affected) and per-advisory not-patched / patched / to-check counts. That is a new view parameter or field on `GET /software-assets/{id}/security`, so regenerate schema.d.ts. The per-system verdicts already exist (`Advisory.systems`); only `hit` is sent today.
- Keep the 100-row cap per view, with the count saying how many there are. Patched advisories sort newest first; Not patched keeps "most urgent first".
- Inventory is at 127 of 128 Copilot tools: extend the existing tool, don't add one.
- Front end follows the screen conventions (views as on other list tabs).
- **Don't start yet**: log-only session; Steve gives the word to build.