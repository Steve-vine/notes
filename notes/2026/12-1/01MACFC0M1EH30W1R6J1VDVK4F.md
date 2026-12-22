---
id: 01MACFC0M1EH30W1R6J1VDVK4F
created: 2026-12-21T14:16:29.057475Z
updated: 2026-12-22T10:54:30.216131Z
type: task
title: '[2.5] Every asset shows its sources as pills: what each provides, when it last saw the asset, and whether it''s current, stale or broken'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2666
sprint: shmmcvn
blocked_by:
- 01MACFAQYNBA0TB2Y1JSV75RXQ
comments:
- id: 01MACJWX6J5NBRRQ5SX49XPT71
  author: Steve Vine
  at: 2026-12-21T15:18:08.338643Z
  text: Track 1 (asset register) — last of the track. Built by the Track 1 builder started 21 Dec.
- id: 01MAD6X8CPRE387P73D58QH8H2
  author: Steve Vine
  at: 2026-12-21T21:07:51.317859Z
  text: |-
    Merged (#2663). Each asset now shows its sources as pills: on a technology asset, in a new "Sources and coverage" card on its Seen by tab; on a device, in its window.

    - There's one pill per source, showing when it last saw the asset. Hover to see what it provides: inventory, installed software, patches, detected vulnerabilities or settings.
    - The colour shows its state: green means current; amber means stale (not seen within the days set in Inventory ▸ Settings); red means broken (its feed's last run failed, and the pill names the feed).
    - One line under the pills says how the asset's vulnerabilities are known. For example: "Vulnerabilities: OS checked exactly (Version match); detected by Nessus; 3 apps inferred", "missing updates from Automox", "inferred only" or "nothing checks it".
    - Technology assets gains a Sources filter: No detecting source, Stale source. Devices gains the same, plus Seen by each source.
    - Polaris gives the same pills and line when it reads an asset or lists devices.

    Not done here:
    - Software entries have no pills yet, and the Software list has no Sources filter. An entry's sources are the machines it's installed on, which its page already lists. A roll-up fits better with the inference work from COM-2676 on.
    - The line doesn't say "no network scan". Compass can't tell a network scanner from any other source without knowing the service, so the line names what does detect instead.
    - Exact counts of inferred versus detected per app come with ADR 0203 stage 3.

    Not on staging yet; that waits for the testing session's deploy.
- id: 01MAEP6WT8GYMZ32MWE85A0SZF
  author: Steve Vine
  at: 2026-12-22T10:54:30.215913Z
  text: |-
    Pre-UAT pass, 22 Dec (staging d8ad002dc), E2E Test Company as E2E Admin A: Passed.

    Steps and what I saw:
    - E2E-LT-15's window shows source pills, each with the date it last saw the device:
      - "Fake Automox … · 22 Dec 2026" (current)
      - "Fake Intune … · 12 Nov 2026" (stale, amber)
      - "Fake SentinelOne …" (current)
    - The Intune pill's tooltip reads "Provides inventory, installed software, settings / Last saw it 12 Nov 2026 / Stale: not seen within the days Inventory ▸ Settings allows".
    - The coverage line reads "Vulnerabilities: missing updates from Fake Automox (staging test, COM-2502) · Devices; 2 apps inferred".
    - MAC-01 reads "Not assessed: no source checks it for vulnerabilities, so none open doesn't mean none".
    - The Devices Sources filter offers No detecting source and Stale source. Stale source lists 4 (LT-07, 14, 15, 18), matching the coverage card.
    - Technology assets ▸ More filters ▸ Sources offers No detecting source and Stale source.
    - AST-77's History tab has a "Sources and coverage" card: "Nessus · 3 Dec 2026" (stale), "Vulnerabilities: detected by Nessus".
    - Polaris returns the pills and coverage.

    A small thing: in the device window, the pills and coverage line sit with no heading. The technology asset's card has one ("Sources and coverage").

    Screenshots: ~/compass-uat/sprint-144/COM-2666/
assignee: steve
label:
- feature
priority: high
task_status: review
---
**Route stage 2: one asset register.** Builds on [1.1]. Can start before the ADRs: it's display only, extending what Devices already shows.

**Done when**
- Technology assets, devices and Software entries show one pill per source (Intune, Automox, SentinelOne, Jamf, server agent, AWS, Azure, Nessus, Aikido, directory…). Each pill shows:
  - **What the source provides:** inventory, installed software, patches, detected vulnerabilities or settings.
  - **When it last saw the asset.**
  - **Its state:** green for current, amber for stale (past the expiry in [1.1]), red when the feed is broken.
- Under the pills, a one-line **coverage verdict**. For example: "Vulnerabilities: OS checked exactly (Version match); apps detected by Automox; 3 apps inferred; no network scan". Or, where nothing detects: "Vulnerabilities: inferred only".
- Lists can filter by source, "no detecting source" and "stale source".
- Polaris's asset tools give the same sources and verdict.