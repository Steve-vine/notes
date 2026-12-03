---
id: 01M8WG2XVCZ0MZ35BZKESF4SM8
created: 2026-12-02T23:05:27.148257Z
updated: 2026-12-03T05:25:27.314518Z
type: task
title: 'Vulnerabilities ▸ Unmatched: tick several targets and place them all on one technology asset, or ignore them all with one reason'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2390
sprint: s5b5ggc
blocked_by:
- 01M8WC701BV3CH5A489FK0996K
comments:
- id: 01M8WQ76MZDJSF65BY7VM21BJY
  author: Steve Vine
  at: 2026-12-03T01:10:07.263548Z
  text: |-
    Merged to main, 3 Dec 01:09 GMT: PR #2396, ee87a199c. No migration. The API gains place, ignore and stop-ignoring for several targets at once.
    What you now see on Vulnerabilities ▸ Unmatched (if you can place or ignore targets):
    - A checkbox on each row. The header checkbox selects every row shown, i.e. the filtered list, never hidden rows.
    - Once anything is ticked, a bar shows "N selected" with Place on Technology asset…, Ignore… and Clear. On the Ignored list it offers Stop ignoring.
    - Place on Technology asset… opens one window naming the first five targets ("and N more") and their findings' total, with the usual searchable asset picker. Every target goes on that asset and its findings follow.
    - Ignore… asks for one required reason and puts them all on Ignored.
    - All or nothing: if one can't be done (e.g. someone just placed it), nothing changes and the window names it, e.g. "chinwag-api is already on a technology asset. Nothing was placed."
    - Afterwards a confirmation gives the counts (e.g. "12 targets placed on Chinwag, 40 findings moved"), the selection clears and the rows leave the list.
    - The selection survives sorting, and clears when Waiting / Ignored, a filter or the company changes.
    - The activity log keeps one line per target, ending e.g. "(one of 12 placed together)".
    - Polaris can preview several targets (how many, which asset, how many findings move), then place or ignore them together. It gives you the findings total before acting.
    Choices made: "Stop ignoring" (the screen's existing wording) acts straight from the bar with a confirmation. Ignoring a target that's already placed now says "X is already on a technology asset", for one target as well.
- id: 01M8X2DAMR6K1KDCSW7DH9CHB9
  author: Steve Vine
  at: 2026-12-03T04:25:42.295763Z
  text: |-
    Pre-UAT: **Failed**. Placing, ignoring and stopping ignoring several targets all work, but no confirmation appears after any of them. Staging 86be8f538, as E2E Admin A, in E2E Test Company, with made-up Nessus hosts preuat-*.e2e.example.

    What works:
    - Filtered to Source Nessus and "preuat-web", the header checkbox reads "Select all 3 shown" and ticks only those three. The bar shows "3 selected" with Place on Technology asset…, Ignore… and Clear. The selection survived sorting by Target.
    - Place on Technology asset… opens "Place 3 targets", names all three, says "Their 4 findings become vulnerabilities on the technology asset…", and has the searchable picker. Placing them on "COM-2390 pre-UAT web estate" moved all three, and their findings (VUL-111, VUL-112) are on that asset. The rows left the list and the selection cleared.
    - Ignore… on the three preuat-db hosts: Ignore stays greyed out until a reason is typed. All three went to Ignored with "COM-2390 pre-UAT: made-up lab hosts" shown.
    - On Ignored, ticking two gives "2 selected" with Stop ignoring and Clear. Stop ignoring brought both back to Waiting, and the third stayed ignored.
    - All or nothing: I ticked preuat-race-01 and -02 and opened the place window. In a second tab I placed race-01 on its own, then pressed Place in the first tab. The window said "preuat-race-01.e2e.example is already on a technology asset. Nothing was placed.", and race-02 stayed on Unmatched.
    - Activity log: one line per target, e.g. "updated vulnerability target preuat-web-01.e2e.example (one of 3 placed together)", "(one of 3 ignored together)", "(one of 2 brought back together)".

    **Defect: no confirmation after a bulk action.**
    - Expected, from "When done": a confirmation saying how many were placed or ignored and how many findings moved, e.g. "3 targets placed on COM-2390 pre-UAT web estate, 4 findings moved".
    - Seen: nothing, for bulk Place, Ignore and Stop ignoring. I watched the page every 50 ms for 6 s after pressing Place. Placing one target from its row menu does show its confirmation ("2 vulnerabilities added to …").
    - Probable cause, from reading the code: the confirmation is shown from the bar after the list has refreshed. By then the placed rows have left the list, the selection is empty and the bar has closed, so the confirmation is never shown.
    - Screenshots: COM-2390-03-after-bulk-place-no-toast.png, -05-after-bulk-ignore-no-toast.png, -07-stop-ignoring.png, -09-after-bulk-place-no-toast.png.

    Also:
    - Stop ignoring acts straight away with no question first, and also shows no confirmation (same cause).
    - Couldn't check: that a role without placing rights sees no checkboxes. E2E Viewer and E2E Analyst can't open Vulnerabilities at all.
    - Couldn't check: Polaris placing or ignoring several at once. My session's Polaris connection still lists the older one-target tools, and Polaris's AI provider isn't available. Steve: ask Polaris to place two targets together.

    Screenshots: ~/compass-uat/sprint-136/COM-2390/
- id: 01M8X5TQMJW3TSWB943Z2XCNKD
  author: Steve Vine
  at: 2026-12-03T05:25:27.314261Z
  text: 'Pre-UAT recheck on 345dc9327: the missing confirmation is fixed by COM-2392 — Passed. Bulk Ignore ("2 targets ignored"), Stop ignoring ("3 targets back on Unmatched") and bulk Place ("N targets placed on <asset>, M vulnerabilities moved", with the added-to or nothing-new line beneath) now each show their confirmation. The window closes and the selection clears. Screenshots: ~/compass-uat/sprint-136/COM-2392/.'
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**On the chain**: it needs bulk place and bulk ignore in the API, since today each is one target at a time (`/vulnerability-targets/{id}/place`, `/ignore`). **Stacked on COM-2383** (text and Source filters), so "filter, then select all shown" works. Use COM-2384's wording ("Technology asset"). Asked for by Steve while testing production, 2 Dec.

## Why
Aikido alone has 203 unmatched targets, e.g. ten `chinwag-v2/…` images that all belong on Chinwag. Placing or ignoring them one row menu at a time is slow. Wildcard rules (COM-2382) handle what's still to come; this handles the backlog in one go, with no rule needed.

## What Steve wants
- **A checkbox on each row**, and a **select-all checkbox** in the header that selects every row shown, i.e. the filtered list, not hidden rows.
- With any selected, a bar shows **"N selected"** and two actions:
  - **Place on Technology asset…**: one window to choose the asset (searchable, as the single placing window), listing the targets it will place (first few, plus "and N more") and their findings' total. Place puts every selected target on that asset, and their findings follow, as placing one does today.
  - **Ignore…**: one window asking for a reason (required, as today), listing the targets. Ignore puts them all on Ignored with that reason.
- On **Ignored**, the same checkboxes offer **Un-ignore** for several at once.
- **All or nothing:** if any selected target can't be placed or ignored (e.g. someone else just placed it), nothing changes and the window says which one and why.
- When done:
  - a confirmation says how many were placed or ignored, and how many findings moved;
  - the selection clears;
  - the rows leave the list.
- Selection survives sorting, and clears when the Unmatched / Ignored switch or a filter changes.
- Needs the same right as placing or ignoring one target. Without it, no checkboxes show.
- **Activity log:** one entry per target, as for single actions, each noting it was done as part of a batch of N.
- **Polaris:** its place and ignore tools accept several targets at once and preview them first (how many, which asset, and how many findings move).

## Done when
- In E2E Test Company, filtering Unmatched to one source, selecting all and placing them on one technology asset moves every one and its findings.
- Selecting three and ignoring them with a reason puts all three on Ignored with that reason.
- Un-ignoring two from Ignored brings them back.
- A batch with one target already placed by someone else changes nothing and names it.
- Polaris can do the same.