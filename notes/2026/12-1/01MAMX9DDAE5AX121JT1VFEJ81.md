---
id: 01MAMX9DDAE5AX121JT1VFEJ81
created: 2026-12-24T20:53:39.370085Z
updated: 2026-12-27T09:48:52.077995Z
type: task
title: The shared software map knows Windows Server editions, the common Linux distributions and the everyday runtimes
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2718
sprint: shmmcvn
comments:
- id: 01MAN3BRTSJC8KM9E8Q3DXXKM3
  author: Steve Vine
  at: 2026-12-24T22:39:48.057063Z
  text: |-
    Pre-UAT, staging 811ee105f (24 Dec, ~22:40). **Passed.**
    - Test Company's software map now covers 84 of its 1,537 titles, up from 67. Every title with "Windows Server" in it maps except the two ".NET … Windows Server Hosting" titles, which are .NET hosting bundles, not the operating system. Every Ubuntu title maps.
    - E2E Test Company's software move dry run (nothing changed):
      - "Windows Server Datacenter 2019" (SFT-33) now finds Microsoft · Windows Server.
      - "UBUNTU 24.04" (SFT-35) becomes the catalogue entry for Canonical · Ubuntu.
      - ".NET 8" (SFT-32) becomes a release line of .NET.
    - Next blocker, logged as **COM-2720** and being built: SFT-33 still can't become a release line, because Compass can't read a release from the version "2019". The maintenance queue also lists Windows Server versions "10.0 (17763)" (Directory) and "Microsoft Windows NT 6.3.9600.0" (Azure) as Can't compare.
assignee: steve
label: null
priority: high
task_status: done
---
Found 24 Dec in production setup step 7, the software move dry run for Moneypenny. Only 29 of 351 Software entries could move; 272 failed with "no product in the map matches its title". The map that ships with Compass (34 products, 37 title rules) misses titles every company has:

- **Windows Server with its edition before the year.** "Windows Server Datacenter 2019", "Windows Server Standard 2012 R2", "Windows Server Datacenter 2025" and so on don't match the Windows Server rule, which expects the year straight after "Windows Server". That is a defect: those are what the directory and the server agent report.
- **Linux distributions:** Ubuntu (LTS releases), Red Hat Enterprise Linux, CentOS Linux, Debian, AlmaLinux, Amazon Linux.
- **Runtimes and their naming:** ".NET 8", ".NET Core 3.1", ".NET Framework 4.x" (as titles, not only as discovered names); the Microsoft Visual C++ Redistributables, as their own product per year family; Node.js.

**Done when:**
- Each of those titles maps to the right product (an operating system's edition kept apart where support differs), with Security Feed names where known.
- Benchmark cases cover them, and every existing case still passes.
- On production, after the release, a fresh dry run for Moneypenny moves the server operating systems, Linux distributions and runtimes it lists today as having no product.