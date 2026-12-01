---
id: 01M8S2CVZRD5DMWVD6K2DD9Q56
created: 2026-12-01T15:08:29.560583Z
updated: 2026-12-01T15:08:50.884816Z
type: task
title: 'Three pick boxes can flicker between two names for the chosen item without stopping (Inventory Edit access on a group, Move a check to another control, Security Feed Choose product): reproduce, then fix'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2347
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: medium
task_status: backlog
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