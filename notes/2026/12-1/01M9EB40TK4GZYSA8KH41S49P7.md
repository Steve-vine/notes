---
id: 01M9EB40TK4GZYSA8KH41S49P7
created: 2026-12-09T21:24:59.859869Z
updated: 2026-12-10T03:43:29.232478Z
type: task
title: 'Software found on servers: up to three ranked "Match with SFT-n …" suggestions instead of one (none when two tie today), move a match to another register entry with a reason, and an activity line when Compass matches automatically'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2493
sprint: sb9n123
comments:
- id: 01M9ENX3YV2HDGHBVYQC2134ZV
  author: Steve Vine
  at: 2026-12-10T00:33:28.027177Z
  text: 'PR #2490 (stacked on #2489, COM-2492). Waiting software now shows up to three suggestions, most likely first, each with why. Entries that fit equally well are all shown, and another edition is only ever a suggestion. Accept suggestions previews first, then matches each one that has exactly one suggestion. In Inventory: Move to another entry, with a reason kept on both entries, and a How column and filter (By hand / Rule / Compass automatically). The activity log names Compass''s own matches. Polaris gets a ranked list of likely entries and can move a match with a reason. Local checks green: unit suite 5,483, software integration suites, frontend. It merges after the chain ahead of it; then staging and pre-UAT.'
- id: 01M9F0RN90X7X8WF8S22D9V9EA
  author: Steve Vine
  at: 2026-12-10T03:43:16.256229Z
  text: |-
    Pre-UAT (Claude, staging ccc29f4b2, E2E Test Company): **Passed, with one defect fixed forward in COM-2506.**

    - Suggestions: rows on Discovered ▸ Software show up to three ranked "Match with …" suggestions, each saying why.
    - In Inventory: has the How column and a How filter. Earlier matches read "Not recorded"; mine read "By hand · You · 10 Dec 2026".
    - Accept suggestions: I chose SQL Server Management Studio 18 and Microsoft Edge 158. The preview read "1 piece of software onto 1 entry: Microsoft Edge 158 → SFT-18 …" and "Left as they are: 1 piece of software with several". I cancelled.
    - Move to another entry: moved .NET 8 from SFT-32 to SFT-31 with a reason. The row read "Part of SFT-31 .NET 10 · By hand". Both entries' activity has "moved .NET 8 from SFT-32 to SFT-31: <reason>", plus "counted .NET 8 as part of SFT-31". I then moved it back, also with a reason.

    Defect, now **COM-2506**: "the same publisher and a similar name" fires on one shared word, usually "Microsoft" or "Server". Microsoft Edge suggested SQL Server 2016; SSMS, LocalDB, Native Client and OLE DB Driver all suggested Windows Server 2019. Accept would have matched Edge to SQL Server 2016. The fix is in PR #2493.

    Couldn't check: Polaris (needs the AI provider).

    Screenshot: ~/compass-uat/sb9n123/COM-2493/2493-accept-preview.png
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Steve, 9 Dec. This applies the vulnerabilities matching model (COM-2484/2485) to Software. Software already follows most of it:
- a stored match wins
- then an exact automatic match on product, edition and version
- then software rules
- then one suggestion
- with Undo

Three gaps remain:
- When **two register entries fit equally, nothing is suggested**.
- Correcting a match is Undo then match again.
- Compass's automatic matches leave no activity line.

## What people see
**Discovered ▸ Software, awaiting:** up to **three** suggestion buttons, **"Match with SFT-4 Windows Server Standard 2022"**, ranked by:
1. same product and edition
2. same product, other edition
3. same publisher and a similar name

When two fit equally, both are shown. Today neither is. Pressing one matches it, as the single Match does today. Matching works as it does now.

**Accept suggestions:** select rows, then Accept. It matches each row that has exactly one suggestion, after a preview ("14 pieces of software onto 9 entries").

**Move:** on matched software (the In Inventory view), **Move to another entry**, with a reason, in one step. Servers' installations follow to the new entry. Undo stays as it is, and still stops Compass re-matching it automatically.

**Activity log:**
- An automatic match writes a line, e.g. "Compass matched Microsoft SQL Server 2019 Standard to SFT-12: same product, edition and version".
- A rule counting extra software as part of an entry writes a line naming the rule.
- Parts of an entry are audited like the entry.

**In Inventory view:** a **How** column and filter (By hand, Rule, Compass automatically) beside the existing filer, in the standard list view.

## Done when
- [ ] Up to three ranked suggestions, with ties shown, each tested (same edition, other edition, publisher + similar name). Pressing one matches it.
- [ ] Accept suggestions: preview, then match single-suggestion rows.
- [ ] Move with a reason works in one step, installations follow, and Undo is unchanged.
- [ ] Activity lines for automatic matches and rule part-counting. `software_asset_parts` is audited.
- [ ] How column and filter on In Inventory.
- [ ] Polaris's software suggestion tools return the ranked list and can move with a reason.

## Notes (implementation)
- `core/discovery/software_view.py: suggest_entries` (return a ranked list, not one, and drop the tie-means-none rule). `core/discovery/software.py: record / match_known` (add the activity line). `core/discovery/software_filing.py: claim`. `api/v1/discovered_software.py`.
- Add `software_asset_parts` to `_AUDITED_TABLES` (`db/audit.py`).
- **Amends ADR 0114** (suggestions); write it as an amendment.
- **On the chain** (API shape for a list of suggestions and the move). Independent of the vulnerabilities work otherwise.
