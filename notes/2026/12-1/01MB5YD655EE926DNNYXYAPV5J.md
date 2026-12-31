---
id: 01MB5YD655EE926DNNYXYAPV5J
created: 2026-12-31T11:40:16.933988Z
updated: 2026-12-31T11:40:20.061409Z
type: task
title: 'Internet-facing: a public address typed in by a person counts, and "As discovery finds" says what was found'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2784
sprint: svc4rgm
assignee: steve
label:
- bug
priority: medium
task_status: todo
---
**Steve, 31 Dec 2026 (testing production):** "Is the fact that 'Critical, known exploited, internet-facing (2 days)' shows nothing due to the current way it's calculated? Seeing as we know there are known exploits." Then: "AST-177's internet facing setting says 'As discovery finds' - what does that mean?" Then: "Yes, log that task in sprint 147. I'll change the setting manually."

## What's wrong
On production, 11 servers are missing the patch for a critical, known-exploited vulnerability (CVE-2026-105519, IIS), but the 2-day row on Patching against targets is empty, as none of them counts as internet-facing.

AST-177 (`mpwxexchange`) has a public address, 194.73.43.200, labelled Public and entered by a person. Its Internet-facing setting reads "Not known", which counts as not internet-facing, so it gets the 7-day deadline.

1. `core/internet_facing.py` `found` only counts a public address that discovery added (`ContainerIpAddress.discovered.is_(True)`). One typed in is ignored. Discovery can't see an on-premises server's public address, so typing it in is the only way Compass can learn it.
2. The setting (`ContainerModal.tsx`) shows "As discovery finds", which reads as though there is an answer. What was found is only in the small text above.

## Fix
1. An address labelled Public counts as internet-facing whoever added it. Yes or No chosen by a person still wins.
2. Where the answer came from says so: "Yes, from its public address 194.73.43.200", not "from discovery" when a person typed it.
3. The default choice shows its result: "As discovery finds (Not known)", "(Yes)" or "(No)". The wording should still be right when the answer comes from a typed address.
4. The same answer is used everywhere it is read: the asset, its deadlines, Patching against targets, Vulnerabilities and Polaris.

**Before release, list for Steve the production assets whose answer would change**, as their deadline for a critical known exploit drops from 7 days to 2.

## Done when
- An on-premises asset with a typed-in Public address, and nothing chosen, is internet-facing and gets the 2-day deadline. Removing the address, or choosing No, undoes it.
- An internal address, typed or discovered, never makes it internet-facing.
- The setting shows what was found without opening it.

Steve is setting AST-177 to Yes himself. Independent: no migration expected; an API change only if the wording's source needs a new field.