---
id: 01M8NR0Y9EZ0RWD64YYTWAX59A
created: 2026-11-30T08:09:29.646753Z
updated: 2026-11-30T08:09:48.869526Z
type: task
title: Typing "m" in the menu's Find a page types the letter; M closes the menu only when the cursor isn't in Find a page
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2304
sprint: sx39tkg
assignee: steve
label:
- bug
priority: high
task_status: active
---
**Independent** (screen only). Steve, 30 Nov: the same as COM-2303, in the Compass menu (ADR 0152 §2).

## What's wrong
The menu opens with the cursor in **Find a page**. While that box is empty, M closed the menu, so a search starting with "m" closed it instead of typing.

## What people see
- **In Find a page, every letter types**, M included, whether or not the box is empty.
- **M closes the menu from the groups or the page tiles** (after moving there with the arrows or Tab). **Esc, a click outside or the Compass button** close it from anywhere.
- **M on a page opens the menu**, as now.
- **The number keys 1–8 still open the pinned pages straight after M**, with the cursor in an empty Find a page. No page name starts with a digit, so they never get in the way of a search. Once Find a page has text they type, as now.
- ADR 0152 §2 and the IA brief's *Choosing from a list* say so.

**Done when:** on staging, pressing M and typing "monitor" searches without closing the menu, M from a group closes it, and M then 3 still opens the third pinned page.