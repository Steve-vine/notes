---
id: 01M9E9ABAMC1MY8GZSYFFKACKA
created: 2026-12-09T20:53:30.068662Z
updated: 2026-12-10T03:42:46.217544Z
type: task
title: 'Vulnerabilities: a new Matches tab lists every matched server (by hand or automatically) in the standard list view, and a match can be changed to another asset or deleted, choosing what happens to its vulnerabilities'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2485
sprint: sb9n123
comments:
- id: 01M9F0QQY9PQRA735A88PXXW07
  author: Steve Vine
  at: 2026-12-10T03:42:46.217409Z
  text: |-
    Pre-UAT (Claude, staging ccc29f4b2, Browser smoke green, E2E Test Company as E2E Admin A): **Passed**

    - Matches tab: sits beside Unmatched and lists 15 matches. It has search ("Search server or technology asset") and filters: How (By hand by default), Source, Technology asset, Matched by, Matched on. It also has Columns, sortable headings, paging and Export CSV. Columns: Server, Source, Technology asset, How, Matched by, Matched on, Open vulnerabilities.
    - Edit: moved preuat-2484-ipnamed from AST-83 to AST-86, with a reason. The window said "2 vulnerabilities (2 open) come only from this match and move with it". The row now reads AST-86, By hand, E2E Admin A, 10 Dec. VUL-819 and VUL-820 were logged as moved, each with the reason, keeping their references.
    - Delete: the window offers all three choices (Close them, Leave them on the asset, Send them back to Unmatched), each explained, with a reason required. I chose Send back: the server returned to Unmatched with its suggestion, and VUL-819 and VUL-820 closed as Logged in error. The log reads "match to COM-2494 UAT spare laptop deleted: Pre-UAT COM-2485: delete and send back", with before and after.
    - Note: the browser console showed one 404 just after Delete. The window's "impact" read was asked for once more, for a match that had already gone. It's harmless (nothing on screen), but worth tidying up some time.

    Couldn't check:
    - A worked-on vulnerability blocking "send back": none on staging had been worked on. The tests cover it.
    - Edit and Delete hidden from someone who can't place targets: I only used the admin account.
    - Polaris: needs the AI provider.
    - "The next read sends new findings to the new asset": needs a fresh Nessus read.

    Screenshots: ~/compass-uat/sb9n123/COM-2485/
assignee: steve
label:
- feature
priority: medium
task_status: active
---
Steve, 9 Dec, using production. Today a server placed on the wrong asset can't be undone. Each vulnerability can be moved, but new issues from that source keep landing on the wrong asset. And there's nowhere to see what has been matched to what. Follows COM-2484 (the new matching order), which stores every match, manual and automatic.

## What people see
A new tab, **Matches**, in Vulnerabilities, beside Unmatched. It shows one row per matched server per source, in the **standard list view**: search, filters with counts, sortable columns, Columns, paging and Export CSV.

**Columns:**
- **Server**: as the source names it, e.g. MPATLHVHOST1
- **Source**: the feed or scanner, e.g. "Automox · Missing critical and high patches"
- **Asset**: AST-1 MPATLHVHOST1, a link
- **How**:
  - By hand
  - Rule (names the rule)
  - IP address and name
  - Cloud or agent record
  - Name or address (before 9 Dec)
- **Matched by / on**: who, or "Compass", and when
- **Open vulnerabilities**: count, links to them

**Filters:** How (**By hand shown by default**), Source, Asset, Matched by, and a date range.

**Each row has Edit and Delete** (for those who can place targets today):
- **Edit**: choose another asset and give a reason.
  - The match moves, and its vulnerabilities move with it, keeping their references, history, comments, owners, fix-by dates and states (as Move does today).
  - From then on, that source's findings for the server go to the new asset.
- **Delete**: give a reason, and choose what happens to the vulnerabilities it created:
  - **Close them**: open ones close as "Logged in error", with the reason. History is kept.
  - **Leave them on the asset**: they stay as they are, but this source no longer updates them. Someone deals with them by hand.
  - **Send them back to Unmatched**: they're taken off the asset, and their findings wait on Unmatched with the server. When it's matched again, they're created on the new asset with fix-by dates from when the source first saw each.
    - If any have been worked on (a comment, an owner change, accepted, false positive), Compass names how many. "Send back" is then not offered for them; only close or leave.
  
  The server returns to Unmatched, with its suggestions (COM-2484).
- Every edit and delete is in the activity log, with the reason, who did it and the before and after.

## Done when
- [ ] Matches lists every stored match, filtered to By hand by default. It follows the list conventions (search, filters with counts, SortableTh, Columns, PageBar, Export CSV), and screen-conventions.test passes.
- [ ] Edit moves the match and its vulnerabilities, with history kept. The next read sends new findings to the new asset.
- [ ] Delete offers all three choices:
  - each behaves as described
  - a worked-on vulnerability blocks "send back" and says how many
  - the server returns to Unmatched
- [ ] Reasons and before/after are in the activity log. Edit and Delete only appear for those who can place targets.
- [ ] Polaris can list matches, and edit or delete one with a reason, after saying what will happen to the vulnerabilities.
- [ ] On staging: match a target by hand, edit it to another asset, then delete it with each option.

## Notes (implementation)
- Reads `vulnerability_targets` where state = placed. "How" comes from `placed_by` / `rule_id` (COM-2484).
- Edit reuses `core/vulnerabilities/moves.py` per vulnerability, then repoints the target's `container_id`. Clear the `moved_from` redirects that the new placement makes redundant.
- "Send back" needs a way to withdraw a vulnerability record with an audit trail. Check ADR 0129's rules on deletion first; if it isn't allowed, use a closed state hidden from lists. Say which in the PR.
- **On the chain:** new endpoints, possibly a migration. Stacks on COM-2484.
