---
id: 01MACX8WRSRNGZ4AQ6VKB4EWDV
created: 2026-12-21T18:19:26.873229Z
updated: 2026-12-22T10:27:34.143612Z
type: task
title: 'Main has two migration heads after COM-2658 and COM-2673 landed together: join them'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2684
sprint: shmmcvn
comments:
- id: 01MACYQWQYKHBVT7B6025Z8HFX
  author: Steve Vine
  at: 2026-12-21T18:45:06.942407Z
  text: Merged (#2658). Main's database changes are one line again, so the main build can go green and staging can be deployed. Nothing on screen changes, and there's nothing to check by hand.
- id: 01MAEMNJKZN8ZJE70D377BWSYW
  author: Steve Vine
  at: 2026-12-22T10:27:34.143231Z
  text: 'Pre-UAT pass, 22 Dec (staging d8ad002dc): Couldn''t check: nothing on screen. This joins two database migrations so main''s build could go green. The evidence is that main''s backstop and build went green and staging was deployed at d8ad002dc with its Browser smoke green. Nothing for Steve to look at.'
assignee: steve
label:
- bug
priority: high
task_status: review
---
**Fix-forward (Track 1).** COM-2658 (#2651) and COM-2673 (#2653) each added a migration after 1058_software_map and both merged green, so main has two Alembic heads and the backstop is red (no deploy until it's fixed).

**Done when**
- One merge migration joins 1059_stale_after_14_days and 1060_software_catalogue; main's backstop is green again.
- Nothing anyone sees changes.