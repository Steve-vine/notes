---
id: 01MB8G7TEK6DZDXJHZ9EZFFPTM
created: 2027-01-01T11:30:24.33959Z
updated: 2027-01-01T11:30:33.653469Z
type: task
title: 'Products still count the software on decommissioned servers: leave it out of product counts, machine lists and Versions to read'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2809
sprint: svc4rgm
comments:
- id: 01MB8G83HN5KAHS482H39DE12K
  author: Steve Vine
  at: 2027-01-01T11:30:33.653327Z
  text: 'Only these three servers were checked. If others among Windows Server''s 48 are decommissioned too, the number drops below 45; check against the register when building. Cause: _live() in core/discovery/software_view.py, which core/software_map/installed.py uses, filters deleted assets and gone resources but not Container.status == decommissioned. Other callers of _live are affected by a change there, so check each.'
assignee: steve
label:
- bug
priority: medium
task_status: backlog
---
**Steve, 1 Jan 2027 (testing production on v0.73.0):** told that three servers on Products ▸ Versions to read look retired: "MPWXInjixo, MPWXVeeamBR and MPWXVEEAMENT are already decomissioned in Compass."

## What's wrong
AST-95 MPWXInjixo, AST-46 MPWXVeeamBR and AST-149 MPWXVEEAMENT all read Decommissioned. Their software is still counted in Discovered ▸ Products: they make up 3 of the 9 servers under Windows Server in Versions to read, and are 3 of the product's 48 machines. Their accounts are still in the directory (disabled), so discovery still sees them.

Elsewhere a decommissioned asset is already treated as history (the Security Feed's matching, Inventory's figures, findings). The software map's list of what's installed doesn't check for it.

## Fix
1. A decommissioned technology asset's software isn't counted in Products: not in To map, Versions to read, a product's machines, or the number of machines beside it.
2. A product installed only on decommissioned assets is no longer listed as installed. Its rules and catalogue decision stay.
3. Reopening the asset brings its software back.
4. The asset's own Software tab still shows what was on it.
5. Check everything else that reads the same list (the catalogue, coverage, inferred vulnerabilities, a product's support) and say on this task what changes. No open vulnerability should depend on a decommissioned asset.

## Done when
- On production, Windows Server's machines go from 48 to 45, and none of the three is in Versions to read. With COM-2808 as well, 4 servers are left there: MPWXBackupGW, MPWXCSYNC01, MPWXWEB03 and MPAZUSMC.
- Decommissioning a test server takes it out of Products, and reopening it puts it back.

Before or with COM-2807 and COM-2808. Independent: no migration or API change expected. Not started: waiting for Steve.