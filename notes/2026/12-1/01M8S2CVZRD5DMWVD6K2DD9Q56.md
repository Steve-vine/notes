---
id: 01M8S2CVZRD5DMWVD6K2DD9Q56
created: 2026-12-01T15:08:29.560583Z
updated: 2026-12-02T02:19:18.245809Z
type: task
title: 'Three pick boxes can flicker between two names for the chosen item without stopping (Inventory Edit access on a group, Move a check to another control, Security Feed Choose product): reproduce, then fix'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2347
sprint: s5b5ggc
comments:
- id: 01M8T0X6EJZJKYJBYE0P04MTRG
  author: Steve Vine
  at: 2026-12-02T00:01:41.842203Z
  text: |-
    Built and merged: PR #2367 (5a66ec3dd on main). Screen only.

    Reproduced first, box by box:
    - **Inventory Edit access on a group: reproduced on staging**, as E2E Admin A in E2E Test Company. It was worse than a flicker: three searches, then the page gave up and the Access card showed "This part of the page couldn't be shown". A test entry "COM-2347 repro" (group Intune.Devices.Script.RDPEnable) was left on AST-62 so the fix can be checked after deploy. Screenshot: ~/compass-uat/browser/COM-2347-1-edit-access-group-before-fix.png
    - **Move a check to another control: reproduced in a test only.** E2E Test Company has no live collected check, so there was no page to open; in a test whose search answers like the server's, it crashes the same way.
    - **Security Feed Choose product: reproduced on staging** (FortiOS row). The box flipped between "Fortinet · FortiOS" and "… — 74 items", with 12 searches in 4 seconds. Screenshot: ~/compass-uat/browser/COM-2347-3-choose-product-before-fix.png. The "old product's name" part reproduced in a test.

    What people now see:
    - **Edit access on a group** opens with the group named once and stays put. The list shows each group's member count beside its name rather than inside it.
    - **Move to another control** from Polaris's proposed move shows the control as "ref · title", stays still, and is ready to confirm with Polaris's reason. Picking a different control holds, and clearing works.
    - **Choose product** opens with the current product named once and searches once. The item count shows beside each name. A newly chosen product always keeps its own name; the right product was always the one saved.

    How: each box now names an item one way whether it came from a search or the saved record, with counts moved out of the name. Every new test fails on the old code.

    For pre-UAT: Move control needs a collected check with a Polaris proposed move, which E2E Test Company doesn't have.
- id: 01M8T8S5B584X8NT0NT885K3B6
  author: Steve Vine
  at: 2026-12-02T02:19:18.245589Z
  text: |-
    Pre-UAT: **Passed, except** Move a check, which I couldn't check. Staging 958a8994e, as E2E Admin A in E2E Test Company. I counted the page's own calls to the server while each box was open.

    1. **Inventory ▸ AST-62 ▸ Access ▸ Edit on "COM-2347 repro"** (group Intune.Devices.Script.RDPEnable). The dialog opened with the group named once. It made **one** group search and none in the next 10 seconds. The page didn't break; before the fix it showed "This part of the page couldn't be shown". Opening the list shows "Intune.Devices.Script.RDPEnable" with "0 members" beside it, not inside the name. I cancelled without saving.
    2. **Security Feed ▸ Products ▸ FortiOS · 7.4.3 ▸ Change.** It opened with "Fortinet · FortiOS" and made **one** search, then none (before the fix: 12 in 4 seconds). The list shows the item count beside each name ("67 items"). I chose a different product, **Fortinet · Fortimanagercloud**, and no search followed. I then typed "PHP" so it dropped out of the results and moved off the box. It went back to "Fortinet · Fortimanagercloud" (its own name, not FortiOS) and stayed put. I cancelled; the FortiOS row is unchanged.
    3. **Couldn't check: Move a check to another control.** E2E Test Company has no collected check with a move Polaris has proposed. Steve: on a collected check that has a proposed move, open Move to another control. It should show "ref · title" once, stay still, and keep a different control if you pick one.

    Test data left: the "COM-2347 repro" access entry on AST-62 is still there, in case Steve wants to look. Delete it when done.

    Screenshots: ~/compass-uat/sprint-136/COM-2347/ (the before-fix ones are still in ~/compass-uat/browser/)
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Independent** (screen only). Steve, 1 Dec, testing production. Found by the pick-box sweep that followed COM-2345, **from reading the code. None of the three has been seen on screen yet: the first step is to reproduce each one.** If one doesn't reproduce, say so on the task and drop it.

## The pattern
A searchable pick box writes the chosen item's name into its search box. If the screen gives the chosen item one name from the search results and a different name from the saved record, and searching for one name doesn't find the other, the box can keep switching between them. Each switch runs a new search. At best it flickers and keeps calling the server; at worst React gives up and the page goes blank. That's what COM-442 did.

## Where
1. **Inventory ▸ an asset ▸ Access ▸ Edit access on a group entry.** Search results name a group "Name · N members", but the saved entry names it just "Name". The box opens with "Name" as its search, finds the group, switches to "Name · N members", searches for that, finds nothing, falls back to "Name", and so on. The person entry is safe because both use the same name.
2. **Collected check ▸ Move to another control, when Polaris has proposed a control.** The box searches for the proposed control's ref, finds it and shows "ref · title". Then it searches for "ref · title", finds nothing, loses the choice, clears the search, finds the control again, and so on.
3. **Security Feed ▸ Products ▸ Choose product, on software that already has a product.** Results read "Product — N items", which a search never matches. The saved product is named without the count, so the box can switch between the two, slowed only by the quarter-second pause before each search.

## Also in Choose product (certain, from the code)
Choosing a **different** product for software that already had one can show the **old** product's name for the new choice, once the new choice drops out of the search results. The new product is still what gets saved.

## What people should see
Each box opens with the current item named once, stays still, and calls the server only when the person types. In Choose product, a newly chosen product always shows its own name.

## Technical (for the PR)
- `inventory/AccessCard.tsx` `AccessEntryModal`: one label for a group whatever its source. Show the member count as the option's description, not in its label, or seed with the same label.
- `checks/EditCheck.tsx` `MoveControl`: `target` comes from the current search (`exact`). Resolve the proposed control once, by ref, and hold it as the chosen value, not recomputed from results.
- `securityFeed/products/ProductsTab.tsx` `ChooseProduct`: the same label from results and seed (put the item count in a description). Remember the label of each picked option instead of falling back to `row.product_label` for whatever is chosen.
- Add a vitest per box whose search stub returns only exact matches, as the real search does. The current AccessCard test's stub returns the group for any search, so it can't catch this.

**Done when:** each one has been reproduced (or shown not to happen) on staging as E2E Admin A in E2E Test Company; each box opens with the item named and stays still with no repeated searches in the network log; in Choose product a newly chosen product keeps its own name; and the vitests above pass.