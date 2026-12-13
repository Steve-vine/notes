---
id: 01M9QDWYBD36J3A15NVYMSMKTK
created: 2026-12-13T10:06:43.565804Z
updated: 2026-12-13T20:36:11.617178Z
type: task
title: 'Inventory ▸ Devices: a "Missing patches" section in the device window, listing each missing patch with its severity and how long it has been missing'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2545
sprint: sajrxtp
comments:
- id: 01M9RB4V01XJEZMZPXSV5R6NFG
  author: Steve Vine
  at: 2026-12-13T18:37:50.977606Z
  text: 'COM-2546 (simpler pills) should be built first. Nothing is discarded any more, so this section always shows the last list, saying when the source last saw the device. Use its words: a patch that counts is due within the limit and overdue past it.'
- id: 01M9RGF2629GNKQ73RGP21VGXD
  author: Steve Vine
  at: 2026-12-13T20:10:48.898455Z
  text: |-
    Built and merged to main (PR #2537). Going to staging now with COM-2543, COM-2544 and COM-2546.

    What changed
    - The device window has a Missing patches section: each patch, its severity and how long it has been missing ("11 days, since 2 Dec 2026"). Worst severity first, then the longest missing. The number is in the heading.
    - A patch that counts says "due", or "overdue" in red. One that doesn't says "doesn't count". This is the same judgement as Patch status and "Workstations are patched" (CHB-41).
    - No missing patches, a source that only counts them, and no source answering are each said in words. An old answer says when its source last saw the device.
    - A patch with no name or no date still shows, saying so.
    - Where two sources list patches, each patch names its source. They aren't merged.
    - Polaris can answer "which patches is MP-00557 missing?".
    - A new fake laptop, E2E-LT-20, has eight missing patches of every kind.

    Worth knowing
    - The date is whatever the source gives. For some that is when it first listed the patch for that laptop, not when the vendor released it.

    Tested: worst first, doesn't count, both sides of the limit, none missing, counts only, two sources, an old answer, and no name or date.
- id: 01M9RHXH71GCKT2RE98TQAWYM2
  author: Steve Vine
  at: 2026-12-13T20:36:11.616971Z
  text: |-
    Claude's check on staging, 13 Dec, build staging-20261213-2011, E2E Test Company: Passed, apart from the items under Couldn't check.

    Seen in the device window
    - E2E-LT-06: one critical patch, "30 days, since 13 Nov 2026 · overdue", in red.
    - E2E-LT-12: one high patch, "3 days, since 10 Dec 2026 · due".
    - E2E-LT-11: "Medium · doesn't count".
    - E2E-LT-01: "No missing patches". E2E-LT-08, which no patching source lists: "No source says", with no number in the heading.
    - E2E-LT-07: "No missing patches · Fake Automox last saw this device 14 Oct 2026, 60 days ago".
    - The number in the heading matches the Missing patches column, and CHB-41 fails only E2E-LT-06.
    - Readable in light and dark. On a phone the table scrolls sideways, as Installed software does, so "overdue" starts off the edge.

    Couldn't check
    - The order of a longer list, and a patch with no severity: they need E2E-LT-20 loaded. Covered by automated tests.
    - Two sources that both list patches, and a source that only counts them: staging has neither. Covered by automated tests.
    - Polaris naming the patches. Covered by automated tests only.

    Screenshots: ~/compass-uat/sajrxtp/COM-2545/
assignee: steve
label:
- feature
priority: medium
task_status: review
---
Agreed with Steve, 13 Dec 2026, testing v0.45.0 on production: MP-00557 is missing 3 patches, and the only way to see which is to open Automox.

## Today
Since COM-2539 Compass keeps each missing patch's name, severity and date, as its patching source gives them. The screen only shows counts: Missing patches, and Patch status with the oldest that counts on hover. Polaris can't name them either.

## What people see after this
A **Missing patches** section in the device window, folding like the others, with the number in its heading:

| Patch | Severity | Missing for |
|---|---|---|
| Google Chrome | Critical | 11 days, since 2 Dec 2026 |
| Microsoft Teams New | No severity · doesn't count | 3 days, since 10 Dec 2026 |

- **Order:** worst severity first, then the longest missing.
- **Which ones count** follows Inventory ▸ Settings ▸ Device patching. One that doesn't count says so quietly. One that counts and is past the limit is red, as Patch status is.
- **None missing:** "No missing patches".
- **The source gives only counts, or no source answers:** say so, such as "Automox doesn't list them" or "No source says". Never an empty list that reads as none missing.
- **Two sources with lists:** each patch names its source, and the two lists aren't merged.
- **An old answer** (COM-2542): say when the source last saw the device. The list still shows once Patch status has been discarded, marked as old.
- Anyone who can open the device's window from Inventory sees it.

## Done when
- [ ] The section shows as above, and its number matches the Missing patches column where one source answers.
- [ ] Which patches count, and the days, come from the same code as Patch status and "Workstations are patched" (CHB-41), so they can't disagree.
- [ ] The list loads when the window opens. It isn't sent with every row of the Devices list.
- [ ] Polaris can answer "which patches is MP-00557 missing?", with the same severities, days and which count.
- [ ] A patch with no name or no date still shows, saying so.
- [ ] Long lists stay usable (the most seen in a sample was 10 on one device).
- [ ] Readable in light and dark, and on a phone.
- [ ] Amendment to ADR 0195 (the device window lists the missing patches).
- [ ] Tests: worst first; doesn't count; past the limit; none missing; counts only; two sources; an old answer; no name or date.
- [ ] Staging: a laptop in Fake Automox with a mix of severities.

## Not part of this
- Version, CVEs and whether a restart is needed. Automox appears to send them, but Compass doesn't keep them, and that would mean changing the production feed and Steve approving it.
- A list of one patch across every device.
- The Missing patches column, which stays as it is.

## Notes
- On the chain: an API change. No migration and no feed change: the list is in `device_sightings.patches` (name, severity, date).
- The date is the one the source gives. For Automox that's when it first listed the patch for that device, not when the vendor released it.
- Goes well after COM-2544 ("No severity" tick box): both use the same rule for what counts.
- Patch names are a service's own text: show them as plain text.
- Code: `core/inventory_device_rules.py` (`patch_count`), `app/frontend/src/access/DeviceDetailModal.tsx` (the one device window), and `assistant/tools/inventory_technology.py`.
