---
id: 01MACFAJBEV8FP9054MA8JM8SF
created: 2026-12-21T14:15:41.67826Z
updated: 2026-12-22T10:52:31.020756Z
type: task
title: '[0.2] ADR: evidence, coverage and inference — sources move the needle between detected and inferred, with no code'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2657
sprint: shmmcvn
comments:
- id: 01MACJ3BDNAXYREFQ388K27P1Y
  author: Steve Vine
  at: 2026-12-21T15:04:10.932977Z
  text: 'Drafted as ADR 0203 (Proposed), decisions/0203-evidence-coverage-and-inference.md, in draft PR #2647 (https://github.com/RootCause-IT/compass/pull/2647). It''s docs only, with no auto-merge. It merges only when Steve accepts it, after the six "calls made in drafting" are confirmed or changed: Possible findings have no fix-by and don''t count; manual, pen-test and Compass checks are Detected; coverage expiry shares ADR 0202''s 14 days; approving rules needs the Inventory or Vulnerabilities admin right; Known exploited raises only Exact or Confirmed, on servers and endpoints; "Not tracked" replaces "discard".'
- id: 01MACJQFT913ES74EK4CAWCVNP
  author: Steve Vine
  at: 2026-12-21T15:15:10.793659Z
  text: 'Steve accepted ADR 0203 as written on 21 Dec, including all six drafting calls. Merged to main in #2647 and added to CLAUDE.md''s key ADRs. Task left in To do for Steve to close.'
assignee: steve
label:
- brief
priority: high
task_status: done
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