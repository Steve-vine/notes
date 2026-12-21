---
id: 01MAA3FAM80X4T52TRVRZY4M4H
created: 2026-12-20T16:10:05.832644Z
updated: 2026-12-21T12:44:28.125945Z
type: task
title: 'A new software rule files what it lists straight away by default: "Apply it to these now, as well as to what is newly found" starts ticked, as it does for Resources rules'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2653
sprint: szastez
comments:
- id: 01MAC7VWKAT2VQCZMK4427TY66
  author: Steve Vine
  at: 2026-12-21T12:05:20.61843Z
  text: |-
    Built and merged: PR #2644, 21 Dec ~12:00 UTC.

    What changed: in the software rule window (a new rule, or Keep on one of Polaris's suggestions), "Apply it to these now, as well as to what is newly found" now starts ticked, as it does for Resources rules. Saving files what the window lists, and the rule then carries on with newly found software. Untick it to keep the rule for newly found software only.
    - The box still appears only on a new rule where something waiting matches. Editing an existing rule never applies it.
    - A discard of out-of-support software still stops at "Discard anyway" before anything is saved or filed.
    - Polaris's own add-rule tool is unchanged: in chat it saves without applying, and the person applies on screen.

    Tests: the box starts ticked and saving sends "apply now". Unticking it saves without applying. Keeping a Polaris suggestion shows it ticked and applies. The Inventory tests pass.

    What to check (staging pre-UAT, then production): Keep a Polaris suggestion that matches waiting software. The box is ticked, and after saving those items leave "Awaiting a decision".
- id: 01MACA3H2XRAF1DYGK9BDJH8W4
  author: Steve Vine
  at: 2026-12-21T12:44:28.125738Z
  text: |-
    Pre-UAT on staging (2372400fa, 21 Dec ~12:50 UTC), E2E Test Company, as E2E Admin A: **Passed**.
    - Discovered ▸ Software ▸ Rules Polaris suggests ▸ "Splashtop updater" ▸ Keep: once the list ("1 piece of software matches") appears, "Apply it to these now, as well as to what is newly found" is ticked.
    - Save rule: the window closes. Awaiting a decision went from 46 to 45, Discarded from 0 to 1 ("Splashtop Software Updater 1 … Rule: Splashtop updater, 21 Dec 2026") and Rules from 1 to 2. Keeping the rule filed what it listed.
    - "Visual Studio components" (which discards out-of-support software): Keep shows the box ticked, but Save rule still stops at "Discard software that is out of support?" with Back / Discard anyway. I went Back and Cancelled, and nothing was saved (Rules stayed 2, Awaiting 45).
    - Unticking it and saving leaves the items waiting: covered by the new test. Not repeated on staging, so as not to leave another rule in E2E.
    Left in E2E: the saved "Splashtop updater" rule and its one discarded piece.
    Screenshots: ~/compass-uat/141/COM-2653/
assignee: steve
label:
- improvement
priority: medium
task_status: review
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
