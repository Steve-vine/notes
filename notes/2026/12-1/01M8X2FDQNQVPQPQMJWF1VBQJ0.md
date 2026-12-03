---
id: 01M8X2FDQNQVPQPQMJWF1VBQJ0
created: 2026-12-03T04:26:50.997541Z
updated: 2026-12-03T04:45:26.068156Z
type: task
title: 'Vulnerabilities ▸ Unmatched: placing, ignoring or un-ignoring several targets at once shows its confirmation (fix-forward for COM-2390)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2392
sprint: s5b5ggc
comments:
- id: 01M8X3HDZFE4MJ0KPEASXXVP2F
  author: Steve Vine
  at: 2026-12-03T04:45:25.358888Z
  text: |-
    Merged to main, 3 Dec 04:44 GMT: PR #2402, 345dc9327. Screen only, with no migration or API change.
    Cause: the bulk confirmations existed, but they were tied to the selected-targets bar. The list refreshed first, the placed rows left it, the bar closed, and its messages were dropped. They now fire as soon as the action succeeds, before the refresh.
    What you now see:
    - Bulk Place: "3 targets placed on <asset>, 4 vulnerabilities moved" (correct singular and plural), with the usual "N vulnerabilities added to …" line beneath.
    - Bulk Ignore: "3 targets ignored".
    - Stop ignoring: "2 targets back on Unmatched", plus "; 1 went straight onto a technology asset" if a rule placed some at once.
    - The window closes and the selection clears on success. A refusal keeps the window open with the target that stopped it, and nothing changes.
    Worth checking:
    - "Vulnerabilities moved" counts register entries, matching the line beneath, rather than raw findings.
    - Ignore no longer adds ", N findings kept out of the register".
    - A test now removes the rows from the refreshed list. The old code fails it; the fix passes.
assignee: steve
label:
- bug
priority: medium
task_status: review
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