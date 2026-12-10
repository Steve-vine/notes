---
id: 01M9GHDF49XMZWV928GA6828NC
created: 2026-12-10T17:53:29.737686Z
updated: 2026-12-10T19:51:08.716592Z
type: task
title: 'Matching lists: a "Suggested match only" toggle shows just the rows Compass has a suggestion for'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2521
sprint: sb9n123
comments:
- id: 01M9GMZ3SNGFNS77MN53AC1RP1
  author: Steve Vine
  at: 2026-12-10T18:55:33.685055Z
  text: 'PR #2514 opened 18:58 GMT, auto-merge on, on the chain (generated types change). It covers the five lists, with the server filtering across every page and the counts following. The switch is kept in the address and the empty list says "Nothing here has a suggested match.". A decommissioned asset is never suggested on Unmatched; the other lists already left those out. Bulk accept acts on what''s shown. Polaris''s five list tools take suggested_only. Tests: 11 backend and 16 frontend new tests. Locally: unit suite 5,551 passed, 127 related integration tests, 146 frontend tests. Staging with COM-2520 ~19:50, pre-UAT ~20:50.'
- id: 01M9GR4WNC6D2GFH3M7873DYKQ
  author: Steve Vine
  at: 2026-12-10T19:51:08.716407Z
  text: 'Merged as PR #2514 (main fcf8086cd, 10 Dec 19:50 GMT). The first CI run failed once on an unrelated SSH action-integration test (tests/test_action_integrations.py, "Channel closed"; 6,756 others passed). The re-run passed. It goes to staging in one push with Devices'' COM-2523 (#2515), about 20:10 GMT, and pre-UAT follows.'
assignee: steve
label:
- improvement
priority: medium
task_status: active
---
**Asked for by Steve on production, 10 Dec.** Moneypenny's Unmatched tab has 1,040 targets, most of them images and repositories with no suggestion. The 27 with a "Match with AST-n" are scattered through it, so working through them means scrolling past hundreds. Steve wants a toggle that shows only the rows with a suggested match, **on every list that does matching**.

The five lists:
1. Vulnerabilities → Unmatched ("Match with AST-n")
2. Inventory → Discovered ("Attach to AST-n")
3. Discovered software (software suggestions)
4. Devices (a suggested technology asset to link). Coordinate with sprint 140 (Devices - Fleet view), which is also changing this screen.
5. Secrets → Discovered (a suggested secret or store entry)

**Done when**
1. Each list has a **"Suggested match only"** switch beside its other filters, off by default. Use the screen's wording, e.g. "Suggested match only" on Unmatched and "Suggested only" elsewhere if that reads better; keep it the same across the five where it can be.
2. On, the list shows only rows with at least one suggestion, **across every page**: the filter is applied by the server, not to the page on screen. The tab's count and the "showing n of m" follow it.
3. The switch is kept in the address like the other filters (COM-792 useQueryState), so a link or a refresh keeps it. It combines with the list's existing filters and search.
4. Rows that have several suggestions count as having one. Rows whose only suggestion is a decommissioned asset don't: a decommissioned asset is never suggested.
5. Bulk "Accept suggestions" (where the list has it), with the switch on, covers exactly what's shown.
6. Polaris: each list tool that has suggestions (vulnerabilities_list_unmatched, inventory_list_discovered, inventory_list_software_suggestions, the Devices list, secrets_list_discovered) takes `suggested_only`, so "show me the ones with a match" works there too.
7. With the switch on and nothing left, the list says so in words ("Nothing here has a suggested match") rather than showing an empty table.
8. Tests: the server-side filter for each list, across pages; the switch persisting in the address; the count following it; Polaris's `suggested_only`.

**On the chain**: adds a query parameter to five list endpoints, so the generated types change.