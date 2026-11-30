---
id: 01M8P8FBBDPNS3MW98KB6KMYD7
created: 2026-11-30T12:56:58.989472Z
updated: 2026-11-30T15:57:40.860235Z
type: task
title: 'A server''s operating system entry keeps its full version and its edition: "Windows Server 2019 · Datacenter 10.0.17763.9487", "Rocky Linux 9.9", not "Windows Server 2019 10.0.17763" or "Rocky Linux release 9.9 (Blue Onyx)"'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2309
sprint: srsrrbg
comments:
- id: 01M8PEAHJM7HQ5FNSEHQPG6F4A
  author: Steve Vine
  at: 2026-11-30T14:39:12.980701Z
  text: |-
    Built: PR #2322, merged to main (goes to staging with the sprint's deploy). It was on the chain: it adds one database change (discovered software can now hold an edition).

    What people see:
    - A server's operating system entry keeps the edition the server itself reports and its full version. mpwxautomate reads Windows Server 2019 · Datacenter 10.0.17763.9487; srv-rig-rocky reads Rocky Linux 9.9; srv-rig-ubuntu's version reads 24.04.5.
    - Editions read: Datacenter, Standard, Essentials, Foundation, and Datacenter: Azure Edition as its own edition. A name that says it's a Server Core installation reads e.g. "Standard, Server Core". A name without an edition shows none, as before. The edition always comes from the server, never from the directory.
    - Where it shows: opening a row in Discovered ▸ Software ("mpwxautomate · Datacenter 10.0.17763.9487"), and the asset's software card. Add to Software starts the form with the edition when every server running it reports the same one. A register entry that's already there without an edition now shows the edition on each server it runs on, so a person can decide. Nothing in the register changes on its own.
    - Matching is unchanged.

    What differed and why:
    - Cloud discovery (AWS, Azure, Google) doesn't keep a Windows Server edition at all. It names the release only, so there was nothing to reuse, and the edition needed its own place to be kept.
    - On a directory server that also reports through the agent, the server's own operating system entry now takes the place of the directory's entry for the same release. Otherwise the directory's entry (version "10.0 (20348)", no edition) would have won.

    What Steve should look at: after the deploy and each server's next read, look at Discovered ▸ Software ▸ Windows Server 2019 → mpwxautomate reads "Datacenter 10.0.17763.9487". Rocky Linux 9 → srv-rig-rocky reads "9.9". Adding Windows Server 2019 to the register starts with Edition "Datacenter".
- id: 01M8PJT73W0M7SNV4N93DZS68S
  author: Steve Vine
  at: 2026-11-30T15:57:40.85997Z
  text: |-
    **Pre-UAT: Passed** (staging 10369550b, 30 Nov ~15:55)

    **Steps:** after the deploy and a fresh read, looked at each reporting server's operating system entry in its software list, and at mpwxautomate's Server agent details.

    **Seen:**
    - **mpwxautomate:** Windows Server · **Datacenter** · **10.0.17763.9487**. The Server agent details agree: Microsoft Windows Server 2019 Datacenter, build 17763.9487.
    - **srv-rig-rocky:** Rocky Linux **9.9** (the "release … (Blue Onyx)" wording has gone).
    - **srv-rig-ubuntu:** Ubuntu **24.04.5**.

    **What to look at:** mpwxautomate's software list, where "Windows Server" should show Datacenter beside its version.
assignee: steve
label:
- bug
priority: low
task_status: review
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