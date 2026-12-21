---
id: 01MACFAJBEV8FP9054MA8JM8SF
created: 2026-12-21T14:15:41.67826Z
updated: 2026-12-21T14:19:04.813414Z
type: task
title: '[0.2] ADR: evidence, coverage and inference — sources move the needle between detected and inferred, with no code'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2657
sprint: shmmcvn
assignee: steve
label:
- brief
priority: high
task_status: todo
---
**Route stage 0: decide.** Second ADR of the redesign agreed 21 Dec 2026.

**The decisions to record**
1. **Each feed declares its evidence** as a setting: either "checks machines" (Automox, Defender, Inspector, Nessus) or "lists software" (Intune, Jamf). A detecting source also says **what it covered** on each machine, from its own data: for example, the packages it lists there. That's a general capability of the Collection language, never code that knows a service (ADR 0147 §9).
2. **Coverage per asset and product.** Where a detecting source covered a product on an asset and read it recently, its answer stands. **Inference fills only what nothing covers.** Adding Defender or removing Automox moves the balance with no code.
3. **Every finding states its evidence**, in tiers:
   - **Detected:** a source checked the machine.
   - **Exact:** Version match against vendor data.
   - **Confirmed inferred:** the product, release line and numbering all agree.
   - **Possible:** shown with the reason.

   Only the first three count towards fix-by dates, Overdue and scores.
4. **Inference is decided once per advisory and product**, and remembered. Polaris proposes; a person confirms.
5. **Product identity and a shared version lookup table:**
   - title → product;
   - reported version → standard version, per source;
   - version → release line.

   These are rules, not code, shared across companies, with company additions. When no rule can read a version, the answer is "Can't compare, with the reason", never a guess.
6. **A removed or switched-off source's findings become "No longer assessed", never Fixed**, and inference picks them up. Coverage **expires** when a source hasn't seen an asset for N days.
7. A new state: **Out of support, no fix**.
8. **Accuracy is measured:** a benchmark of real cases, plus an agreement figure where two sources assess the same asset and issue.

**Done when**
An ADR is written and accepted that amends ADRs 0139, 0147, 0148, 0188 and 0199 as needed. It includes how current figures and trends change when Possible stops counting.

Held: no code until Steve says.