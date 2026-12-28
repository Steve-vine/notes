---
id: 01MAY2YZ97R3J19PKNPYGA9V3S
created: 2026-12-28T10:25:58.567947Z
updated: 2026-12-28T14:51:48.487812Z
type: task
title: Polaris can record a product's release-line support and "Supported, no end date", as the product's screen does
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2758
sprint: s027cqc
comments:
- id: 01MAY6Q30MZCMKH7TYF86ZAER9
  author: Steve Vine
  at: 2026-12-28T11:31:34.547985Z
  text: |-
    Merged 28 Dec ~11:35: PR #2739 → main 808a6935d. Not on the chain: no migration, and the OpenAPI document is unchanged.
    - Polaris tool `security_feed_set_line_support`, on the Security Feed address. It previews the line as it is and as it would be, with the machines on it, and saves only on confirm, through the screen's own route and right. `security_feed_find_products` lists release lines.
    - The product screen's "Support by release line" form gains a "No end date" choice with a required reason.
    - The route's checks are shared with the tool (core/software_map/release_lines.py).
    - Tests: test_assistant_release_lines.py (4 integration tests covering each "Done when" point) and 2 new Vitest tests.
    Staging and pre-UAT wait until COM-2760 and COM-2761 are merged, so all three deploy together.
- id: 01MAYJ57HWWA6P92YX00N6SFMS
  author: Steve Vine
  at: 2026-12-28T14:51:32.284253Z
  text: |-
    Pre-UAT: Passed — staging (staging-20261228-1417, main 02e9a4cc1), E2E Test Company, 28 Dec ~14:45 UTC. Screenshots: ~/compass-uat/s027cqc/COM-2758/.

    Polaris
    - Preview, nothing saved: 7-Zip (SFT-54), line 23.1 with no end date. It showed the line now (Not recorded), after (Supported, no end date: reason), and the two machines on it (E2E-LT-01, LT-10).
    - Confirm saved it. Only those two machines then read Supported, no end date.
    - A dated line, 19.0 ending 2025-01-31, read "Out of support since 2025-01-31" on LT-03 and LT-06 only.
    - Remove (preview, then confirm) worked.
    - A line with no dates and no reason was refused: "Give the line an end of support, or say why it has none".

    On screen (Products ▸ 7-Zip ▸ Support by release line)
    - The line Polaris saved showed on the line and on the machine rows.
    - Ticking "No end date" swaps the date fields for a required "Why there is no end date". Save line stays disabled until a reason is typed.
    - Saving and removing both worked.

    Without the right
    - The E2E Viewer gets "Insufficient permissions" (403) on the route and can't open Inventory.
    - Polaris as a Viewer wasn't tried, because there's no Viewer token. The tool is hidden from people without the right.

    Restored: 7-Zip has no release lines, as before.
assignee: steve
label:
- feature
priority: medium
task_status: review
---
**Found 28 Dec 2026, entering support dates for the 99 undated server products** (Steve: "enter the 67 dates"). Research is in `~/compass-uat/shmmcvn/software-dates/research-2026-12-28.md`.

## What's wrong
Polaris can set a Software entry's mainstream and extended end dates (`inventory_update_software_asset`). It can't do two things a person can do on a product's screen (`POST …/software-map/…/release-line`, `SoftwareMapReleaseLineIn`):
- **"Supported, no end date" with its reason.** It can be recorded only on a release line (`support_no_end`), and the Software entry itself has no field for it.
- **A release line's own dates**, e.g. Storage Explorer 1.48 or SentinelOne 26.1.

As a result, 38 of the researched products can't be entered through Polaris:
- 27 that are supported with no end date while kept current: Datadog, Defender for Endpoint, AWS SSM, Freshservice agent, Entra Connect Health, Exchange SE, Azure and AWS CLI, Acrobat continuous, Notepad++, WinSCP, Power BI Desktop, Meraki vMX and others.
- 11 supported release by release: Azure Arc agent, Arc SQL extension, Storage Explorer, data gateway, Fabric integration runtime, Windows 11, Automox, Twingate, Wireshark, Azure Monitor Agent, ISE 3.3.
- Mixed versions: Visual C++ 2015–2022 (14.42 ended, 14.44 until 2032, 14.50+ no end date), SentinelOne (Windows 26.1/26.2, Linux 24.3), Commvault 11.42/11.46.

## Fix
A Polaris tool that records, takes away and lists a product's release-line support, the same as the product's screen. Each line takes dates, or "no end date" with its reason (required where there are no dates). The tool previews and asks before saving, and it needs the same right as the screen. No new rules: the same route and checks.

## Done when
- Polaris can record "Supported, no end date: updates itself; only the current release is supported" on a product's release line. The servers running it then read Supported, no end date, which counts as supported.
- Polaris can record a release line's dates, e.g. Visual C++ 14.42 ended 2026-07-14. Only servers on that line read it.
- Polaris can take a line away.
- Someone without the right gets the screen's answer.

On the chain if it changes the API (the tool alone needn't).