---
id: 01MB8JG5P0C5JC0G2X72M9SERP
created: 2027-01-01T12:09:55.136535Z
updated: 2027-01-01T12:10:37.005547Z
type: task
title: 'Software register: an entry lists only the machines that have that product, and its Advisories count machines, not copies'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2818
sprint: svc4rgm
assignee: steve
label:
- bug
priority: high
task_status: backlog
---
**Found in the Inventory review, 1 Jan 2027 (production, v0.73.0).** Independent.

## What's wrong
1. **"Deployed on" lists machines without the product.** SFT-76 (Visual Studio Professional 2013) lists 7 technology assets and 3 devices. Its product in the software map is ASP.NET MVC (Framework), which 4 servers have. Each server is listed for a mix of unrelated versions (4.0.30319, 11.4.7001.0, 12.0.2000.8…).
   The review reported the same on SFT-46 Entra Connect Sync (7 of 8 wrong), SFT-73 SSMS 18 (4 wrong) and SFT-85 SQL Server 2017 (2 wrong). SFT-38 Power Automate goes the other way: 1 device shown, 1,044 in the map.
2. **Advisories count copies.** The review saw SFT-97 say 6 servers (3 have it), SFT-73 11 (9) and SFT-67 12 devices (10).

## Cause
- "Deployed on" still uses the older filing (`software_filing.keys_of`, `software_reads._installed_as`), not the software map that product decisions use.
- The Advisories tab builds one system per installed copy, not per machine.

## Fix
1. An entry that is a product's catalogue entry takes its machines and versions from the software map: the list, its counts, licences used and the Software tab on assets.
2. Advisories count each machine once, at its worst state.
3. SFT-76 itself is wrong data: the Visual Studio entry is the catalogue entry for ASP.NET MVC. Re-pointing it is a production change for Steve to approve.

## Done when
- The machines on an entry are exactly the machines Products shows for it, on SFT-38, SFT-46, SFT-73, SFT-76 and SFT-85.
- Before building, compare every entry's old and new machine list on production data and show Steve the differences.