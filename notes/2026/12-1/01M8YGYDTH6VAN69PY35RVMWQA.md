---
id: 01M8YGYDTH6VAN69PY35RVMWQA
created: 2026-12-03T17:58:57.105196Z
updated: 2026-12-31T09:46:01.719643Z
type: task
title: 'Before go-live: a DPIA for the face check, the staff privacy notice, and the service desk''s password reset procedure in the Playbook'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2425
sprint: s6a1ryb
assignee: steve
label:
- chore
priority: medium
task_status: cancelled
---
**Independent** (no code: governance content in Compass). Sprint 138 "Password Reset". ADR 0194 §10. Must be complete before staff cards are switched on in production (COM-2424's Ask everyone to collect).

## Why
Comparing a live face with a badge photo is biometric processing, which is special category data under UK GDPR. Steve agreed on 3 Dec that a DPIA will be run. Staff need to be told what happens before they're asked to collect a card. The service desk needs a written procedure, including the in-person route for people who opt out.

## What's produced
- **A DPIA** in Compass (Risk assessments ▸ DPIA). It covers: what is processed and where (Microsoft processes the live selfie for the face check; Compass receives only matched/not matched and a score, and holds the badge photo, which it already reads from SharePoint); lawful basis and the Article 9 condition; the opt-out and in-person alternative; retention of the check record; Microsoft as processor; risks and mitigations. A draft goes for the DPO to complete and approve.
- **Staff privacy notice text**, linked from the Staff card page (COM-2419): what the card holds, what the face check does and keeps, the opt-out, and who to contact.
- **A procedure in the Playbook**, "Password reset: confirming identity". It covers: when to use Check identity versus Reset in person; what's refused (admin and privileged accounts); what to do after a Not matched result (no reset; escalate after repeated failures); lost phones (Revoke card). It's linked to the relevant access-control controls, with a flowchart.

## Notes
- Claude drafts all three through Polaris in production only once Steve says so. Until then, drafts stay in E2E Test Company on staging.

**Done when:** the DPIA is approved, the privacy notice is published and linked from the Staff card page, and the procedure is published and linked to its controls.