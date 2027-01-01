---
id: 01MB8FY6D14K3J29YMFFMWWM1Y
created: 2027-01-01T11:25:08.89701Z
updated: 2027-01-01T20:04:48.920562Z
type: task
title: 'Products ▸ Versions to read: leave out a version when the same machine already reports a readable one for that product'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2808
sprint: svc4rgm
comments:
- id: 01MB8X4CYF2B7MFQ92JMC21S6H
  author: Steve Vine
  at: 2027-01-01T15:15:43.695663Z
  text: |-
    Built and merged (PR #2781), for staging with the rest of sprint 147.

    What changed: a version nobody can read isn't listed in Versions to read where the same machine already gives a readable version of the same copy: from another source, under the same title, or where a machine only ever holds one copy of the product. Advisories' ranges are listed as before.

    One thing to know: where a single source lists two different titles of one product (Python 3.9 beside Python 3.12), Compass takes them as two copies, so an unreadable one of the two is still listed.

    Checked: 6 new tests for which machines are left out and which stay; version rules, map and decommissioned tests; full test suite green.
- id: 01MB9DNQMRT270S7G6W3DJE3E6
  author: Steve Vine
  at: 2027-01-01T20:04:48.920384Z
  text: 'Pre-UAT on staging (1 Jan): Couldn''t check: Versions to read is empty on staging. Covered by tests. The list on production should be shorter after the upgrade.'
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**Steve, 1 Jan 2027 (testing production on v0.73.0):** going through Discovered ▸ Products ▸ Versions to read, shown the suggestion below: "Yes, make the Python changes and log the task".

## What's wrong
Versions to read lists versions nobody needs to read, because the same machine already gives a readable version of the same product:
- **Visual Studio Code:** 34 laptops report an installer number (1.0.151.1). All 34 also report the real version (1.151.1).
- **Windows Server:** the directory gives only the build for MPAZSQLTest4 and MPAZSQLVM4, but Azure gives their full version.

## Fix
1. A machine counts towards a product's unreadable versions only when none of its versions of that product, from any source, can be read.
2. An item with no machines left isn't listed or counted. One with some left shows only those machines' versions and number.
3. Advisories whose range can't be read are listed as now.
4. The product's own window still shows every version each source gave, with "can't compare" and why.
5. It follows for every product by rule: nothing names Visual Studio Code or Windows Server.

Look at: a machine with two real copies of one product, one readable and one not (Python is often installed twice). Its unreadable copy would no longer be listed. Keep it listed if the two can be told apart from one copy reported twice; otherwise say so on this task before building.

## Done when
- On production, Visual Studio Code is no longer listed, and Windows Server lists 7 servers, not 9 (fewer once the retired ones are decommissioned).
- Vulnerability findings don't change: this is only about what's listed as needing work.

Do before or with COM-2807, which counts this list. Independent: no migration or API change expected. Not started: waiting for Steve.