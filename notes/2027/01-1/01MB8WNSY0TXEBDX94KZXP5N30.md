---
id: 01MB8WNSY0TXEBDX94KZXP5N30
created: 2027-01-01T15:07:45.472288Z
updated: 2027-01-01T20:04:24.667183Z
type: task
title: 'Vulnerabilities ▸ Overview: remove the endpoints and unmatched notes above the figures'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2833
sprint: svc4rgm
comments:
- id: 01MB9CK6NKYR34MN0DEPXGHG2H
  author: Steve Vine
  at: 2027-01-01T19:45:57.427169Z
  text: |-
    Merged to main (#2801). Not on staging yet.

    The endpoints note and the unmatched findings note are gone from Vulnerabilities ▸ Overview, in every state. No figure changes, and the Possible note stays.
- id: 01MB9DMZYVVA6WC2SH07Q6FBSX
  author: Steve Vine
  at: 2027-01-01T20:04:24.667046Z
  text: 'Pre-UAT on staging (E2E Test Company, 1 Jan): Passed. Neither note shows, with no filter or with Kind set.'
assignee: steve
label:
- improvement
priority: low
task_status: review
---
**Steve, 1 Jan 2027 (testing production on v0.73.0):** "On the vulnerabilities Overview page, remove this text":
- "666 open on endpoints, 548 critical or high. Counted in these figures; choose Systems and company-wide only to leave them out."
- "2,535 findings on 781 targets aren't on a technology asset yet. They aren't counted below until they're placed."

**Independent** (screen only).

## Change
Remove both lines, links included, from `app/frontend/src/vulnerabilities/OverviewTab.tsx`, in every state: that includes the first one's "These figures are endpoints alone." wording when Endpoints only is chosen. Remove what only they used (the target summary read there; `unmatchedLine` if nothing else uses it).

No figure changes. The same information stays in:
- the filter at the top of the page (endpoints, or systems and company-wide);
- the number on the Unmatched tab;
- the Security Dashboard's Open on endpoints and Unmatched findings cards.

The note about Possible vulnerabilities is not part of this request and stays.

## Done when
- Neither line shows, with or without the filter set.
- Tests that looked for them are updated.