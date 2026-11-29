---
id: 01M8K6PEBCWYCH451F78G0KJ8M
created: 2026-11-29T08:28:10.988142Z
updated: 2026-11-29T16:20:52.886396Z
type: task
title: 'SQL Server and Exchange are matched exactly: each server''s build against Microsoft''s fix for its own update line (GDR or CU for SQL Server, its CU for Exchange)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2249
sprint: srsrrbg
assignee: steve
label:
- feature
priority: high
task_status: active
---
**On the chain** (expected: matching data and the patch level read). Follows ADR 0188 §3. Deferred from COM-2213.

## Why
SQL Server and Exchange still take the "possibly affects us" route, for a person to confirm. Microsoft ships their fixes on parallel lines whose builds can't be compared across lines:
- **SQL Server:** a GDR line (security fixes only) and a CU line (cumulative updates), each with its own fixed build.
- **Exchange:** one security update per supported cumulative update (CU).

Comparing a server's build with the wrong line would say "not affected" wrongly. So Compass needs to know which line each server is on, then compare with that line's fix only.

## What people see
- **Missing fixes:** a Windows server running SQL Server or Exchange lists the security fixes its build lacks on its Patch level card, next to its Windows ones, e.g. "CVE-2026-21522 · High · SQL Server 2019 (CU line) 15.0.4375.4 → 15.0.4385.2 · KB5046860".
- **Vulnerabilities:** Version match vulnerabilities are raised and closed for those fixes, like Windows ones (ADR 0188 §6).
- **Feed item:** reads "Affects us: exact match", with each server's line and build, or "has the fix: not affected, exact match".
- **Line not covered:** an Exchange server on a CU Microsoft no longer fixes reads "Exchange 2019 CU12 gets no security updates: can't tell exactly; it's out of support", and is flagged as out of support.
- **Build not known:** a server whose SQL Server or Exchange build can't be read stays on the possible route, saying why.

## Notes (technical)
- **Microsoft data:** the Microsoft reader's product names already carry the line ("… (GDR)", "… (CU 28)", "Exchange Server 2019 Cumulative Update 14"). Keep the line on each fixed build.
- **The server's line:**
  - SQL Server: from its build range within the release (GDR builds and CU builds don't overlap).
  - Exchange: from its build's third part (15.2.1544 = CU14).
- **Reading the build through the agent:**
  - SQL Server: the instance's PatchLevel registry value.
  - Exchange: ExSetup.exe's file version. osquery's `file` table gives product_version on Windows.
  - Add the questions if the programs list isn't exact enough. Confirm both on the real Windows test server Steve is adding to staging.
- **Cloud SQL Server VMs:** take the same route when discovery reports the full build.

**Done when:** in CI, a GDR-line build lacking a GDR fix is missing it, while a CU-line server isn't judged by the GDR fix (and the reverse); an Exchange CU14 build below its security update is missing it; an out-of-support CU reads "can't tell". On staging, once Steve's Windows test server reports: its SQL Server (if installed) is judged exactly.