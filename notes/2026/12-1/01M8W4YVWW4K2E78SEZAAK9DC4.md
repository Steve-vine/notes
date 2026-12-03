---
id: 01M8W4YVWW4K2E78SEZAAK9DC4
created: 2026-12-02T19:50:59.740637Z
updated: 2026-12-03T00:21:08.851682Z
type: task
title: 'A long name that wraps in a table is centred instead of left-aligned (e.g. Discovered ▸ Software ▸ Discarded): names that open a detail are buttons, and buttons centre their text'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2369
sprint: s5b5ggc
comments:
- id: 01M8WMDF9BQYA9EPJ3S48EYB8Q
  author: Steve Vine
  at: 2026-12-03T00:21:06.987615Z
  text: |-
    Merged: PR #2389 (e765832f6), 3 Dec 00:20. Screen only, no migration, no API change.

    What people now see
    - A clickable name that opens a modal or detail (Discovered ▸ Software on Awaiting, In Inventory and Discarded; Discovered ▸ Resources; an asset's Seen by card; about 60 places in all) stays left-aligned when it wraps onto two lines, like every other name.
    - One fix covers them all: the theme starts these names at the left edge (right-to-left pages read right). No screen needed changing, and the links look and behave exactly as before (same keyboard and screen-reader behaviour). A place that deliberately centres (the sign-in page's "Forgot your password?") keeps it.
    - Guards: a test fails if the fix is removed, and the screen-conventions test fails on a new clickable name drawn another way that would come back centred. Screen conventions record the rule.
assignee: steve
label:
- bug
priority: low
task_status: review
---
**Independent** (screen only, low, cosmetic). Found by Steve while testing production, 2 Dec.

## What happens now
On Discovered ▸ Software ▸ Discarded, three names sit **centred** in their cell while every other name is left-aligned:
- Microsoft Exchange Web Services Managed API 2.1 15
- Windows Resource Kit Tools - LockoutStatus.exe 1
- Workflow Manager Tools 1.0 for Visual Studio 2

They're the long ones, so they wrap onto two lines. The name is a link that opens the software's detail, drawn as a button, and a browser centres a button's text by default. A one-line name looks fine, so it only shows when a name wraps. The same cell is used on Awaiting and In Inventory, so those are affected too.

**It's app-wide.** About 30 other places draw a clickable name the same way (a link that opens a modal or detail rather than going to a page), with nothing that sets the alignment. Any of them will centre a name long enough to wrap.

## What Steve wants
- A clickable name that wraps stays **left-aligned** (start-aligned), on every screen, not just Discovered ▸ Software. Prefer one fix that covers them all, with a guard so a new one can't come back centred (e.g. a check in the screen-conventions test, COM-1623 style).
- Nothing else about these links changes: same look, same keyboard and screen-reader behaviour.

## Done when
- On Discovered ▸ Software (Awaiting, In Inventory, Discarded), a name that wraps onto two lines is left-aligned like the rest.
- A sample of the other screens with clickable names shows the same with a long name.
- The guard fails on a new centred one.