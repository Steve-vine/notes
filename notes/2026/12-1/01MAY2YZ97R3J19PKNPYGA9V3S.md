---
id: 01MAY2YZ97R3J19PKNPYGA9V3S
created: 2026-12-28T10:25:58.567947Z
updated: 2026-12-28T10:33:00.67022Z
type: task
title: Polaris can record a product's release-line support and "Supported, no end date", as the product's screen does
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2758
sprint: s027cqc
assignee: steve
label:
- feature
priority: medium
task_status: active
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