---
id: 01MB5XCAQDDGRKP422PT1402C9
created: 2026-12-31T11:22:20.269735Z
updated: 2026-12-31T11:25:46.454625Z
type: task
title: 'Inventory''s wording: "patch", never "fix", on the screens Steve goes through'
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

Then, on its scope: "I'll work through the other screens as we go, for now just focus on what I'm talking about."

## The rule
- **Patch**: an update someone installs (a Windows KB, a Linux package update, a patch a device's source lists). Inventory's patching counts and lists these only.
- **"Fix"** isn't used for a patch or a vulnerability in Inventory. "Fix-by" stays, as the name of the deadline.
- **Vulnerabilities** belong in their own section.
- What one server patch is, its severity and when it's overdue is COM-2782's rule: never a second one. Where a screen's number counts vulnerabilities, changing the word alone would be wrong: it must count patches too.

## Scope
**Only the screens listed here, added as Steve goes through them.** Don't change others under this task.

- (none yet: the Overview's tiles and graph are COM-2778 and COM-2782)

## Done when
- Each screen listed follows the rule, and its patch counts match the Overview's.

After COM-2782, which it builds on.