---
id: 01M9QDPM6GQ1FMJ0HA0WC4B315
created: 2026-12-13T10:03:16.560618Z
updated: 2026-12-13T20:36:07.617934Z
type: task
title: 'Device patching: a "No severity" tick box in Inventory ▸ Settings, and Patch status''s hover says when missing patches don''t count because they have no severity'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2544
sprint: sajrxtp
comments:
- id: 01M9RB4SVS46XD3HG65EV1FYVG
  author: Steve Vine
  at: 2026-12-13T18:37:49.817091Z
  text: 'COM-2546 (simpler pills) should be built first. It moves the days off the Patch status pill: it will read Up to date, Patches due or Patches overdue, with the days on hover. So "shows how many days the oldest has been missing" here becomes Patches due or Patches overdue. The "No severity" tick box and the hover''s "with no severity" are unchanged.'
- id: 01M9RG17SYAEMXXFVVQV85THEJ
  author: Steve Vine
  at: 2026-12-13T20:03:15.902614Z
  text: |-
    Built and merged to main (PR #2536). Not on staging yet: it goes with COM-2545.

    What changed
    - Settings ▸ Device patching has a fifth box, No severity. Tick it and patches whose source gives no severity count towards Patch status and "Workstations are patched" (CHB-41), by the same number of days as the rest.
    - Patch status's hover says what it counted and what it left out, so a green laptop with patches missing explains itself: "No critical or high missing", then "3 others with no severity".
    - The check and Polaris use the same words.
    - A new fake laptop, E2E-LT-19, is missing only patches with no severity.

    Tested: the box ticked and not, a laptop missing only unrated patches, and a source that only counts its patches.

    The first run of the automatic checks failed on an unrelated registers test that happened to pick the same random code twice. It passed on a rerun.
- id: 01M9RHXDA16PRM75WE3HWKMA05
  author: Steve Vine
  at: 2026-12-13T20:36:07.617657Z
  text: |-
    Claude's check on staging, 13 Dec, build staging-20261213-2011, E2E Test Company: Passed for what's on staging. The main case couldn't be checked.

    Seen
    - Device patching has a fifth box, No severity, unticked. Critical and High are still ticked, at 14 days.
    - Hovering over Patch status: E2E-LT-11, "No critical or high missing · 1 other". E2E-LT-06, "1 critical or high missing for 30 days, since 13 Nov 2026 · 1 missing in all".
    - CHB-41 ran and says what it counted: "Counts critical or high patches missing for more than 14 days".

    Couldn't check
    - "with no severity" in the hover, and what ticking the box does to a laptop: no laptop on staging is missing a patch without a severity until E2E-LT-19 is loaded. Covered by automated tests.
    - Saving the box: it applies to every company, so I left it alone. Covered by automated tests.

    Screenshots: ~/compass-uat/sajrxtp/COM-2544/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Found by Steve, 13 Dec 2026, testing v0.45.0 on production. MP-00557 reads "Up to date" beside 3 missing patches, and still did after Medium and Low were ticked in Inventory ▸ Settings.

## Today
- A missing patch its source gives no severity never counts, whatever is ticked. The card says so ("A patch its source gives no severity is never counted."), but the pill and its hover don't.
- Automox doesn't score every update. In a sample of Macs, the unscored ones were mostly ordinary app updates: Teams, Postman, Claude, Visual Studio Code.
- With all four severities ticked, 758 production laptops read Up to date. Of the first 200, 197 have missing patches, none with a severity.

## What people see after this
1. **Inventory ▸ Settings ▸ Device patching** has a fifth tick box, **No severity**, after Low. It starts unticked, so nothing changes until someone ticks it. The sentence above goes or is reworded to match.
   - Ticked, those patches count like any other: in Patch status, its filter and sort, and in "Workstations are patched" (CHB-41).
   - It can be the only box ticked. At least one box is still needed.
2. **Hovering over Patch status** says why missing patches don't count:
   - "No critical or high missing · 3 others with no severity"
   - Mixed: "No critical or high missing · 5 others, 3 with no severity"
   - When some count: "1 critical or high missing since 10 Dec 2026 · 3 missing in all, 2 with no severity"
   - With the box ticked, the sentence reads properly: "critical, high or no severity".

**Not part of this:** the Missing patches column stays as it is (Steve, 13 Dec).

## Done when
- [ ] The box saves, starts unticked for everyone, and the activity log records a change to it.
- [ ] Ticked, a device whose only missing patches have no severity shows how many days the oldest has been missing, and CHB-41 judges it the same way. Unticked, it reads Up to date as now.
- [ ] The hover gives the three wordings above, and leaves out "with no severity" when there are none.
- [ ] CHB-41's description and failure wording read properly with the box ticked.
- [ ] Polaris reads and changes the setting, and says the same as the hover.
- [ ] A source that gives only counts, with no list of patches, still answers as it does now, and never claims to know how many have no severity.
- [ ] Amendment to ADR 0195 (a patch with no severity can count, if ticked).
- [ ] Tests for each wording, the box ticked and unticked, and the box ticked alone.
- [ ] Staging: an E2E laptop in Fake Automox whose only missing patches have no severity.

## Notes
- On the chain: an API change (the list of severities, and how many missing patches have none). Probably no migration, as the setting is already a list; check it has no constraint on its values.
- Patches are already kept with severity "none" when the source gives nothing the feed recognises, so no feed change or new approval is needed. "None" and "Unknown" from the source both end up there and can't be told apart.
- Code: `PATCH_SEVERITIES` in `models/inventory_settings.py`, `patch_count` and `severity_words` in `core/inventory_device_rules.py`, `patching` in `core/inventory_device_answers.py`, `core/checks/devices.py`, `assistant/tools/inventory_settings.py`, and on screen `DevicePatchingCard.tsx` and `patchLine` in `devices/AnswerPill.tsx`.
