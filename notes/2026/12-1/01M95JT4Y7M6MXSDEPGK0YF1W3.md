---
id: 01M95JT4Y7M6MXSDEPGK0YF1W3
created: 2026-12-06T11:46:15.111671Z
updated: 2026-12-06T12:50:23.842558Z
type: task
title: The cloud set-up wizards' trail reads "Integrations › Azure/AWS › …" however the page is opened, and AWS's refused-key message reads once, in plain words
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2466
sprint: s5b5ggc
comments:
- id: 01M95MZ47RNTV1YNM0G0M6KK1T
  author: Steve Vine
  at: 2026-12-06T12:23:55.384376Z
  text: |-
    Built and merged: PR #2462 (squash 1470e1e01). No migration, no API change (message text only). Every check green first time.

    What people now see:
    - All eight cloud set-up wizard addresses (Azure tenant and subscription, AWS account and organisation, each new and set-up) show the full trail however they're opened: "Integrations › Azure › …" or "Integrations › AWS › …". Integrations goes to the Integrations page, and Azure or AWS to that tile's Configure tab. No other page's trail changes.
    - A refused AWS key is said once, in the step's top alert: "AWS rejected the access key ending …0001: it may have been deleted or made inactive. Make a new key in AWS, paste it below and press Save the key and Test." The organisation wizard's sign-in step had the same double message and gets the same fix ("…Save the key and list accounts"). A Test failure the step doesn't explain (AWS unreachable) still shows under the buttons.
    - Elsewhere (AWS card, Status, Polaris, event log) the message drops the em dash and the "Admin ▸ Integrations ▸ AWS" pointer, and ends "…save it under Set up".
    - The AWS wizard headers match Azure's: no company line on a new page; a small grey "AWS account · 123456789012" or "AWS organisation · management account …" on a set-up page. The organisation wizard's first step now names the company it connects from, as the account wizard does.

    Left alone: other older AWS messages that still say "Admin ▸ Integrations ▸ AWS" or carry an em dash (Compass's own key, no key saved). Worth tidying the same way one day.

    Pre-UAT on staging: each address's trail in a fresh tab, light and dark. A really refused key needs real AWS.
- id: 01M95PFKF204D7H19ZCC9HA7FA
  author: Steve Vine
  at: 2026-12-06T12:50:23.842416Z
  text: |-
    Pre-UAT on staging (main 1470e1e01, smoke 13/13 + 43/43), E2E Test Company as E2E Admin B: **Passed** (the set-up addresses and a real refused key are Couldn't check here).
    - Each address opened fresh in its own page load, not clicked through:
      - /admin/integrations/azure/tenants/new → "Integrations › Azure › New Azure tenant"
      - …/azure/subscriptions/new → "Integrations › Azure › New Azure subscription"
      - …/aws/accounts/new → "Integrations › AWS › New AWS account"
      - …/aws/organisations/new → "Integrations › AWS › New AWS organisation"
      In each, Integrations links to /admin/integrations, and Azure or AWS to that tile's Configure tab.
    - The AWS wizard headers have no company line above the title, matching Azure's. The account wizard's first step names the company ("…to read for E2E Test Company…").
    - Dark mode looks right (screenshot).
    Couldn't check: the four set-up addresses (E2E has no saved Azure or AWS record; Vitest covers all eight), and the refused-key message showing once, which needs a really deleted or inactive AWS key.
    Screenshot: ~/compass-uat/sprint-136/COM-2466/aws-account-new-direct-dark.png
assignee: steve
label:
- bug
priority: low
task_status: review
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