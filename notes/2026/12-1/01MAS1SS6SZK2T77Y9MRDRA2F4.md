---
id: 01MAS1SS6SZK2T77Y9MRDRA2F4
created: 2026-12-26T11:29:27.7694Z
updated: 2026-12-27T09:49:03.176185Z
type: task
title: A product's wrong Security Feed name can be taken off
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2729
sprint: shmmcvn
comments:
- id: 01MAS50J5CXJZXNSVWJKVY4XCZ
  author: Steve Vine
  at: 2026-12-26T12:25:35.660694Z
  text: |-
    PR #2718 merged (a095a8e7c). Staging deploy and Browser smoke green, 26 Dec 12:25 GMT.
    Pre-UAT (E2E Test Company, through Polaris on staging): **Passed**.
    - Preview without confirm on Microsoft · Edge WebView2 (Runtime): said now [], will be [microsoft:edge_webview2], added that name, saved nothing.
    - With confirm: saved; the product now reads microsoft:edge_webview2, as the company's own copy. Test Company (read only, not touched) still reads the shared product with no names.
    - Set back to [] with a reason: taken off, product reads none again (E2E left as it was).
    - A bad name ("edge webview2") refused: “isn't a Security Feed name: one is vendor:product”.
    Advisories following the names (an entry's Security tab 4 → 0 → 4) is covered by test_the_tab_follows_a_products_feed_names_com_2729 against real Postgres.
    After release: on Moneypenny, take microsoft:outlook off Microsoft · Visual Studio Tools for Office Runtime (SFT-66's 73 advisories go).
assignee: steve
label: null
priority: medium
task_status: done
---
Found 26 Dec on Moneypenny production. Moving software into products carried SFT-66's confirmed link (Visual Studio 2010 Tools for Office Runtime → microsoft:outlook) onto the product Microsoft · Visual Studio Tools for Office Runtime. The link was wrong, so the product now reads Outlook's advisories: SFT-66's Security tab lists 73 Outlook and Office advisories (11 known exploited) against the runtime, and inferred findings would raise them on 4 machines once switched on. Setting the entry's link to Not tracked doesn't help, because the product keeps the name, and nothing on screen or in Polaris can take a name off a product: names are only ever added (when the product is made, or when the move carries a link).

**Done when:**
- Someone with the Inventory or Vulnerabilities admin right can change the Security Feed names of the company's copy of a product (add or take off), with a reason kept in the activity log; a shared product's names are changed for this company only.
- Polaris can do the same, and says what it changes before saving.
- After a change, the product's advisories, the Software entry's Security tab and inferred findings follow the new names.
- Tested against real Postgres.

On the chain (API change).