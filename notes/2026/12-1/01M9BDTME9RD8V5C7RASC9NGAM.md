---
id: 01M9BDTME9RD8V5C7RASC9NGAM
created: 2026-12-08T18:14:34.69796Z
updated: 2026-12-08T19:25:48.796123Z
type: task
title: 'A check''s CSV export says "Excepted: no" for an item a rule excepts — show rule exceptions in the export (and fix "members''s" in the rule preview)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2474
sprint: sb9n123
comments:
- id: 01M9BHX19FCDZ4TVEXJW5FS74Z
  author: Steve Vine
  at: 2026-12-08T19:25:47.695612Z
  text: |-
    Merged to main in PR #2468 (8 Dec, 19:01) and deployed to staging a13998b02. The Browser smoke passed.

    What changed:
    - A check's Export CSV now reads **Excepted: yes** for an item an exception rule excepts, as the check itself counts it.
    - A new **Excepted by rule** column names the rules. Exception reason and Review by are still those of the item's own exception.
    - The rule preview's warning reads "…more than a fifth of the items on <check> (n of m)", with no more "members's".

    Pre-UAT, staging a13998b02, E2E Test Company, as E2E Admin A: **Passed**.
    - I added a rule "Name starts with billing" on No dormant accounts (CHB-4). It excepted 3.
    - Export CSV listed Billing Storage, Billing Storage Test and BillingVN as Excepted = yes, with "Pre-UAT COM-2474 check" under Excepted by rule. Every other row read no, with that column empty.
    - I deleted the rule, and the check is back to 181 failing.
    - The warning wording is covered by the updated test (no E2E check needed a fresh preview).
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Found in Claude's pre-UAT of COM-2472 on staging, 8 Dec (E2E Test Company, CHB-4 · No dormant accounts).

## What's wrong
- **Export CSV** on a built-in check has the columns Excepted, Exception reason, Review by and Working note (COM-2471). These are filled only from an item's own exception. An item excepted only by an exception rule (COM-2472) exports as **Excepted: no** with empty reason and date. The check itself counts that item as excepted, so the export disagrees with the screen and with the filed evidence. In the test, a rule "Name starts with billing" excepted Billing Storage, BillingVN and Billing Storage Test. The first two exported as "no".
- **Rule preview wording**: the over-a-fifth warning appends 's to the check's name, which reads badly when the name ends in s: "more than a fifth of Administrators hold only allowed members's items".

## What it should do
- Excepted reads **yes** when the item is excepted by hand **or** by a rule, and **lapsed** only when its own exception has lapsed and no rule excepts it.
- A new column, **Excepted by rule**, after Review by, names every rule that excepts the item, separated by "; ". It's empty when no rule does.
- Exception reason and Review by stay those of the item's own exception.
- The preview warning reads "It would except more than a fifth of the items on <check> (n of m)." This needs no possessive.

## Done when
- [ ] An item excepted only by a rule exports Excepted = yes and names the rule under Excepted by rule. An item excepted both ways shows its own reason and date and names the rule. An item with neither reads no, with the rule column empty. There's a test.
- [ ] The over-a-fifth warning no longer adds 's to a check's name. The test is updated.

Independent of the chain: no migration and no API shape change. The CSV is a file, not a schema.