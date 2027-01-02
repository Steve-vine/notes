---
id: 01MBATECM89SQF38H6DMN79BH6
created: 2027-01-02T09:07:14.184037Z
updated: 2027-01-02T09:07:21.732469Z
type: task
title: 'Inventory ▸ Overview: show the live systems nothing checks for missing patches'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2843
sprint: svc4rgm
assignee: steve
label:
- bug
priority: medium
task_status: backlog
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