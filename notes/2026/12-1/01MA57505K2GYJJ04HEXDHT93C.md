---
id: 01MA57505K2GYJJ04HEXDHT93C
created: 2026-12-18T18:38:09.587262Z
updated: 2026-12-18T21:32:41.658002Z
type: task
title: 'Discovered ▸ Software: a person can split a product that was wrongly put together from several names ("Not the same")'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2630
sprint: szastez
comments:
- id: 01MA5FKA39Z08AP86M3EYH267S
  author: Steve Vine
  at: 2026-12-18T21:05:47.113711Z
  text: |-
    Done: merged to main in PR #2622 (18 Dec, 21:05). It isn't on staging yet; I'm deploying it next.

    What changes for people:
    - **Splitting.** In Discovered ▸ Software, a product listed under several names has **Not the same…** under its "Listed as:" names, for anyone who can decide about Discovered software.
      - You tick the names that are a different product and give a reason.
      - It won't accept no names ticked, every name ticked ("Leave at least one name with the product.") or no reason.
    - **After a split,** those names are their own product in the list, its counts and filters, the Actions count, Polaris's list and whole-product decisions.
      - The new product goes by the name it was listed under ("Portal 2", not the "Portal" both copies were tidied to).
      - It shows "Kept apart from Portal · Undo" and the reason.
    - **Decisions.** Anything already decided under either name stays as it was. A whole-product decision on one part doesn't take the other.
    - **Undo** asks you to confirm and lists the names, then puts them back as one product. If someone had set a whole-product rule just for the split part, Undo ends it, so it can't start filing the other names' versions. What it already filed stays.
    - **A split-off product with several names can be split again.**
    - **Both actions are in the activity log,** with the reason, and say "via Polaris" where Polaris did it.
    - **Polaris** can keep names apart and put them back, its list says what each product is kept apart from, and it finds a split product by its name.

    Worth knowing:
    - Inventory now has 127 of the 128 tools a Copilot agent can hold (ADR 0144). The next Inventory tool will need the area split or a tool retired.
    - A split is kept per name as the source listed it, so "Portal.app" and "Portal 2.app" can be told apart even though both tidy to "Portal".

    ADR 0197 is amended (Not the same product).

    Checked: lint, types, a single migration head, the unit suite (6,121 passed), 299 integration tests (split, decide, rules retrying, the register entry following, undo, splitting again, another company kept separate, Polaris agreeing with the screen, the migration), and the Inventory frontend tests (441) plus the screen-conventions test. CI went green.
- id: 01MA5H4JSS98CRBMFCVR2T33R7
  author: Steve Vine
  at: 2026-12-18T21:32:41.657821Z
  text: |-
    Pre-UAT on staging (86f310126, deployed 21:10; smoke check and Browser smoke green), E2E Test Company, as E2E Admin A: **Couldn't check** the split itself. Nothing is broken.

    What I saw:
    - Discovered ▸ Software ▸ Awaiting a decision loads normally: 46 products, 49 versions, 4 found only on devices hidden. Polaris's list says the same: 50 awaiting, 4 of them only on devices. ✓
    - No product in E2E is listed under more than one name. Polaris's list has no product with several names, and the screen shows no "Listed as:" with more than one line. So the **Not the same…** link correctly doesn't appear, and there was nothing to split, decide on one part, or undo. E2E's fake devices report each product under one name only; the COM-2628 check found the same.

    The split, a whole-product decision on one part, undo, splitting again and Polaris agreeing with the screen are covered by the PR's integration tests (299 passed).

    Steve, on production after release (and after the next Devices feed run, so COM-2628's grouping has tidied names):
    1. Open Discovered ▸ Software ▸ Found in: Devices only, and pick a product with several "Listed as:" names, e.g. Microsoft 365 Apps for enterprise.
    2. Choose **Not the same…**, tick one name, give a reason. It becomes its own product reading "Kept apart from … · Undo".
    3. Undo puts it back as one product.

    Only split something that really is a different product, or undo it afterwards: the split is a real decision for moneypenny.

    Screenshot: ~/compass-uat/141/COM-2630/
assignee: steve
label:
- improvement
priority: low
task_status: review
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