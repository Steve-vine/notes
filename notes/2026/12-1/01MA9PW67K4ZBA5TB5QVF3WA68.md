---
id: 01MA9PW67K4ZBA5TB5QVF3WA68
created: 2026-12-20T12:29:55.827226Z
updated: 2026-12-20T15:16:05.973067Z
type: task
title: Opening Polaris's suggested software rules no longer previews every proposal at once, so it can't run the API out of memory
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2650
sprint: szastez
comments:
- id: 01MA9W98049RNN8EE0W3Q8D6BH
  author: Steve Vine
  at: 2026-12-20T14:04:26.500405Z
  text: |-
    Built and merged: PR #2640 (squash 1e787f152), 20 Dec.

    What changed:
    - Discovered ▸ Software ▸ Suggested rules shows each suggestion straight away as Polaris saw it ("As Polaris saw it, while Compass checks it against what's waiting now"). Compass then checks the suggestions one at a time, top to bottom, instead of all at once. Closing the window cancels the checks still to run. COM-2648's discard warnings still appear on each card once its check comes back.
    - A company runs at most two previews at a time. Others wait their turn for up to a minute, then get "Compass is already working out other previews for this company. Try again in a minute." The screen's preview, a saved rule's preview and Polaris's preview tool all count. The limit is per API process, so two pods allow up to four at once for one company.
    - Previews are much faster:
      - Add rules: the preview re-read the whole software register once for every piece it would add, so the cost grew with the register (production's ~28 s). It now reads the register once per preview.
      - Discard rules: COM-2648's warnings were also slow, working out the same names hundreds of thousands of times. They are now worked out once.

    Measured on local data (1,150 devices × 70 apps, 40 servers × 120 apps, 250 register entries), full round trip through the API:
    - Add, publisher Microsoft (400 pieces): 8.9 s → 0.5 s.
    - Discard, publisher Dell (300 pieces): 2.7 s with the warnings (it was 6.4 s with COM-2648's first version).
    - 8 previews sent together: 75–88 s each and a 17 MB peak before; all answered in 3.3–3.7 s, two at a time, 7–8 MB peak after.
    One to watch: the discard warnings still compare every matched piece with every register entry. Fine now, but the next place to look if a very large register slows down.

    Tests: eight previews sent together are all answered, never more than two at once. A third waits, gives back its database connection while waiting, then is turned away in plain words, and another company isn't held up. On screen, eight suggestions are checked in order, one at a time. Software-rule and Polaris rule-tool integration tests (38), the unit suite (6,174), static checks and drift all pass.

    What to check (staging pre-UAT, then production): with 8 or more suggested rules waiting, open Suggested rules. The network tab shows the previews going one after another, and the API's memory stays flat.
- id: 01MAA0CEPN3VK6N2S8VTJETZK3
  author: Steve Vine
  at: 2026-12-20T15:16:05.972903Z
  text: |-
    Pre-UAT on staging (0ebcb9987, 20 Dec ~15:30 UTC), E2E Test Company, as E2E Admin A: **Passed**.
    - Discovered ▸ Software has 15 Polaris suggested rules waiting. On reloading the page I watched the network: 15 software-rule previews were sent strictly one after another, never more than 1 in flight (the done-when allows 2). Each took 40–200 ms and all 15 finished 1.6 s after the page opened.
    - Each card shows its preview, and COM-2648's discard warning appears on the Visual Studio card once its check returns.
    - The staging API pod read 1.6 GiB with 0 restarts since the deploy.
    Still to see on production: open Suggested rules with its 8+ proposals and confirm the API stays up and the previews take seconds, not ~28 s.
    Screenshot: ~/compass-uat/141/COM-2650/
assignee: steve
label:
- bug
priority: high
task_status: review
---
Found on production, 20 Dec 2026 12:24–12:27 UTC (0.54.0). Steve said "Compass just went very slow while I was opening the Vulnerability overview… I think the API restarted."

## What happened
- 12:24:26–12:24:40: the browser sent **8 software-rule previews in 14 seconds**, one for each of the 8 Polaris proposals waiting in Discovered ▸ Software ▸ Suggested rules. Each held a database connection for **~28 s**.
- While they ran, the Vulnerability overview's figures waited 6–15 s each (vulnerability-figures 11.5 s, inventory/figures 14.6 s, actions 13.5 s, checks 9.8 s).
- 12:25:06, 12:25:30, 12:26:50: the API containers were **killed for memory** (exit code 137, no failing liveness probe, no error logged). That was both pods, one of them twice, and it went into back-off. Compass was slow or unavailable for about 2½ minutes.
- Both pods were already at 850–990 MB of their 1 GB limit at rest. The previews took them over.

**Why (technical):** `SuggestSoftwareRules.tsx` `ProposedRule` calls `useSoftwareRulePreview(previewBodyOf(rule), null)` for every card on mount, so N proposals fire N concurrent `POST /inventory/software-rules/preview`. Each preview walks the company's discovered software (thousands of rows, devices included) and holds a session for the whole walk. Nothing limits how many run at once, on the client or the server.

## What people see after the fix
- Opening Suggested rules is quick. Each card shows what Polaris was shown (its count and examples) straight away. The fresh "what it would file now" loads one card at a time (or when the card is opened or kept), never all at once.
- A rule's preview, from this window or the Rules tab, never takes Compass down: the server runs at most a couple of previews at a time per company and queues the rest. An abandoned preview (window closed) is cancelled rather than finished.
- A preview takes seconds, not ~28 s, on production's ~2,000 discovered pieces. If a cheaper query can't get there, cap the examples it fetches and count the rest in the database.

## Done when
- [ ] On staging with ≥ 8 proposals waiting, opening Suggested rules sends at most 2 previews at once (network tab), and the API's memory stays flat (no restart).
- [ ] A preview against production-sized data (staging copy) answers in under 5 s, and its time and memory are measured before and after (in the PR).
- [ ] A test: 8 previews sent together are all answered, never more than the limit running at once.
- [ ] Polaris's own preview tool (`inventory_preview_software_rule`) goes through the same limit.

## Notes
- Production's API is still on 1 GB per pod. COM-2617's proposed production values (2 workers, memory 1.5Gi/3Gi) shipped in a release but haven't been applied: they wait on Steve's OK in devops.application.compass. That would have stopped today's kill too. This task is about the previews, not the sizing.
- **Don't start yet**: log-only session; Steve gives the word to build.