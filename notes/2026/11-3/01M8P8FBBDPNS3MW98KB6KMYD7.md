---
id: 01M8P8FBBDPNS3MW98KB6KMYD7
created: 2026-11-30T12:56:58.989472Z
updated: 2026-11-30T12:57:03.527086Z
type: task
title: 'A server reporting through the agent keeps its Windows edition: "Windows Server 2019 Datacenter", not "Windows Server 2019" with no edition'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2309
sprint: srsrrbg
assignee: steve
label:
- bug
priority: low
task_status: todo
---
**Independent** (how a reported operating system becomes a software entry; no migration or API change expected). Follows COM-2205. Steve found it on 30 Nov.

## What's wrong
mpwxautomate reports its operating system as "Microsoft Windows Server 2019 Datacenter" (shown on its discovered entry). Its software list shows **"Windows Server 2019"** with no edition. The edition was dropped when the reported name became a software entry, so the Software register, support dates and licensing views can't tell Datacenter from Standard. The Software register has editions for exactly this ("Windows Server Standard 2019" is not "Windows Server Datacenter 2019").

## What people see after the fix
- **The edition is kept:** the operating system in a server's software list carries the edition the server itself reports: "Windows Server 2019 · Datacenter". The same goes for Standard, Essentials and Datacenter: Azure Edition, and Server Core installations of each.
- **It comes from the server, not its host:** a VM can run a different edition from its Hyper-V host (Standard guests on a Datacenter host, for example).
- **No edition reported:** the entry stays without one, as now.
- **Matching is unchanged:** edition makes no difference to Windows exact matching, which goes by release and build.
- **Existing entries:** an entry already in the list (mpwxautomate's) gains the edition at the server's next read. If it's already in the Software register without an edition, the suggestion points out the edition, and a person decides; nothing in the register changes on its own.

## Notes (technical)
- `core/discovery/os_names.from_reported(name, version)` gives the key and name; the agent path in `core/server_agent/inventory.py` (`software_from`) builds the OS entry from it. Carry the edition, as `from_reported` already does for some names (see the "Windows with SQL Server Standard" edition test in `tests/test_os_names.py`), into the discovered software's edition field. Check how cloud discovery records the Windows edition and do the same.
- Datacenter: Azure Edition is its own edition, not Datacenter.

**Done when:**
- In CI, "Microsoft Windows Server 2019 Datacenter" gives Windows Server 2019 with edition Datacenter; "… Standard" gives Standard; a name without an edition gives none.
- On staging, mpwxautomate's software list reads Windows Server 2019 · Datacenter after its next read.