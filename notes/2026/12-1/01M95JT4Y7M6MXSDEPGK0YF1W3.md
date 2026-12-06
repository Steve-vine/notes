---
id: 01M95JT4Y7M6MXSDEPGK0YF1W3
created: 2026-12-06T11:46:15.111671Z
updated: 2026-12-06T11:46:18.785316Z
type: task
title: The cloud set-up wizards' trail reads "Integrations › Azure/AWS › …" however the page is opened, and AWS's refused-key message reads once, in plain words
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2466
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: low
task_status: active
---
**Fix-forward on COM-2458 / COM-2459**, found in Claude's pre-UAT on staging (6 Dec, main 50ad402cc).

## What happens
- **Trail.** Opened by clicking from the tile, a wizard page's trail reads "Integrations › Azure › New Azure tenant". Opened directly (a new tab, a bookmark, or the link from an action on My actions), it reads "Integration › New Azure tenant", and the "Integration" crumb goes to Azure's Configure tab. The same happens on all six wizard addresses: Azure tenant and subscription, new and set-up; AWS account and organisation, new and set-up.
  - To reproduce: open /admin/integrations/azure/tenants/new in a fresh tab.
  - Likely cause: each wizard page's trail points home to `/admin/integrations/<key>?tab=configure`, which matches only the general "Integration" trail entry.
- **AWS refused key.** On the AWS account wizard's Access key and Test step, a refused key's message shows twice (in the top alert and again under the buttons). It is older text with an em dash, and still says "Replace it under Admin ▸ Integrations ▸ AWS", which is where you already are.
- **AWS company line (cosmetic).** The AWS wizard pages carry a small company line above the title that the Azure wizard and the report wizard don't. Make the two clouds match: the Azure version, or the AWS one on both.

## What people see after the fix
- Every wizard page's trail reads "Integrations › Azure › …" or "Integrations › AWS › …", however it was opened, and each crumb goes where it says.
- A refused AWS key's message shows once, in plain words that say what to do on this step (paste a new key and Test), with no em dash.
- The Azure and AWS wizard headers look the same.

## Done when
- A direct open of each of the six wizard addresses shows the full trail (Browser smoke or Vitest covers at least one Azure and one AWS address).
- The refused-key message appears once, worded for this step.
- Light and dark unchanged otherwise.

Independent; no migration, no API change expected.