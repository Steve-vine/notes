---
id: 01MB8GWM2HZNBAFMP709HXFK7P
created: 2027-01-01T11:41:45.937117Z
updated: 2027-01-01T20:04:14.811585Z
type: task
title: 'Products ▸ Versions to read and To map: open the number of machines to see which ones they are'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2811
sprint: svc4rgm
comments:
- id: 01MB8H3MXY393MVVZ1FRYQ56WM
  author: Steve Vine
  at: 2027-01-01T11:45:36.190217Z
  text: Essential Apps Host was mapped on production on 1 Jan 2027 (SMR-855), so it's no longer in To map. Check the To map part with any unmapped title in E2E Test Company instead.
- id: 01MB8YGVKHPPGE8TXKMSH53YK8
  author: Steve Vine
  at: 2027-01-01T15:40:00.49698Z
  text: |-
    Built and merged (PR #2782), for staging with the rest of sprint 147.

    In Discovered ▸ Products, each entry's number of servers and devices now opens the list of them: the machine, the version it gives, which source said so, when it was last seen and who uses it. Where advisories wait on a version, they are named too. Polaris gives the same lists.

    Checked: version rules, map and assistant tests, 47 screen tests; full test suite green.
- id: 01MB9DMPAVD1HVJR8SQDHBFXJM
  author: Steve Vine
  at: 2027-01-01T20:04:14.811386Z
  text: 'Pre-UAT on staging (E2E Test Company, 1 Jan): Passed on To map: osquery''s "2 servers" opens the two, with version, source, last seen and owner. Versions to read is empty on staging, so look at that one on production.'
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**Steve, 1 Jan 2027 (testing production on v0.73.0):** on the Windows Server entry in Discovered ▸ Products ▸ Versions to read: "Another thing that's missing here is what is actually affected, it just says 9 machines with no indication of what to look at."

## What's wrong
**Versions to read** gives a number of machines and a list of versions, but not which machine has which. To map is the same: "1 device", with no name. The names are only found by opening the product under Products and looking through every machine it's on.

## Fix
1. In **Versions to read**, the number in Machines is a link, worded by kind, one per line: "7 servers", "2 devices". It opens a window listing them, as a standard list with search and pages:
   - **Name**, with its reference, linking to the technology asset or the device
   - **Version reported**, as the source gave it
   - **Release**, where the build names one ("Windows Server 2019")
   - **Source**
   - **Last seen**
   - **Owner** for a server, **Primary user** for a device
2. An **advisory** row's window lists the advisories first (CVE, its range as written, why it can't be read, a link to it in the Security Feed), then the machines that have the product, with the version on each.
3. In **To map**, the On column's "1 server" and "3 devices" are links to the same window: name, version, source, last seen.
4. The **Accepted** view (COM-2810) uses the same window. "Accept as not known" lists the same machines to choose from.
5. The number on the row always equals the window's list.
6. Polaris names the machines too when asked about an entry.

## Done when
- Opening Windows Server's number on production names each server with its version, and each name opens that asset.
- Opening Essential Apps Host's "1 device" in To map names the phone.

After COM-2808 and COM-2809, which decide which machines are listed; before or with COM-2810. On the chain: an API change, no migration. Not started: waiting for Steve.