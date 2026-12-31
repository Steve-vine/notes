---
id: 01MB5XCAQDDGRKP422PT1402C9
created: 2026-12-31T11:22:20.269735Z
updated: 2026-12-31T11:22:28.678132Z
type: task
title: 'Inventory talks about assets and patches only: "fix" goes from its screens, and a server''s patching lists patches, not vulnerabilities'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2783
sprint: svc4rgm
blocked_by:
- 01MB5VMWFECB1GJNCMBMSYV7Q2
assignee: steve
label:
- improvement
priority: medium
task_status: todo
---
**Steve, 31 Dec 2026 (testing production):** "I've noticed you're using the word 'fix' how are you differenciating a fix from a patch?" Then: "Yes, log the wording change in sprint 147. Inventory should only be about assets and patches, drop fixes as it's ambiguous. Vulnerabilities are covered in it's own section."

## What's wrong
Inventory says "fix" for one vulnerability on a server, and for a whole patch on a device. A reader can't tell which, and the two get added together.

**A patch** is an update someone installs (a Windows KB, a Linux package update, a patch a device's source lists). That's the only thing Inventory's patching should count or list. The rule for what one server patch is, its severity and when it's overdue is COM-2782's: use it everywhere here, never a second one.

## Where (from the code, 31 Dec; check for others)
Changing the word alone would be wrong where the number behind it counts vulnerabilities, so these change what they count too:

- **An asset's Patching tab** (`PatchingTab.tsx`): "Missing security fixes", columns Fix and What fixes it, "N missing fixes", "No security fixes missing". Becomes one row per patch: the patch, its worst severity, whether it covers a known exploit, released, due, machines missing it.
- **An asset's patch level card** (`PatchLevelCard.tsx`): "Missing N security fixes", "Missing fixes", "No fix available yet", "past their fix-by targets".
- **An asset's machines and signals** (`Instances.tsx`, `technologySignals.tsx`): "N security fixes", "Behind: missing N security fixes".
- **Not checked reasons** (`notChecked.ts` and the reasons the server sends): "Its security fixes can't be told yet", "Compass doesn't read security fixes for this operating system".
- **Overview ▸ Patching against targets** (`TargetsPanel.tsx`): "server fix", "Fixed on time", "Average to fix". Servers count patches, so its overdue count equals the Overdue patches tile's. Wording such as "Patched on time" and "Average days to patch".
- **Polaris's Inventory answers**, and any help text or error message.

**Patching against targets' history:** each record (`inventory_fixed_patches.fix`) names its CVE, KB, advisory and package, so past server records can probably be grouped into patches (same machine, same time, same KB or package). Check on real data. If they can't be, mark where the counting changed, as the graph does.

**Nothing is lost:** which vulnerabilities a patch closes stays one click away from the patch.

**Stays as it is:**
- "Fix by" and "fix-by target": the name of the deadline, shared with Vulnerabilities.
- An asset's Vulnerabilities tab, the software entries' Vulnerabilities and Advisories tabs, and the Vulnerabilities column and filter. They show the Vulnerabilities section's own records for that asset. (Assumption, told to Steve: he hasn't asked for them to go.)
- "Fix" in other senses ("Fix the file and…", "Fixed for the life of the connection").
- The Vulnerabilities section.

## Done when
- No Inventory screen uses "fix" for a patch or a vulnerability, except in "fix-by". A test guards it, as `screen-conventions.test.ts` does for other rules.
- A server's Patching tab, its card, the lists and the Overview give the same number of missing patches for it.
- Patching against targets' overdue count equals Overdue patches.
- Polaris answers in the same words and numbers.

After COM-2782, which it builds on. On the chain: API changes. A migration only if past patching records are regrouped.