---
id: 01MA6RGDRXKVB5D9SZYRYH7FGD
created: 2026-12-19T09:01:29.482767Z
updated: 2026-12-19T10:33:31.604902Z
type: task
title: 'Polaris''s suggested rules on Discovered ▸ Software are readable: each rule shows in full, and the set scrolls in its box'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2637
sprint: szastez
assignee: steve
label:
- bug
priority: medium
task_status: active
---
![CleanShot 2026-12-19 at 08.59.51.png](attachments/2026/12/01MA6RGDRXKVB5D9SZYRYH7FGD/CleanShot-2026-12-19-at-08.59.51.png)

## What's wrong
On Inventory ▸ Discovered ▸ Software (Awaiting a decision), "Rules Polaris suggests" shows 15 proposals, but each one is squashed to a sliver about 30px high. Only the top half of the rule's name shows, the Keep and Drop buttons are cut to their top edges, and none of the rule's details are visible: what it matches, what it does, its reason, or what it would file. The "Worth a look" flags below the rules can't be reached either. The set is unreadable and can't be acted on. (Production, v0.52.0 or later, 19 Dec. The proposals were drafted by Polaris for the laptop software clean-up.)

## What people see after the fix
- Each proposed rule shows at its full height: its name, what it matches, what it then does, Polaris's reason, what it would file now, and Keep and Drop buttons that can be clicked.
- When the set is taller than its space (about 40% of the screen), the box scrolls and the rules keep their size. Scrolling to the bottom reaches the last rule and the "Worth a look" flags.
- The software list below still stays where it is, as COM-2456 intended.

## Done when
- With 15 proposals and 5 flags, every rule and flag can be read in full and kept, dropped or dismissed by scrolling the box. Checked on production-sized data, or on staging with a draft of 15 rules.
- With 1 or 2 proposals, the box is only as tall as its content.
- A test covers it: a rule card in a full box keeps its natural height and isn't shrunk.

## Notes
- Cause (technical): in `app/frontend/src/inventory/SuggestSoftwareRules.tsx`, the panel is a `Stack` (a flex column) with `maxHeight: 40vh; overflowY: auto`. The children shrink by default, so when the content is taller than 40vh the flex layout squeezes every card instead of letting the box scroll, and each card clips its own content. The fix is to stop the children shrinking (`flex-shrink: 0` / `style={{ flexShrink: 0 }}` on each card and on the flags Alert), or to put the list inside `ScrollArea.Autosize mah="40vh"` and keep the Stack unconstrained. The same pattern was behind COM-2626 (device window lists clipped).
- While in here, consider letting the person collapse the panel ("Hide suggestions") so it doesn't take 40% of the screen while they work the list. Optional, and not needed to close this task.
- Independent: no migration, no API change.