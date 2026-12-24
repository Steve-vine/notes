---
id: 01MAMX9DDAE5AX121JT1VFEJ81
created: 2026-12-24T20:53:39.370085Z
updated: 2026-12-24T20:53:45.356008Z
type: task
title: The shared software map knows Windows Server editions, the common Linux distributions and the everyday runtimes
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2718
sprint: shmmcvn
assignee: steve
priority: high
task_status: active
---
Found 24 Dec in production setup step 7, the software move dry run for Moneypenny. Only 29 of 351 Software entries could move; 272 failed with "no product in the map matches its title". The map that ships with Compass (34 products, 37 title rules) misses titles every company has:

- **Windows Server with its edition before the year.** "Windows Server Datacenter 2019", "Windows Server Standard 2012 R2", "Windows Server Datacenter 2025" and so on don't match the Windows Server rule, which expects the year straight after "Windows Server". That is a defect: those are what the directory and the server agent report.
- **Linux distributions:** Ubuntu (LTS releases), Red Hat Enterprise Linux, CentOS Linux, Debian, AlmaLinux, Amazon Linux.
- **Runtimes and their naming:** ".NET 8", ".NET Core 3.1", ".NET Framework 4.x" (as titles, not only as discovered names); the Microsoft Visual C++ Redistributables, as their own product per year family; Node.js.

**Done when:**
- Each of those titles maps to the right product (an operating system's edition kept apart where support differs), with Security Feed names where known.
- Benchmark cases cover them, and every existing case still passes.
- On production, after the release, a fresh dry run for Moneypenny moves the server operating systems, Linux distributions and runtimes it lists today as having no product.