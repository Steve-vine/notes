---
id: 01MAN3AGM4MQNBQC56AN2HP05K
created: 2026-12-24T22:39:06.884001Z
updated: 2026-12-27T09:49:02.389036Z
type: task
title: Compass reads a Windows Server or SQL Server release from its year and from the forms the directory and Azure report
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2720
sprint: shmmcvn
comments:
- id: 01MANB1M272B13ZPEK8RKTH3D0
  author: Steve Vine
  at: 2026-12-25T00:54:04.103431Z
  text: |-
    Pre-UAT, staging e0aabd5f5 (25 Dec, ~00:35). **Passed.**
    - E2E Test Company's software move dry run (nothing changed): "Windows Server Datacenter 2019" (SFT-33), version "2019", now becomes the **2019 release line** of SFT-17. Before, it failed with "can't tell which release line its version (2019) is on". The dry run's problems went from 13 to 12.
    - Test Company's maintenance queue now reads the Directory's "10.0 (17763)" and Azure's "Microsoft Windows NT 6.3.9600.0" as their releases (2019 and 2012 R2).
    - They still appear under Can't compare, deliberately (COM-2721): neither source gives the update, so neither is compared with a fix. The reason now reads "The source gives the build but not its update" instead of "isn't in the form Compass's version table reads".
assignee: steve
label: null
priority: high
task_status: done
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