---
id: 01MB8T670ZYY88FDYMNXEET9V1
created: 2027-01-01T14:24:17.439098Z
updated: 2027-01-01T14:24:20.835428Z
type: task
title: 'Discovered ▸ Products: products with nothing installed can''t be found or opened'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2827
sprint: svc4rgm
assignee: steve
label:
- improvement
priority: low
task_status: backlog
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