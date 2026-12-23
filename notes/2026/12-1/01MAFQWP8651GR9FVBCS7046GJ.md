---
id: 01MAFQWP8651GR9FVBCS7046GJ
created: 2026-12-22T20:43:07.398001Z
updated: 2026-12-23T08:53:09.104748Z
type: task
title: 'Repositories, images and cloud accounts made by rule: Inventory counts them "out of support", and their page says "Entered by hand", offers "Link device" and shows no sources'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2697
sprint: shmmcvn
assignee: steve
label:
- bug
priority: high
task_status: active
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