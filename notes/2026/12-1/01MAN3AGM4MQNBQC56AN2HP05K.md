---
id: 01MAN3AGM4MQNBQC56AN2HP05K
created: 2026-12-24T22:39:06.884001Z
updated: 2026-12-24T22:39:09.685151Z
type: task
title: Compass reads a Windows Server or SQL Server release from its year and from the forms the directory and Azure report
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2720
sprint: shmmcvn
assignee: steve
priority: high
task_status: active
---
Found 24 Dec in COM-2718's pre-UAT on staging. Now that Windows Server editions map, the software move's dry run stops at the next step:
- "a second entry for Microsoft · Windows Server, but Compass can't tell which release line its version (2019) is on, so it can't become a release line".
- On production the same happens to Windows Server 2003 and 2012 R2 and to SQL Server 2012, 2016, 2017, 2019 and 2022.
- The maintenance queue also lists Windows Server versions as Can't compare:
  - "10.0 (17763)" from the Directory
  - "Microsoft Windows NT 6.3.9600.0" from Azure

**Done when:**
- A Windows Server version that is its year (2003, 2008, 2008 R2, 2012, 2012 R2, 2016, 2019, 2022, 2025) reads as that release line. So does a SQL Server version that is its year (2012, 2014, 2016, 2017, 2019, 2022).
- "10.0 (17763)" reads as Windows Server 2019's build, and likewise every build Compass already knows. "Microsoft Windows NT 6.3.9600.0" reads as 2012 R2.
- Version-table rules in configuration, never code that knows a source. Benchmark cases for each, and every existing case still passes.
- Staging's E2E dry run makes "Windows Server Datacenter 2019" a release line. The maintenance queue's Windows Server Can't-compare rows are gone.