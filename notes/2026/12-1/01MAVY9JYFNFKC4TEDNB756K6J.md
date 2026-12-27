---
id: 01MAVY9JYFNFKC4TEDNB756K6J
created: 2026-12-27T14:25:54.639796Z
updated: 2026-12-27T16:56:51.900467Z
type: task
title: The software move files an entry under the product the live map gives its titles, platform rules included
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2740
sprint: shmmcvn
comments:
- id: 01MAVZ6J7TN0AK5DK1SMGCR172
  author: Steve Vine
  at: 2026-12-27T14:41:44.185931Z
  text: |-
    PR #2730 (https://github.com/RootCause-IT/compass/pull/2730), set to auto-merge into main. It is independent: no migration and no API change.

    Cause, confirmed in code: the move read the titles discovery found for an entry without each machine's platform. A rule kept to Windows (SMR-844) never held, so the broader Defender for Endpoint rule (SMR-321) took the title. SFT-219 and SFT-186 came out right only because another rule, not kept to a platform, maps their titles to the same product: withdrawing SMR-842 or SMR-843 in the preview changes nothing.

    Fix: the move now reads each discovered title on the platform of the server it was found on, the same answer as the preview and Discovered ▸ Software. An entry's own title is read on its machines' platforms too. A title that maps differently per platform keeps the "maps to several products" problem.

    Tests: a Windows-only rule beats a broader rule on a Windows server, so the entry becomes the platform product's catalogue entry. The same title on Windows and Linux gives "several products". Both tests fail on main.

    After release, Moneypenny's dry run should file SFT-226 under the Defender for Endpoint network scanner component.
- id: 01MAW0CJY45XBFKW204S8YPV9W
  author: Steve Vine
  at: 2026-12-27T15:02:30.084131Z
  text: 'PR #2730 merged to main as 792f82ad9; every check passed. The same fix covers SFT-244 ("its titles map to several products"): its "Microsoft ASP.NET Web Pages" on the Windows server MPWXWebApp01 is now read on Windows, so SMR-845 wins over SMR-681–684. That is noted in the PR body. Not released yet.'
- id: 01MAW45EQD3XSH7P97BFCXZDK5
  author: Steve Vine
  at: 2026-12-27T16:08:30.701025Z
  text: |-
    Pre-UAT on staging d1531d66c (with COM-2741/2742), E2E Test Company, 27 Dec ~16:15: **Passed** (what E2E can show).
    - Software move dry run runs cleanly. Entries file as before: Windows 11 releases under SFT-27, .NET 8 under SFT-31 via its discovered titles, Windows Server Datacenter 2019 under SFT-17. Remaining problems are only E2E test titles with no product in the map.
    - Benchmark: 217 cases, 0 breaks.
    - E2E has no title with a rule kept to one platform, so the SFT-226 and SFT-244 cases can't be shown here. The PR's two integration tests cover them (Windows-only rule wins on a Windows server; one title on two platforms is left for a person).
    - After v0.64.0 on production: the Moneypenny dry run should file SFT-226 under the network scanner component and SFT-244 under ASP.NET MVC.
- id: 01MAW6XZXWFH38MPAX96M039Y5
  author: Steve Vine
  at: 2026-12-27T16:56:51.90016Z
  text: |-
    Production, v0.64.0 (27 Dec 16:46): Passed. Moneypenny Software move dry run: SFT-226 now files as the catalogue entry of "Microsoft · Defender for Endpoint network scanner (Component)" (found by discovered titles), and SFT-244 files under "Microsoft · ASP.NET MVC (Framework)" as already moved, beside SFT-76. Benchmark 217 cases, 0 breaks.

    Side effect found: SFT-10/24/87 (Ubuntu release lines) now report "titles map to several products". The Python package counted as part of each entry is filed by its Linux-only rule, which now holds. Logged as COM-2743 and being fixed: the move judges an entry by its own titles first.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Found 27 Dec 2026** in Moneypenny's Software move dry run on production v0.63.0.

**What's wrong.**
- SFT-226 "Microsoft Defender for Endpoint network scanner" (on MPWXUniPrint, a Windows server) is filed by the move under **Microsoft · Defender for Endpoint (Agent)** ("found by: discovered titles"), so the move calls it a second entry of SFT-146 and reports a problem.
- The live software map files that title under **Microsoft · Defender for Endpoint network scanner (Component)**: approved rule SMR-844 (title is "Microsoft Defender for Endpoint network scanner", on Windows). Previewing the withdrawal of SMR-844 shows the title "before: … network scanner (Component), after: Defender for Endpoint (Agent)", so SMR-844 is what wins today.
- So the move and the live map disagree about the same title. Likely cause (to confirm in code): the move resolves an entry's titles without the machines' platform, so a rule kept to one platform ("on Windows") never applies and a broader rule (SMR-321) wins. SMR-842 (Kerberos Configuration Manager, SFT-219) and SMR-843 (SQL Server Extension, SFT-186) are also Windows-only but resolve correctly in the same dry run — find out why they differ (perhaps their competing rules were withdrawn).

**Fix.** The move files each entry under the product the live map gives its titles on the machines it is installed on, the same answer the preview and Discovered ▸ Software give: platform, devices/computers and every other rule condition included. No migration or API change expected.

**Done when**
- A test: a title mapped by a platform-scoped rule to product A and by a broader rule to product B, installed on a machine of that platform, is filed by the move under A.
- Moneypenny's dry run after release files SFT-226 under the network scanner component, so it becomes a catalogue entry rather than a "second entry of SFT-146" problem.
- Note in the PR whether it's independent.