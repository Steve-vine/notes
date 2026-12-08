---
id: 01M9BDTME9RD8V5C7RASC9NGAM
created: 2026-12-08T18:14:34.69796Z
updated: 2026-12-08T18:14:36.279371Z
type: task
title: 'A check''s CSV export says "Excepted: no" for an item a rule excepts — show rule exceptions in the export (and fix "members''s" in the rule preview)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2474
sprint: sb9n123
assignee: steve
label:
- bug
priority: medium
task_status: active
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