---
id: 01MAJ206F0S0SRBYKXE80WWFR8
created: 2026-12-23T18:18:16.928199Z
updated: 2026-12-23T18:56:50.924723Z
type: task
title: 'A Software entry''s Advisories tab says Not patched where the inferred-findings preview says not affected or Possible: .NET 10 at 10.0.15 is compared with the SDK''s fixed versions'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2706
sprint: shmmcvn
assignee: steve
label:
- bug
priority: medium
task_status: active
---
Found in the pre-UAT check on 23 Dec (staging 192c28cae), while checking COM-2705.

**What was seen (E2E Test Company)**
- Inventory ▸ Software ▸ **.NET 10** (SFT-31) ▸ Advisories: Not patched 8, Affected 8, **To check 0**. All eight read "Not patched on 1 of 1 server". The server is mpwxautomate.moneypenny.local, at **10.0.15**.
- One of them is CVE-2026-96237. Its affected versions include "10.0.0 to before 10.0.15", and its Fixed in includes 10.0.15. The server has 10.0.15, yet the window says "1 server on an affected version" and "Not patched". CVE-2026-96238 is the same. CVE-2026-96957 is fixed in 10.0.13 and still reads Not patched.
- The same advisories also name SDK builds ("before 10.0.113", "before 10.0.402"), and it looks as if the tab compares the runtime's 10.0.15 with those.
- Vulnerabilities ▸ Settings ▸ inferred-findings preview, same company, same machine: ".NET (Runtime) on 1 machine (at 10.0.15, 8.0.33)". Why for **10.0.15** shows "4 findings: 4 Possible: no fix stated for this release line", and nothing Confirmed.
- So the two screens disagree about the same server. The preview says nothing is Confirmed, and four advisories are Possible. The tab says eight are Not patched and none are to check. Because of this, the tab never shows COM-2705's "No fix stated for its release line: possible" for this real case.

Screenshots: ~/compass-uat/sprint-144/COM-2705/precheck-02-e2e-dotnet-why.png and precheck-07-e2e-dotnet10-advisories.png.

**Done when**
- A Software entry's Advisories tab judges each installed version the way the preview does. It uses the same version table and release lines, so an SDK build never counts as a runtime's fix.
- For E2E's .NET 10 at 10.0.15: CVE-2026-96237 and -96238 read Patched. The four the preview calls Possible are under To check and read "No fix stated for its release line: possible".
- General, through configuration only, with no product named in code.