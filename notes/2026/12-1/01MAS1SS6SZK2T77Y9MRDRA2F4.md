---
id: 01MAS1SS6SZK2T77Y9MRDRA2F4
created: 2026-12-26T11:29:27.7694Z
updated: 2026-12-26T11:29:31.676746Z
type: task
title: A product's wrong Security Feed name can be taken off
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2729
sprint: shmmcvn
assignee: steve
priority: medium
task_status: active
---
Found 26 Dec on Moneypenny production. Moving software into products carried SFT-66's confirmed link (Visual Studio 2010 Tools for Office Runtime → microsoft:outlook) onto the product Microsoft · Visual Studio Tools for Office Runtime. The link was wrong, so the product now reads Outlook's advisories: SFT-66's Security tab lists 73 Outlook and Office advisories (11 known exploited) against the runtime, and inferred findings would raise them on 4 machines once switched on. Setting the entry's link to Not tracked doesn't help, because the product keeps the name, and nothing on screen or in Polaris can take a name off a product: names are only ever added (when the product is made, or when the move carries a link).

**Done when:**
- Someone with the Inventory or Vulnerabilities admin right can change the Security Feed names of the company's copy of a product (add or take off), with a reason kept in the activity log; a shared product's names are changed for this company only.
- Polaris can do the same, and says what it changes before saving.
- After a change, the product's advisories, the Software entry's Security tab and inferred findings follow the new names.
- Tested against real Postgres.

On the chain (API change).