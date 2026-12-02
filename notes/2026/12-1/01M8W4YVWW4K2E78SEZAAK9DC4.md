---
id: 01M8W4YVWW4K2E78SEZAAK9DC4
created: 2026-12-02T19:50:59.740637Z
updated: 2026-12-02T19:51:01.853812Z
type: task
title: 'A long name that wraps in a table is centred instead of left-aligned (e.g. Discovered ▸ Software ▸ Discarded): names that open a detail are buttons, and buttons centre their text'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2369
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: low
task_status: backlog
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