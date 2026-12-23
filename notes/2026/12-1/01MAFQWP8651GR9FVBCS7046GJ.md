---
id: 01MAFQWP8651GR9FVBCS7046GJ
created: 2026-12-22T20:43:07.398001Z
updated: 2026-12-23T10:38:12.356758Z
type: task
title: 'Repositories, images and cloud accounts made by rule: Inventory counts them "out of support", and their page says "Entered by hand", offers "Link device" and shows no sources'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2697
sprint: shmmcvn
comments:
- id: 01MAH5GY6EX83CSY27MVCKQ71B
  author: Steve Vine
  at: 2026-12-23T10:00:36.81459Z
  text: |-
    Merged in #2685 (8043c32b2), together with COM-2699. Not on staging yet; it goes with the next deploy.

    What changes for code repositories, container images and cloud accounts:
    - **Support doesn't apply.** Their support reads "Doesn't apply" and never counts as out of support. They're left out of the Inventory figure, the Support filter, the cloud "Software is in support" check and a workflow's "supported" test. The Lifecycle card has no Support row, and editing one asks only for the review interval. Test Company's "out of support" should go back from 174 to about 15.
    - **Last seen follows the scanner that reports it**, e.g. "Aikido · Issues in code repositories". The facts row shows that date and source instead of "Entered by hand". Its source pill and coverage line ("Vulnerabilities: detected by …") show on Overview and in the Code and images Sources column.
    - **No device parts.** No Link device, Entra ID device, processor, memory, operating system or IP addresses. Compass never suggests or joins a device to one.

    Not built: the side note that the Overview should say a rule can set the owner wasn't in "Done when". Tests: a new integration test on assets made by real asset rules, plus the unit suite and related files.
- id: 01MAH7NRW4DT1C5GXTA241W73D
  author: Steve Vine
  at: 2026-12-23T10:38:12.356483Z
  text: |-
    Last pre-UAT check, 23 Dec (staging 3b575cf50), as E2E Admin A, looking (read only) at Test Company: Passed.

    - Dashboard ▸ Inventory card: "15 out of support" (it was 174). It also reads "166 with no owner", which is expected while the asset rules set no owner.
    - Technology assets ▸ Support filter, All environments: "Out of support" gives "15 technology assets match", all Systems, Applications and Datastores. No cloud account is caught, and "In support" and "Extended support" catch none either. In the list, every cloud account reads Support "Doesn't apply".
    - Code and images: the Sources column is filled on every row of the first page (50 of 50). They read "Aikido · Issues in code repositories · 23 Dec 2026" or "Aikido · Issues in containers · …".
    - Code repository AST-96 Android.App.PPS:
      - Last seen reads "23 Dec 2026, Aikido · Issues in code repositories", not "Entered by hand".
      - Sources and coverage shows the green pill "Aikido · Issues in code repositories · 23 Dec 2026" and the line "Vulnerabilities: detected by Aikido · Issues in code repositories".
      - Specification has only Identity and presence (Last seen, First seen 11 Nov from Aikido) and the general Hosting and access fields.
      - There is no Link device, Entra ID device, processor, memory, operating system or IP address, and no web-app fields. The Lifecycle card has no Support row.
      - Edit (opened and closed without saving) asks for no support fields, only the review interval.
    - Container image AST-218 digitalweb/dev-api.messages: the same layout, from Aikido · Issues in containers, last seen 14 Nov 2026. No Support row and no device parts.
    - Cloud accounts AST-230 AWS Audit and AST-236 IAC Sandbox: the same layout, from Aikido · Issues in clouds. No Support row and no device parts.

    Small things for Steve, not failures:
    - The Edit window on a repository still offers "IP addresses" (the page itself doesn't show them).
    - AST-236 also lists "Aikido (no longer read) · 11 Nov 2026" as a source, and its coverage line reads "detected by Aikido (no longer read) and Aikido · Issues in clouds".
    - New task logged (dashboard Inventory card, not this task's change): the card reads "122 CODE REPOSITORYS", and its links, including "15 out of support", open Inventory ▸ Overview instead of the filtered Technology assets list. This happens in E2E Test Company too.

    Screenshots: ~/compass-uat/sprint-144/COM-2697/
assignee: steve
label:
- bug
priority: high
task_status: review
---
Found switching sprint 144 on in staging's **Test Company** on 22 Dec (staging ee8cc745f). Four asset rules (COM-2664) made 122 code repositories, 12 container images and 31 cloud accounts from Aikido's targets.

**What happens**
- **Inventory figures:** technology assets "out of support" went from 15 to 174. Every new repository, image and cloud account counts as out of support, while each one's own page says Support "Not recorded". Support (ADR 0150 / 0198) is about machines and software; it doesn't apply to a repository or a cloud account.
- **Asset page of a repository (or image, or cloud account):**
  - Last seen reads "Entered by hand", though Aikido reported it today.
  - It offers "Link device", which makes no sense for these kinds.
  - It shows no source pills, though Aikido is its source.
- "No owner" went from 7 to 166. That's expected while the rules set no owner, so it's no defect. But the Overview should say that a rule can set it.

**Done when**
- Support doesn't apply to repositories, images or cloud accounts. They're left out of the support figures and filters, and their page doesn't show the Support row (or shows "Doesn't apply").
- Their page shows the source that made them as a pill, with its last-seen date. Last seen follows it (as COM-2692 did for devices). Each shows its coverage line, e.g. "Vulnerabilities: detected by Aikido".
- Device-only parts (Link device, Entra ID device, Processor, Memory, operating system) don't show for these kinds.
- Fits with COM-2694's Code and images view, which lists the same assets.