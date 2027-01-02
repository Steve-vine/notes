---
id: 01MBATECM89SQF38H6DMN79BH6
created: 2027-01-02T09:07:14.184037Z
updated: 2027-01-02T11:41:34.780843Z
type: task
title: 'Inventory ▸ Overview: show the live systems nothing checks for missing patches'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2843
sprint: svc4rgm
comments:
- id: 01MBB0K4HHNG1EKHAKGJ0QGS55
  author: Steve Vine
  at: 2027-01-02T10:54:41.201084Z
  text: |-
    Done in PR #2818, merged to main 2 Jan 2027 (not yet on staging).

    Under the tiles, Inventory ▸ Overview says how much of the estate the servers' patch figures speak for: "Of N live systems, for missing patches: … checked · … not checked yet · … nothing checks", and how many are left out. Each number opens its own list. It doesn't show for Devices alone.

    Every live system is in exactly one of these:
    - Checked: something reads its patches, or a source reports them.
    - Not checked yet: a source is there but can't be judged yet, as before.
    - Nothing checks: no source at all, or only Active Directory or Entra ID knows it.
    - Left out, with the reason: recorded as a vendor appliance, or a cloud service with no server of its own. If Compass does check a server on one, it counts by that server.

    The Patching filter on Technology assets has the same choices, and Polaris gives the same figures. ADR 0205 is amended.

    To take one of the 111 entered by hand out of "nothing checks", record it as a vendor appliance on the asset.
- id: 01MBB3905W3NHBECY18QW5R6XX
  author: Steve Vine
  at: 2027-01-02T11:41:34.780675Z
  text: |-
    Pre-UAT on staging (28e87d0a5), E2E Test Company: **Passed**

    - Inventory ▸ Overview says "Of 43 live systems, for missing patches: 5 checked · 37 nothing checks · 1 vendor appliance left out", and 5 + 37 + 1 = 43.
    - Each opens its own list on Technology assets, of the same size (5, 37, 1).

    Screenshots: ~/compass-uat/svc4rgm/COM-2843/
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Found checking production's Inventory ▸ Overview, 2 Jan 2027 (v0.74.0).

## What's wrong
The Overview says 16 servers have missing patches and 11 aren't checked yet. Another 118 live systems are in neither figure, because nothing checks them:
- 111 entered by hand, with nothing discovered on them.
- 7 known only from Active Directory: MPATLISE01, MPAZUSMC, MPWXBackupGW, MPWXCSYNC01, MPWXISE01, MPWXISE02, MPWXWEB03.

Only 42 systems are checked, so the page reads better than it is.

## To do
1. Beside the servers' missing patches, say how many systems are checked and how many nothing checks. The second number opens the Technology list showing exactly those.
2. Keep "not checked yet" (a source is there but can't be judged yet) apart from "nothing checks it" (no source at all).
3. Polaris gives the same figures.

## Know before
- "Not checked yet" comes from `not_checked` in `core/inventory_figures.py`, which covers cloud servers and those that report their software.
- Some of the 111 may be appliances that take no patches Compass could read. Decide how they are left out: an asset can already be recorded as a vendor appliance.
- The 118 counts assets of kind System with status Live.
- The new count and its list probably need an API change, so plan it on the chain.

## Done when
- Every live system is in exactly one of: checked, not checked yet, nothing checks it, or left out with a reason.
- Each number opens a list of its size.