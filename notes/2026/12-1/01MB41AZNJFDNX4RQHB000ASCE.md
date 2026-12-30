---
id: 01MB41AZNJFDNX4RQHB000ASCE
created: 2026-12-30T17:53:01.618221Z
updated: 2026-12-30T17:53:24.169653Z
type: task
title: 'Claude''s follow-ups after Steve''s clean-up: close the 3 decommissioned servers'' findings, fresh inferred preview, recheck unplaced findings'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2769
sprint: s027cqc
assignee: steve
label:
- follow_up
priority: medium
task_status: todo
---
## Why

Some of the Inventory and Vulnerabilities upgrade's tidy-up can only be finished once Steve's clean-up jobs in this sprint are done. Claude does these, on production, through Polaris.

## What to do

1. **Close the 3 decommissioned servers' findings, after COM-2750.** MPWXInjixo (AST-95), MPWXVeeamBR (AST-46) and MPWXVEEAMENT (AST-149) were decommissioned on 26 Dec, but their directory accounts still exist, so VUL-111983, VUL-111984 and VUL-111985 stay open. Once Steve has deleted the accounts and the next directory read no longer sees them, check that the three close. Mark them fixed only if they don't close on their own, saying why.
2. **Run a fresh inferred-findings preview, after COM-2747.** Run the preview read only, as on 26 Dec (1,325 machines; would raise 360,114 Confirmed + 778 known exploited; 298,493 Possible). Run it once Steve has removed the stale laptops, desktops and Macs from Intune and Entra. Post the new figures on COM-2754, with the difference from 26 Dec and the biggest products, so Steve decides on clean numbers. Raising stays Off: only Steve switches it on.
3. **Recheck the findings Compass couldn't place on an asset.** COM-2746 (cloud child resources placed under their parent) is on production. Once the slow pages are fixed (COM-2767), or on a quiet moment, list Vulnerabilities ▸ Unmatched for Moneypenny after the next Azure and AWS reads. Propose asset or ignore rules for what's left. Steve approves any rule before it's saved. (It timed out on 30 Dec 17:45.)

## Done when

- **Item 1:** VUL-111983/4/5 are closed, or a comment says why not.
- **Item 2:** the inferred preview's figures are on COM-2754.
- **Item 3:** the Unmatched list is rechecked, and its remaining entries are either proposed as rules or explained.
- Each step is commented here as it's done.

## Depends on

COM-2750 (item 1), COM-2747 (item 2), COM-2767 for comfort (item 3).