---
id: 01M8S3B9HPM9H1F759X9NABSGE
created: 2026-12-01T15:25:06.486004Z
updated: 2026-12-01T15:25:08.610678Z
type: task
title: Frontend dependencies move past today's advisories (react-router 7.18.7, cross-spawn 7.1.2), so the dependency scan passes again
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2349
sprint: s5b5ggc
assignee: steve
label:
- chore
priority: high
task_status: active
---
**Independent** (lockfile only). Found 1 Dec while building sprint 136: every PR's dependency scan started failing on three advisories published against packages Compass ships:
- react-router below 7.18.5: GHSA-2rq8-3rm6-2w8f (high) and GHSA-qhgm-jj2j-75wj (high)
- cross-spawn below 7.1.0: GHSA-ghv9-86vm-4v8m (critical)

## What changes
- react-router-dom (and react-router) go from 7.18.2 to 7.18.7, and cross-spawn from 7.0.6 to 7.1.2, all within the ranges Compass already allows. No code change.
- The allowlist's picomatch entry (GHSA-fc5q-39xc-vjpf, COM-1902) is removed, because the advisory is no longer reported and the scan asks for it to go.
- Nothing changes for anyone using Compass.

**Done when:** the PR's dependency scan and every other check are green, and other sprint 136 PRs pass the scan once updated from main.