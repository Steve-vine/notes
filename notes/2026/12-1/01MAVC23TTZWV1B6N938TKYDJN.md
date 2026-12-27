---
id: 01MAVC23TTZWV1B6N938TKYDJN
created: 2026-12-27T09:07:15.418043Z
updated: 2026-12-27T10:41:12.778881Z
type: task
title: A software map rule says when an existing rule wins over it for a title
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2734
sprint: shmmcvn
comments:
- id: 01MAVESCRY0RJGB1S570WD4FPG
  author: Steve Vine
  at: 2026-12-27T09:54:55.389937Z
  text: |-
    PR: https://github.com/RootCause-IT/compass/pull/2723 (on the chain: the preview response gains held / held_titles; no migration, approval time was already stored). Auto-merge is set.
    A rule's preview, and the result of approving it, now list the titles another rule keeps (its SMR, match and product). Between equal rules, the one approved later wins. An exact copy of an approved rule pointing at another product is refused, both when proposed and when approved, naming the rule to withdraw first.
- id: 01MAVHDTF9F1WWJ8P3RN316KMX
  author: Steve Vine
  at: 2026-12-27T10:41:01.929692Z
  text: |-
    Pre-UAT on staging 70b96c2cc (deploy + Browser smoke green), E2E Test Company — **Passed**.
    1. Preview of an exact duplicate of approved SMR-2 ("title is Microsoft Edge", pointed at Edge WebView2): changes nothing, and lists "Microsoft Edge" as held by SMR-2 (title is “Microsoft Edge” → Microsoft · Edge), held_titles 1.
    2. Preview of an overlapping looser rule ("starts Microsoft Ed" → a new product): lists the one title it would move and, separately, "Microsoft Edge" held by SMR-2.
    3. Proposing the exact duplicate is refused: "SMR-2 already has exactly this match (title is “Microsoft Edge”) and files it under Microsoft · Edge, so this rule would never apply. Withdraw SMR-2 first, or narrow this rule…". Nothing was saved.
    Tie-break by approval time is pinned by tests (PR #2723). Not checked by me: the held list on screen in Propose a product / Decide (covered by the new vitest case).
assignee: steve
label: null
priority: high
task_status: review
---
**Found on production, 27 Dec 2026 (Moneypenny, SFT-186/219/226).** SMR-53/54/55/56 and SMR-321 were approved on 26 Dec to file three server titles under their own products. They matched nothing, and neither the preview nor the approval said why. The 26 Dec move had already turned the old "Every version of …" rules for the same titles into exact-title rules pointing at SQL Server and Defender for Endpoint. Two exact rules for the same title rank equally, so the older one wins. Nothing told the person, so the titles kept reading as SQL Server and the Defender agent (SQL Server Extension read as "SQL Server 1.0" on 10 servers). The workaround was SMR-842–844, kept to Windows so they rank first.

**Cause.** `core/software_map/resolve.py` orders rules by `TitleMatch.rank` (op, name length, platform). Ties fall back to the order rules were loaded, which contradicts the module's promise that "the answer never depends on the order rules were added". The preview (`security_feed_preview_mapping`, and the screen's preview) lists only titles whose product changes, so a title held by another rule is invisible.

**What changes**
- **Preview and approval** list, beside what changes, every title the rule matches that another rule keeps: "held by SMR-n (title is “…” → <product>), which ranks the same or higher". Approval still goes ahead, and the result carries the same list.
- **Proposing** a rule whose match is exactly the same as an approved rule's (same op, name, publisher, on and platform), pointing at a different product, is refused. The refusal names the existing rule and says to withdraw it first or narrow the new one.
- **Ties no longer depend on load order.** Between two equally ranked company rules, the most recently approved one wins. Record the reasoning in the module docstring, as an amendment to ADR 0203 §… if one is needed.

**Done when**
- Two exact-title rules for one title, pointing at different products: the second can't be proposed (refused, naming the first). Two rules that overlap without being identical: the later one's preview lists the titles the earlier one keeps.
- A test pins tie-break by approval time.
- On staging, previewing a duplicate of an approved rule shows "held by".
- Check this before building: a rule's identity for the refusal is (op, name folded, publisher folded, on, platform).
- No migration needed if approval time is already stored (check). If the API or tool output changes, the task joins the chain.