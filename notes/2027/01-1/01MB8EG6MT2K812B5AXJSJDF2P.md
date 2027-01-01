---
id: 01MB8EG6MT2K812B5AXJSJDF2P
created: 2027-01-01T11:00:01.818002Z
updated: 2027-01-01T20:04:10.836538Z
type: task
title: 'Inventory ▸ Technology assets and Data assets: a Business service column and filter, as on Code and images'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2803
sprint: svc4rgm
comments:
- id: 01MB94SY5ZE5Z503QBSC4MNGS7
  author: Steve Vine
  at: 2027-01-01T17:29:49.503503Z
  text: 'Done (PR #2792, merged). Technology assets and Data assets have a Business service column: each service on its own line, a retired one dimmed. Both lists filter by business service, including "No business service", and Polaris can ask the same. Tested: backend lists and filters, and the Inventory screens. Not yet on staging.'
- id: 01MB9DMJEMBN7AZS53HYKDS29P
  author: Steve Vine
  at: 2027-01-01T20:04:10.836371Z
  text: 'Pre-UAT on staging (E2E Test Company, 1 Jan): Passed: the column and the filter are on Technology assets and the column on Data assets; "none" lists the assets with no service. No test asset has a business service, so check a filled-in column on production.'
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**Steve, 1 Jan 2027 (testing production on v0.73.0):** "Add Business service to Technology assets and also Data assets".

## Today
Code and images lists the services each item supports (COM-2694). Technology assets and data assets can be linked to services in the same ways, but their lists don't show it.

## Fix
1. **Technology assets and Data assets:** a **Business service** column straight after Owner, drawn as on Code and images: "SVC-2 · Live Chat", one per line, each on one line, retired ones dimmed and marked. Nothing linked is an empty cell.
2. Directly linked services only, as on Code and images. One reached through another asset still shows on the asset's own page.
3. A **Business service** filter on both, with each service and "No business service", as Code and images has. (Assumption: the column is most use with it.)
4. Not sortable, as on Code and images. On Technology assets it is shown by default and can be hidden in Columns. Data assets has no Columns picker and doesn't get one here.
5. Polaris's technology and data asset lists give the services too.

One shared cell and one shared read (`ServicesCell`, `inventory_code.services_of`, which needs to take data assets).

## Done when
- An asset linked to two services shows both in its row, and appears under either in the filter.
- "No business service" gives exactly the assets with an empty cell.
- The three tabs look the same, and the lists open as quickly as now (one read per page).

On the chain: an API change, no migration. Not started: waiting for Steve.