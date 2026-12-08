---
id: 01M9BS1DVHNE6ZV2EPHG48FMZX
created: 2026-12-08T21:30:31.665189Z
updated: 2026-12-08T23:35:50.053666Z
type: task
title: 'Evidence Collection: All checks comes before Review in the tabs'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2478
sprint: sb9n123
comments:
- id: 01M9BTFZCBZD3D0TSBK94QT2CP
  author: Steve Vine
  at: 2026-12-08T21:55:56.938901Z
  text: 'Merged as PR #2472. Evidence Collection''s tabs now read Overview · All checks · Review · Server agent · Exception rules · Settings. Overview is still the default, and ?tab=checks and ?tab=review links still work. The tab-order test is updated. The Browser smoke opens these tabs by address, not by position, so it needed no change. Goes to staging with the rest of this batch; pre-UAT follows.'
- id: 01M9C06W15PF6TWFGP78DKME47
  author: Steve Vine
  at: 2026-12-08T23:35:50.053467Z
  text: |-
    Pre-UAT: Passed. Staging ba2a75e94, E2E Test Company, E2E Admin A, 8 Dec 23:26.
    Steps: opened Automation ▸ Evidence Collection.
    Seen: the tabs read Overview, All checks (42), Review (2), Server agent, Exception rules, Settings: All checks now comes before Review.
    Screenshot: ~/compass-uat/sb9n123/COM-2478/tabs.png.
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Steve, 8 Dec, using production.

## What changes
On **Automation → Evidence Collection**, the tabs read:
Overview · **All checks · Review** · Server agent · Exception rules · Settings

Today Review comes before All checks.

Nothing else changes:
- Each tab keeps its name, its count, and the address it opens at, so links and bookmarks to `?tab=review` / `?tab=checks` still work.
- Overview is still the tab the page opens on.

## Done when
- [ ] The Evidence Collection tabs read Overview, All checks, Review, Server agent, Exception rules, Settings (Settings only for those who can change checks).
- [ ] Opening the page with no tab still lands on Overview. Links to the Review and All checks tabs still open them.
- [ ] Browser smoke and any test that pins the tab order are updated.

## Notes (implementation)
- Independent, frontend only.
- `app/frontend/src/pages/ChecksPage.tsx` around line 177: swap the `review` and `checks` entries in the `tabs` array. The panels are matched by value, so their order doesn't matter.
