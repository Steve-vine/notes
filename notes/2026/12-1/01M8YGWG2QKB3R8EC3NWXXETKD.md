---
id: 01M8YGWG2QKB3R8EC3NWXXETKD
created: 2026-12-03T17:57:53.879378Z
updated: 2026-12-31T09:46:01.627793Z
type: task
title: 'Get my staff card: each person collects a digital staff card into Microsoft Authenticator carrying their badge photo, or opts out and is reset in person only'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2419
sprint: s6a1ryb
blocked_by:
- 01M8YGW57MDQSF41NNPDQQ2K09
assignee: steve
label:
- feature
priority: medium
task_status: cancelled
---
**On the chain** (migration + API). Stacks on COM-2418. Sprint 138 "Password Reset". ADR 0194 §2–§3.

## Why
The face check compares the caller's live face with the photo on a card only they could have collected, at a time they could still sign in. No card means no remote reset.

## What people see
- In the **staff portal** (where people read and attest policies), a **Staff card** page:
  - **Not collected:** a short explanation of what the card is for, what the face check does and doesn't keep (Compass never receives the selfie, only whether it matched and how strongly), and a link to the privacy notice. Two buttons: **Get my staff card** and **I'd rather not (reset in person only)**.
  - **Get my staff card** shows a QR code to scan with the phone that has Authenticator. On a phone, it shows an **Open Authenticator** button instead. The card shows their name, employee ID and badge photo. The page changes to **Collected** with the date, and that it's valid until 12 months later.
  - **Opted out:** says they'll need to come in person to have a password reset, with the date they chose this. **Get my staff card** stays available, so they can change their mind.
  - **Can't issue:** no badge photo, or no employee ID. Says so, and to contact the service desk. They are not asked to opt out.
  - Out of scope (privileged accounts): the page says password reset isn't available for their account.
- Collecting a new card replaces the old one: one card per person.

## Notes (technical)
- A per-person staff card record: status, issued/expires, the photo hash it was issued with, the opt-out date. Issuance goes through the Request Service API with claims from the directory mirror and the badge photo. Microsoft's callback reaches the identity host (COM-2418).
- New `/api/v1/portal` write routes must be added to the portal write-routes allowlist.
- Activity log: card issued, opted out, opted back in.
- Integration tests: issuance claims (photo from SharePoint, never from the Entra profile); one card per person; opt-out recorded; out-of-scope people refused.

**Done when:** on staging, a test account collects a card into Authenticator on a real phone, and the page shows Collected. Another opts out and the page shows Opted out. An account without a matching photo sees Can't issue. Parts that need a real phone are marked "Couldn't check" for Steve if no phone is available. The Browser smoke is green.