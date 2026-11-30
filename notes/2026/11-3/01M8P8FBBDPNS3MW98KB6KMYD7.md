---
id: 01M8P8FBBDPNS3MW98KB6KMYD7
created: 2026-11-30T12:56:58.989472Z
updated: 2026-11-30T14:04:03.116289Z
type: task
title: 'A server''s operating system entry keeps its full version and its edition: "Windows Server 2019 · Datacenter 10.0.17763.9487", "Rocky Linux 9.9", not "Windows Server 2019 10.0.17763" or "Rocky Linux release 9.9 (Blue Onyx)"'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2309
sprint: srsrrbg
assignee: steve
label:
- bug
priority: low
task_status: active
---
**Probably on the chain**: discovered software has no edition column today, so keeping one is likely a migration. If a migration is needed, it joins the chain. Follows COM-2205. Steve found the missing edition on 30 Nov; the version problems came from a review of the software lists the same day.

## What's wrong
In each server's software list, the operating system entry loses detail the server itself reports:
- **mpwxautomate** reports "Microsoft Windows Server 2019 Datacenter", build 17763, revision 9487. Its entry reads **"Windows Server 2019", version "10.0.17763"**: no edition and no revision.
- **srv-rig-rocky's** entry has version **"Rocky Linux release 9.9 (Blue Onyx)"**, the whole release line, rather than "9.9".
- **srv-rig-ubuntu's** reads "24.04.5 LTS (Noble Numbat)", which is acceptable, but "24.04.5" is the version.

So the Software register, support dates and licensing views can't tell Datacenter from Standard, and versions don't compare cleanly. The Software register has editions for exactly this ("Windows Server Standard 2019" is not "Windows Server Datacenter 2019").

## What people see after the fix
- **Edition:** the operating system entry carries the edition the server itself reports ("Windows Server 2019 · Datacenter"; likewise Standard, Essentials, Datacenter: Azure Edition, and Server Core installations). It comes from the server, never its host, since a VM can run a different edition from its Hyper-V host.
- **Version:** the full version as the server gives it:
  - Windows: "10.0.17763.9487" (build plus revision);
  - Linux distributions: the release number ("9.9", "24.04.5"), never the release line's words.
- **No edition reported:** none is shown, as now.
- **Matching is unchanged.** Windows exact matching goes by release and build, and Linux by distribution release, as now.
- **Existing entries** pick up the edition and version at the server's next read. If an entry is already in the Software register without an edition, the suggestion points out the edition and a person decides; nothing in the register changes on its own.

## Notes (technical)
- `core/discovery/os_names.from_reported(name, version)` gives the key and name; the agent path in `core/server_agent/inventory.py` (`software_from`) builds the OS entry. `discovered_software` has **no edition column** (checked 30 Nov: name, major_version, version, publisher, software_type, kind, found_by, part, support dates, os_package). Add one, or carry the edition the way cloud discovery does for Windows editions; check first how AWS/Azure record "Windows Server 2019 Datacenter".
- Windows version: build from `os_version.build` plus `.revision`. Linux: `os_version.version` parsed down to the number (Rocky's comes as the whole release line; COM-2244 already reads it for the name).
- "Datacenter: Azure Edition" is its own edition, not Datacenter.

**Done when:**
- In CI:
  - "Microsoft Windows Server 2019 Datacenter" with build 17763 and revision 9487 gives Windows Server 2019, edition Datacenter, version 10.0.17763.9487;
  - "… Standard" gives Standard;
  - "Rocky Linux release 9.9 (Blue Onyx)" gives Rocky Linux 9.9;
  - a name without an edition gives none.
- On staging after the next read: mpwxautomate reads Windows Server 2019 · Datacenter 10.0.17763.9487, and srv-rig-rocky reads Rocky Linux 9.9.