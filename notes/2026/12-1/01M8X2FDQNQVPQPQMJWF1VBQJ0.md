---
id: 01M8X2FDQNQVPQPQMJWF1VBQJ0
created: 2026-12-03T04:26:50.997541Z
updated: 2026-12-03T04:26:54.008745Z
type: task
title: 'Vulnerabilities ▸ Unmatched: placing, ignoring or un-ignoring several targets at once shows its confirmation (fix-forward for COM-2390)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2392
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: medium
task_status: active
---
**Fix-forward for COM-2390**, found in Claude's pre-UAT pass on staging 86be8f538 (3 Dec). Independent: screen only, no migration or API change.

## What's wrong
After ticking several targets on Unmatched (or Ignored) and choosing **Place on Technology asset**, **Ignore** or **Stop ignoring**, the action works but **no confirmation appears**. Placing one target from its row menu does show "2 vulnerabilities added to …".
- Likely cause: the selected-targets bar (`UnmatchedBulk.tsx`) shows its message only after the list refreshes. By then the placed rows have left the list, so the selection is empty, the tab closes the bar, and the message is never shown.
- Screenshots: `~/compass-uat/sprint-136/COM-2390/COM-2390-03-after-bulk-place-no-toast.png`, `-05-after-bulk-ignore-no-toast.png`, `-07-stop-ignoring.png`.

## What should happen
- After a bulk Place: "3 targets placed on <asset>, 4 vulnerabilities moved" (the counts the action returns), as a notification that survives the bar closing.
- After a bulk Ignore: "3 targets ignored". After Stop ignoring: "2 targets back on Unmatched".
- The all-or-nothing failure message ("… is already on a technology asset. Nothing was placed.") still shows in the window, as today.

## Done when
In E2E Test Company, bulk Place, Ignore and Stop ignoring each show their confirmation with the right counts. A test covers the confirmation appearing after the rows have left the list.