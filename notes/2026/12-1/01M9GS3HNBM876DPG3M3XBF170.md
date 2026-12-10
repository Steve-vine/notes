---
id: 01M9GS3HNBM876DPG3M3XBF170
created: 2026-12-10T20:07:53.259729Z
updated: 2026-12-10T23:06:44.182687Z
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
- id: 01M9GVJDT2NFZRHYTQZ382XWF8
  author: Steve Vine
  at: 2026-12-10T20:50:57.986676Z
  text: |-
    PR #2517 opened (10 Dec ~21:15 GMT), auto-merge on. It's on the chain: one migration and two new actions.
    - Devices now lists desktops, laptops, phones and tablets only. A server is left out of the list, the tab count, the Kind "All" figure, the fleet figures, Same device?, the Merge picker and the device checks. The Servers view is gone.
    - A server goes to Inventory ▸ Discovered as a "Server in Entra ID":
      - Cloud when joined to Entra ID alone, On-premises otherwise.
      - Proposed as its own technology asset, with Attach to AST-n suggested by name, alias or serial number.
    - What makes one a server:
      - its operating system says so;
      - a person clicked "This is a server…" in its window (recorded, and Polaris can undo it);
      - or its name fits, or it's linked to, an asset recorded as a server (another source sees it as one, or a server operating system is installed).
      - Never the build number.
    - On production: AST-171 (Windows Server Datacenter 2019 installed) moves by itself. Assets 177/46/58 move once each is recorded as a server, or once someone clicks "This is a server…" on the device. AST-58 (MPWXNet2) has only Windows 11 Pro recorded.
    - A device already linked to an asset is attached to it as it arrives. Seen by shows "Entra ID · last signed in <date>".
    - Worth knowing: the device-group counts under Devices from the directory still include servers, because they belong to the company. A group holding only servers can read "1 device" beside an empty Devices list. That's expected, not a fault.
    Checks: ruff, mypy, unit 5,574 passed, related integration suites 277 + 10 new passed, tsc/eslint/prettier, vitest passed. ADRs 0195 and 0099 amended. Staging and pre-UAT follow once #2516 and #2517 are both merged.
- id: 01M9H3AZ5GFRY4G5J7N8RYTTQD
  author: Steve Vine
  at: 2026-12-10T23:06:42.22465Z
  text: |-
    Pre-UAT: PASSED on staging a3c04fba3 (Browser smoke green, run 48666389624), E2E Test Company, 10 Dec ~23:00 GMT. Screenshots are in ~/compass-uat/sb9n123/COM-2524/.
    - Done when 2: Inventory ▸ Devices' Kind filter is Workstations / Mobile / Other / All, with no Servers view.
    - Done when 1 and 3, through "This is a server…" (C):
      - MPWXSCRIPT's window has "This is a server…". The confirm explains it leaves Devices for Discovered.
      - After confirming, the toast reads "Marked as a server: it is in Discovered now". Devices went 1,567 → 1,566, and Discovered went 2 → 3.
      - In Discovered it's a "Server in Entra ID", found in Entra ID, proposed as its own technology asset. It shows Registered with Entra ID, OS version 10.0.17763.0, "Why it's a server: Marked as a server on Inventory ▸ Devices", and last signed in 2026-12-01.
      - Add to Inventory pre-fills Hosting On-premises. It became AST-87 MPWXSCRIPT, a System.
    - Done when 4: AST-87's Seen by reads "Entra ID · MPWXSCRIPT · last signed in 2026-12-01".
    - Done when 6:
      - Polaris's inventory_list_entra_devices no longer lists MPWXSCRIPT.
      - inventory_list_discovered shows it as "Server in Entra ID", attached to AST-87.
    - Sprint 140's E2E-LT-09 pair is unchanged: three rows, one Same device? on each live row.
    Couldn't check on E2E:
    - Cloud hosting for an Entra-only server (E2E has none).
    - Attach suggested by name: E2E has no asset named like these servers.
    - A server moved by name match (A), and a link carried over (Done when 5).
    All three are covered by integration tests. On production, AST-171 should move by itself; check it's offered with Attach to AST-171.
    Small note: Seen by shows the sign-in date as 2026-12-01 rather than "1 Dec 2026". It's cosmetic, and I'll fix it forward if you'd like.
assignee: steve
label:
- improvement
priority: medium
task_status: review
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