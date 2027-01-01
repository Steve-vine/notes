---
id: 01MB8JG5P0C5JC0G2X72M9SERP
created: 2027-01-01T12:09:55.136535Z
updated: 2027-01-01T17:58:28.374319Z
type: task
title: 'Software register: an entry lists only the machines that have that product, and its Advisories count machines, not copies'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2818
sprint: svc4rgm
comments:
- id: 01MB8TBTW0R3YQZT7QH52CZMTA
  author: Steve Vine
  at: 2027-01-01T14:27:21.600593Z
  text: |-
    Test case from production, 1 Jan 2027: SFT-76 Microsoft Visual Studio Professional 2013.

    It reads Deployed on 7 servers (AST-15, 25, 29, 53, 56, 66, 171) and 3 devices, but no installed title names Visual Studio Professional 2013. What it lists is other Microsoft software from the older filing. Matched by server and version to the product map:
    - 4.0.40804.0: ASP.NET MVC 4 Runtime (AST-25, 29, 56, 171)
    - 4.0.8876.1: SQL Server Compact (AST-29, 171)
    - 11.1.2818.0: SQL Server 2012 Data-Tier App Framework (AST-25, 29)
    - 11.4.7001.0: SQL Server 2012 ScriptDom (AST-25, 29)
    - 12.0.2000.8: SQL Server 2014 shared parts (AST-29)
    - 11.0.2100.60: SQL Server 2012 shared parts (AST-25)
    - 2.5.5631 Open XML SDK and 4.1.62812.0 WCF RIA Services (AST-171)
    Not matched to a title: the versions on AST-15, 53 and 66, some on the others, and the 3 devices.

    Steve unlinked it from ASP.NET MVC today, so it is the catalogue entry for no product. This task needs to cover that: an entry with no product must not keep the older filing's machines. Expected here: not deployed, 0 servers, 0 devices, and it can then be deleted (delete is refused while an entry counts as in use).
assignee: steve
label:
- bug
priority: high
task_status: active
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