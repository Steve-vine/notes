---
id: 01MAA3FAM80X4T52TRVRZY4M4H
created: 2026-12-20T16:10:05.832644Z
updated: 2026-12-21T11:52:11.629068Z
type: task
title: 'A new software rule files what it lists straight away by default: "Apply it to these now, as well as to what is newly found" starts ticked, as it does for Resources rules'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2653
sprint: szastez
assignee: steve
label:
- improvement
priority: medium
task_status: active
---
**Independent** (frontend only: no migration, no API change). Asked for by Steve while testing Inventory on production, 20 Dec 2026.

## What's wrong
In the Software rules window (a new rule, or keeping one of Polaris's suggested rules on Discovered ▸ Software), the box **"Apply it to these now, as well as to what is newly found"** starts **unticked**. Saved like that, the rule leaves everything it lists under "Awaiting a decision right now" still waiting. It only acts on software found later, and software already waiting is never "newly found". So keeping a rule appears to do nothing: the software that prompted it stays in the list until someone decides it by hand or presses Apply on the Rules tab.

The Resources rules window (Discovered ▸ Resources) already starts with its box ticked.

## What people see after the fix
- On a new software rule, and on keeping a Polaris suggestion, the box starts **ticked**. Saving files exactly what the window lists (added, matched or discarded) and the rule carries on with what is newly found.
- Someone who wants the rule for the future only can still untick it before saving.
- The box still appears only on a new rule where something waiting matches, as today.
- Nothing else changes. The discard warnings ("Discard software that is out of support?") still ask before anything is discarded, and "Left waiting" items still stay waiting.

## Done when
- [ ] Opening the window for a new software rule that matches waiting software shows the box ticked.
- [ ] Keeping a Polaris suggestion shows the box ticked. Saving it files what it listed, and those items leave Discovered ▸ Software.
- [ ] Unticking it and saving leaves them waiting, as today.
- [ ] A rule that would discard out-of-support or registered software still stops for the warning before anything is filed.

## Notes (technical)
- `app/frontend/src/inventory/SoftwareRules.tsx` line ~562: `useState(false)` → `useState(true)`, as `DiscoveryRules.tsx:302` does. The body sends `apply_now: applyNow` (line ~660). The backend (`api/v1/software_rules.py` ~441) already files what awaits when `apply_now` is set and the rule is on.
- Check that the default only takes effect when the box is shown (`!rule && items.length > 0`): an edit of an existing rule must not start sending `apply_now: true`.
- Polaris's own `inventory_add_software_rule` tool sends `apply_now: False` (`assistant/tools/inventory_software_rules.py` ~436); leave that as it is (the person decides on screen).
- Update the Vitest for the window's default.
