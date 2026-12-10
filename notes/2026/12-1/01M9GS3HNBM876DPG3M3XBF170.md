---
id: 01M9GS3HNBM876DPG3M3XBF170
created: 2026-12-10T20:07:53.259729Z
updated: 2026-12-10T20:21:35.260629Z
type: task
title: Servers in Entra ID are discovered as technology assets, not listed as Devices
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2524
sprint: sb9n123
comments:
- id: 01M9GSEG4Z9XJA6C0Q9CRFQCGH
  author: Steve Vine
  at: 2026-12-10T20:13:52.15977Z
  text: |-
    Before building (10 Dec ~20:20 GMT), production checked read-only: MPWXSCRIPT ("Windows 10.0.17763.0") and mpwxexchange ("Windows 10.0.26100.32370") are both joined as "Microsoft Entra registered" (a workplace registration, usually from someone signing into Office or Teams on the machine). They're not managed and not in Intune. Entra and Intune hold nothing that says "server" apart from the build number, which this task rules out, and the join-type rule (Entra-only → Cloud, hybrid → On-premises) doesn't apply to them.
    Entra-only and hybrid servers that Entra calls "Windows Server…" already reach Discovered today through "Servers from the directory" (ADR 0108), when that's set up for the company.
    Decision asked of Steve, via the Testing session:
    - A (recommended): a Devices entry whose name fits a technology asset recorded as a server is treated as that server. It leaves Devices, shows on the asset as seen by Entra ID with its last sign-in, and keeps its link.
    - B: only what Entra or Intune call a server moves.
    - C: a person marks a device "This is a server".
    Recommended: A, with C as a fallback. No code until decided.
- id: 01M9GSW379XRVKZ1D9R6V75M5W
  author: Steve Vine
  at: 2026-12-10T20:21:17.673383Z
  text: |-
    Steve decided (10 Dec ~20:25): A + C. The four production servers are only "Microsoft Entra registered" (someone signed in to Office or Teams on them), so Entra and Intune never say "server".
    - A: a Devices entry whose name fits a technology asset recorded as a server is treated as that server. It leaves Devices, shows on the asset as "Seen by Entra ID (registered), last sign-in …", and keeps any existing link. If the asset is later marked as not a server, its device comes back to Devices. All four on production move.
    - C: a manual "This is a server" on Devices, once per device, for a server with no asset yet. It then leaves Devices and is offered in Discovered as a server, proposed as its own asset.
    - Devices that Entra or Intune themselves call "Windows Server…" still go to Discovered as in the original Done when.
    Read Done when items 1 and 3 in this light. The assumption that hybrid-joined servers are included stands.
assignee: steve
label:
- improvement
priority: medium
task_status: active
---
**Raised by Steve on production, 10 Dec.** A VM joined straight to Entra ID, with no Active Directory, is a gap. Windows Server can be Entra-only joined on Azure VMs, and the server agent, Active Directory and cloud connections may all miss it. Entra knows it, but Compass puts it on **Inventory ▸ Devices**, which is for desktops and laptops. Steve: it should appear in **technology assets**, not Devices. (Azure Arc reading is **not** wanted: "anything in AD will cover that.")

The same mistake applies to hybrid-joined servers. AD-joined servers that Entra Connect copies up also land on Devices, labelled as client Windows because Server shares build numbers with Windows 10/11. On production, MPWXSCRIPT (Server 2019, build 17763) shows as "Windows 10"; mpwxveeambr (Server 2022, 20348) as "Windows 10"; mpwxexchange (26100) and mpwxnet2 (26300) as "Windows 11". None is linked; each has the right asset suggested by name.

**Done when**
1. **Compass tells a server from a desktop** in Entra's device list using what Entra and Intune say: the operating system name and edition, and Intune's managed-device OS/SKU where read. It never decides from the build number alone, because 17763, 20348 and 26100 are each both a Server and a client build. A device it can't decide stays on Devices, as now.
2. **Servers leave the Devices tab.** Its list, count and fleet figures are desktops and laptops only. Coordinate with sprint 140 (Devices - Fleet view), which owns that screen, and its merge/split.
3. **Every server in Entra arrives in Inventory ▸ Discovered** as its own kind ("Server in Entra ID"), with its name, OS as a person would say it ("Windows Server 2022"), how it's joined, last sign-in, and serial if Intune has one. Following COM-2512 it is proposed as **its own technology asset** (kind System). Hosting is **Cloud** when Entra-only joined (an Azure VM), and **On-premises** when hybrid joined. As with every discovered resource, when it fits an existing asset by name, alias or serial, Discovered offers **Attach to AST-n** first. All four on production above should be offered their existing asset.
   - Assumption, stated so Steve can overrule: hybrid-joined servers come into Discovered too. Moneypenny has **no Active Directory connection** yet, so without this they'd vanish from Compass entirely. Once AD is connected, both readers attach to the same asset.
4. Attached, the asset's **Seen by** lists Entra ID with the server's last sign-in. A server that stops signing in shows as gone the same way other discovered resources do.
5. A device already linked to a technology asset on the Devices tab keeps that link, moved across as the attached discovered resource.
6. Polaris: inventory_list_entra_devices no longer lists servers; inventory_list_discovered shows them under the new kind.
7. ADR: an amendment to ADR 0195 (Devices are desktops and laptops; servers from Entra are discovered as technology assets), and to the discovery sources ADR naming Entra ID as a source of servers.
8. Tests: server vs desktop decided by name/edition (each ambiguous build both ways); a server leaving Devices and arriving in Discovered; Entra-only → Cloud, hybrid → On-premises; Attach suggested by name; an existing Devices link carried over.

**On the chain**: a new discovered kind and changes to the Devices list's API, and may need a migration to carry links over.