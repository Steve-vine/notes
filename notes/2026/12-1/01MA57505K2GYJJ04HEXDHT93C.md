---
id: 01MA57505K2GYJJ04HEXDHT93C
created: 2026-12-18T18:38:09.587262Z
updated: 2026-12-18T20:05:50.458052Z
type: task
title: 'Discovered ▸ Software: a person can split a product that was wrongly put together from several names ("Not the same")'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2630
sprint: szastez
assignee: steve
label:
- improvement
priority: low
task_status: active
---
Follow-up from COM-2628 (one product under several names, PR #2620). Logged 18 Dec 2026 while building it.

## Why
COM-2628 lists one product once, whatever names it arrived under: a language, a copy's number, spacing and punctuation, a maker's name in front, or a release's year don't make another product. The rules are conservative. Teams classic, DBeaver CE and Enterprise, Notepad++ and 1Password for Safari stay apart. But two different products can still end up together, for example a game "Portal" and "Portal 2.app" on a Mac. COM-2628's "What people see" said a person can split a wrong grouping, as "Not the same" works for devices. That wasn't built, because it needs something stored.

## What people see
- On a product listed under several names, a person who can decide about Discovered software can choose **Not the same**, pick the names that are a different product, and give a reason.
- From then on those names are their own product, in the list, in Polaris's list and for whole-product decisions. The choice is in the activity log and can be undone.
- A decision already made under either name stays as it was.

## Done when
- [ ] A product with two names can be split, and each part shows as its own product.
- [ ] A whole-product decision on one part doesn't take the other.
- [ ] Undoing the split puts them back together.
- [ ] Polaris's list agrees with the screen.

## Notes
- **On the chain:** it needs a table of kept-apart names per company (like devices' Not the same), read where `software_products._by_product` groups by `software_identity.product`, plus an API to split and undo.