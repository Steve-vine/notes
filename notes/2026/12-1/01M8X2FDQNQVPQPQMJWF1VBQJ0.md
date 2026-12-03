---
id: 01M8X2FDQNQVPQPQMJWF1VBQJ0
created: 2026-12-03T04:26:50.997541Z
updated: 2026-12-03T05:25:25.263935Z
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
- id: 01M8X5TNMF3ZF2KMC4JD23K2BA
  author: Steve Vine
  at: 2026-12-03T05:25:25.263708Z
  text: |-
    Pre-UAT: **Passed** — staging 345dc9327, E2E Test Company, signed in as E2E Admin A, Vulnerabilities ▸ Unmatched.

    1. Bulk Ignore — Passed. Ticked preuat-db-01 and preuat-db-02, Ignore…, gave a reason ("COM-2392 pre-UAT bulk ignore check"), Ignore. The confirmation "2 targets ignored" appeared. The window closed, the selected-targets bar went and nothing stayed ticked. Both appear on Ignored with the reason.
    2. Stop ignoring — Passed. On Ignored, ticked db-01, db-02 and db-03 (three), Stop ignoring. This button acts at once and has no window. The confirmation "3 targets back on Unmatched" appeared (no "went straight onto a technology asset" part, because no rule caught them). The selection cleared and Ignored read "Nothing is ignored."
    3. Bulk Place — Passed.
       a. Ticked db-01, db-02 and db-03, Place on Technology asset… onto "COM-2390 pre-UAT web estate". The confirmation read "3 targets placed on COM-2390 pre-UAT web estate, 2 vulnerabilities moved", with "Nothing new on COM-2390 pre-UAT web estate: all are already in the register" beneath. That asset already had both of these issues from the COM-2390 pass, so the 5 findings joined the 2 existing register entries.
       b. To see the "added to" line, I uploaded a new made-up Nessus file ("COM-2392 pre-UAT scan": preuat-bulk-01 and preuat-bulk-02, two new issues). I ticked both and placed them onto "COM-2384 pre-UAT app server". The confirmation read "2 targets placed on COM-2384 pre-UAT app server, 2 vulnerabilities moved", with "2 vulnerabilities added to COM-2384 pre-UAT app server" beneath.
       After each placement the window closed, the selection cleared and the placed rows left the list.
    4. Window closes and selection clears — Passed after every action.

    Worth a look (not a defect): in 3a, "2 vulnerabilities moved" sits just above "Nothing new … all are already in the register". It's correct, because the findings joined 2 existing entries, but the two lines could read as contradicting each other.

    Screenshots: ~/compass-uat/sprint-136/COM-2392/ (01 ignore, 02 stop ignoring, 03 place onto the web estate, 04 place with new issues), each taken while its confirmation was showing.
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