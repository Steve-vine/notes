---
id: 01M8YGWRT0XCR6KPH7TEX6YZVC
created: 2026-12-03T17:58:02.816771Z
updated: 2026-12-31T09:46:01.641319Z
type: task
title: 'A staff card stays true: it''s revoked when the person leaves, their badge photo changes or their phone is lost, and they''re asked to collect a new one before it expires after 12 months'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2420
sprint: s6a1ryb
blocked_by:
- 01M8YGWG2QKB3R8EC3NWXXETKD
assignee: steve
label:
- feature
priority: medium
task_status: cancelled
---
**On the chain** (migration + API). Stacks on COM-2419. Sprint 138 "Password Reset". ADR 0194 §2.

## Why
A card is only as good as the photo and person behind it. A leaver's card, a card carrying an out-of-date photo, or a card on a lost phone must stop working.

## What happens
- **Leaver:** when Compass carries out a leaver, or the directory shows the account disabled or deleted, the card is revoked.
- **Badge photo changes:** each night Compass looks at the badge folder. If someone's photo has changed since their card was issued, the card is revoked. They get a to-do on Actions, **Collect your new staff card**, with the usual reminder emails. A photo that disappears also revokes the card.
- **Lost or replaced phone:** anyone holding the new **Check identity and reset passwords** permission can **Revoke card** from the person's page, with a reason. The person can collect a new one once they have a phone.
- **Expiry:** 30 days before a card's 12 months are up, the person gets the **Collect your new staff card** to-do.
- A revoked or expired card can't be used for a face check. The service desk sees why (revoked: leaver, photo changed, lost phone; or expired) and when.

## Notes (technical)
- Use Verified ID revocation for the credential, keyed by an indexed claim, and keep Compass's own record in step. The face check also checks Compass's record, so a card revoked in Compass fails even if Microsoft's revocation lags.
- The nightly photo check is a Celery Beat task. It needs a label in `TASK_LABELS`, and must be idempotent and take IDs.
- The to-do is an Actions source (ADR 0055), so its mail comes from Actions.
- This task adds the new permission, `access.identity_check`, labelled "Check identity and reset passwords". COM-2421 to COM-2424 use it.

**Done when:** on staging, replacing a test person's photo in the test folder and running the nightly check revokes their card and puts the to-do on their Actions. A leaver carried out on a test account revokes its card. Revoke card from the person's page works and is in the activity log. The Browser smoke is green.