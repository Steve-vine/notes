---
id: 01MAERHY28FQBYKCZ93FGFS99K
created: 2026-12-22T11:35:29.096756Z
updated: 2026-12-22T12:20:12.918117Z
type: task
title: 'A technology asset that is a device: its sources, "Seen by" and coverage leave out the device''s sources, and count Compass''s own findings as a detecting tool'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2691
sprint: shmmcvn
comments:
- id: 01MAEV3TZPMS703691QBBR6PHB
  author: Steve Vine
  at: 2026-12-22T12:20:12.917969Z
  text: |-
    Merged: PR #2679 (0ef022ed5). No migration.

    **What changed:**
    - **A technology asset linked to its device takes the device's sources as its own.** It shows them as pills, with what each provides, when each last saw it, and Broken where the feed is. AST-95 will show Automox, Intune and SentinelOne beside Endpoint baseline. A device source that reports missing updates (Automox's patches) makes the asset detected, as it already does for the device. The asset's coverage line, the Technology assets "No detecting source" and "Stale source" filters, and the Vulnerabilities coverage card all follow from this.
    - **Findings Compass raises itself never make an asset detected.** That covers Inferred from software, Known exploited, Endpoint baseline and Server agent. They still show as pills. An asset whose only findings come from them reads "nothing checks it".
    - **"Seen by" on a linked asset** now reads "Seen through its device DEV-n name, by A, B and C." in place of "entered by hand".

    Not on staging yet.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Found by the pre-UAT pass on 22 Dec (staging d8ad002dc), E2E Test Company; judged by the fix-forward builder.

**What happens** (AST-95, E2E-LT-03, linked to its device DEV-990)
- Its source pills show only **Endpoint baseline**, Current. DEV-990 is reported by Automox, Intune and SentinelOne, but none of them shows on the asset.
- Its coverage reads "Vulnerabilities: detected by Endpoint baseline". The endpoint baseline is Compass's own check of the device's settings. It doesn't check the machine for vulnerabilities.
- Its "Seen by" card says "No source has seen this technology asset. It was entered by hand."

**Why it's wrong**
Under ADR 0202, an asset joined to its device is one machine, so the device's sources are the asset's sources. Under ADR 0203 §1–§2, only a source that checks machines (Automox, Nessus, Defender…) or Version match makes an asset assessed. Findings Compass raises itself do not: inferred from software, known exploited, the endpoint baseline and the server agent's configuration checks. Today, once inference is switched on, every server it raises on would stop reading Not assessed.

**Done when**
- An asset linked to a device shows the device's sources as its own pills, with what each provides. The coverage line and the "No detecting source" and "stale" figures follow from them, so Automox's patches make it detected.
- Inferred from software, Known exploited, Endpoint baseline and Server agent still show as pills on the asset, but never make it detected.
- "Seen by" on an asset linked to a device says it is seen through its device (DEV-n) and names the device's sources, instead of "entered by hand".