---
id: 01M9G48YTCYPFEH0D1BT1ZVX2Q
created: 2026-12-10T14:03:50.476587Z
updated: 2026-12-10T14:04:10.534538Z
type: task
title: 'System status: the Security Feed re-match takes ~45 minutes since 8 Dec and fills the general lane, so background work stops'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2507
sprint: sb9n123
assignee: steve
label:
- bug
priority: high
task_status: active
---
**Seen on production, 10 Dec.** Steve reported that System status showed the general lane as stuck. From the worker logs in Datadog (namespace compass-prod):

- The general lane runs two jobs at once (concurrency 2). From 12:53 to 13:37 GMT it started nothing new. Directory reads, feeds, health checks and heartbeats all queued; after Steve's restart the backlog was discarded as revoked.
- **The cause:** `security_feed.rematch_company` for Moneypenny now takes **2,180–2,890 s** (36–48 min) every run. Until **8 Dec 12:27 GMT** it took **20–40 s**. The first slow run was **8 Dec 22:03**, the evening v0.38.0 reached production. The number of matches went from ~2,021 to ~2,370–2,500 at the same time. Nothing in `core/security_feed` changed in v0.38.0, so it is probably data growth or a query that stopped using an index. Profile it on a copy of the data before guessing.
- It is queued, together with `raise_exact_matches` (150–270 s) and `judge_missing_fixes` (~75 s), every time a company's installed software changes (`core/security_feed/installed.py::_dispatch`; ~10 runs since 8 Dec). Two re-matches that overlap, or a re-match plus a raise, fill both slots for up to an hour.
- Today's runs: 11:33, 12:07 and 13:13 GMT (each ~40–47 min). One queued at 12:50 was lost in the restart; another started 13:57:52.

**Done when**
1. A Moneypenny-sized re-match finishes in under a minute again: profile, then fix the slow query or loop. Say in the PR what made it slow.
2. A company never has two re-matches running or queued at once. A change that arrives during a run waits for one more run after it; it does not start another.
3. The Security Feed's company re-match, raise exact matches and judge missing fixes can't hold the general lane. Give them a lane of their own, or limit them to one slot, so heartbeats, directory reads, feeds and checks keep moving.
4. A test with a seeded company of realistic size (servers × installed software × 12 months of items) shows the re-match stays fast.
5. On staging, System status keeps the general lane's wait near zero while a re-match runs.

Independent unless the lane change needs a chart change (it may: a new queue needs a consumer). If so, note what production's values need.