---
id: 01M9BS1DVHNE6ZV2EPHG48FMZX
created: 2026-12-08T21:30:31.665189Z
updated: 2026-12-08T21:55:44.492597Z
type: task
title: 'Evidence Collection: All checks comes before Review in the tabs'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2478
sprint: sb9n123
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
