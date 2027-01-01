---
id: 01MB8T670ZYY88FDYMNXEET9V1
created: 2027-01-01T14:24:17.439098Z
updated: 2027-01-01T20:04:20.922579Z
type: task
title: 'Discovered ▸ Products: products with nothing installed can''t be found or opened'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2827
sprint: svc4rgm
comments:
- id: 01MB8YZ3GN0CYSR59N4JDCKYEE
  author: Steve Vine
  at: 2027-01-01T15:47:47.34917Z
  text: |-
    Built and merged (PR #2783), for staging with the rest of sprint 147.

    Discovered ▸ Products has a switch, "Include products with nothing installed". The count follows it. A search that matches only hidden products says so, with "Show it". The product's window says "Installed on nothing."

    Checked: 48 screen tests, 5 catalogue tests, full suite green.
- id: 01MB9DMW9TY7ZTMQKEFS79ZT98
  author: Steve Vine
  at: 2027-01-01T20:04:20.922397Z
  text: 'Pre-UAT on staging (E2E Test Company, 1 Jan): Passed. The switch takes the list from 18 products to 44; one with nothing installed opens, with its catalogue entry and "Installed on nothing".'
assignee: steve
label:
- improvement
priority: low
task_status: review
---
## What's wrong
Inventory ▸ Discovered ▸ Products lists only products with something installed under them. A product in the map with nothing installed isn't listed or found by search, and nothing says so. Its window can't be opened, so its catalogue entry, support dates and Security Feed names can't be seen or changed on screen.

Seen on production (v0.73.0), 1 January 2027: Microsoft · Visual Studio 2013 (IDE).

## What should happen
- Products keeps showing installed products by default.
- A filter shows the ones with nothing installed too, and they open like any other. The count follows the filter.
- When a search finds nothing installed but does match a product with nothing installed, the empty list says so and offers to show it.

## Done when
- [ ] With the filter on, a product with nothing installed is listed with 0 machines and opens
- [ ] A Software entry can be linked to it and unlinked from it
- [ ] The default list and its count are unchanged
- [ ] A search that only matches hidden products says so

## Notes
Independent: no migration expected. The products list already accepts "every product, not only installed ones" (`installed_only`); the screen never asks for it. Use the standard list's filter.