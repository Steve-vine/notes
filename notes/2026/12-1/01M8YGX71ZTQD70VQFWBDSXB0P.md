---
id: 01M8YGX71ZTQD70VQFWBDSXB0P
created: 2026-12-03T17:58:17.407784Z
updated: 2026-12-31T09:46:01.655552Z
type: task
title: 'Check identity: the service desk starts a face check from a person''s page and reads them a code, and the person proves who they are on their phone against their badge photo (privileged accounts refused)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2421
sprint: s6a1ryb
blocked_by:
- 01M8YGWRT0XCR6KPH7TEX6YZVC
assignee: steve
label:
- feature
priority: medium
task_status: cancelled
---
**On the chain** (migration + API). Stacks on COM-2420. Sprint 138 "Password Reset". ADR 0194 §4–§5.

## Why
This replaces "show me your badge" for remote and out-of-hours callers. The service desk person no longer judges a face. Microsoft compares a live face with the badge photo on the card, and Compass decides from the result.

## What people see
**The service desk (permission "Check identity and reset passwords"):**
- On a person's page in Access, a **Check identity** button. Next to it is the card's state: Collected / Opted out / Not collected / Revoked (why) / Expired.
- Compass **refuses**, and says why, when:
  - the account holds any Entra admin role;
  - AD protects it as an admin account;
  - it's in a group listed under **Never reset by Compass** (a setting);
  - it lives in AD outside the part Compass manages;
  - it's disabled.
  When there's no usable card (opted out, none, revoked or expired), Compass says **In person only**.
- Otherwise, Compass shows a **6-character code** (valid 10 minutes, single use) and the identity address, for example `id.moneypenny.uk`. The service desk person reads both to the caller. The screen follows the check live: Waiting for the code → Code entered → Face check in progress → **Matched (score)** / **Not matched** / Expired / Cancelled.
- **Cancel check** at any time.

**The caller, on their phone:**
- Opens the address and types the code. Taps **Open Authenticator**, which presents their staff card and takes a live selfie.
- Sees "Checked: you can now choose a new password" (COM-2422), or "We couldn't confirm it's you. Please speak to the service desk".
- Three face-check attempts per check. After that, the check ends as Not matched.

**Rules (ADR 0194):**
- The card must have been issued by Compass, be unrevoked and unexpired, and belong to the account being checked.
- The match score must reach the threshold. The default is 70, an admin may raise it, and it can never be set lower.
- A failed check is emailed to the person: "Someone tried to confirm your identity for a password reset…".

## Notes (technical)
- Presentation request with `faceCheck` (`sourcePhotoClaimName: photo`, `matchConfidenceThreshold` from settings). Check that the presented claims' object id equals the account. Compass receives only the score and outcome from Microsoft's callback, never the selfie.
- Wrong codes are limited per address and per check (ADR 0120 amendment). Codes use an unambiguous alphabet and are stored hashed.
- Privileged = any active or eligible Entra directory role, AD `adminCount` = 1 (already mirrored as "protected"), or membership of a Never-reset group. The AD boundary is ADR 0083 §4–§5 "not allowed".
- Integration tests: every refusal; the code's lifetime and single use; a card belonging to another account fails; a revoked card fails; below threshold fails; the attempt limit.

**Done when:** on staging, a test account with a card is checked end to end on a real phone and shows Matched with a score. A privileged test account is refused. An opted-out account shows In person only. A wrong or expired code is rejected. Parts needing a real phone and face are marked "Couldn't check" for Steve if unavailable. The Browser smoke is green.