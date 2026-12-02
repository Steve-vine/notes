---
id: 01M8S3B9HPM9H1F759X9NABSGE
created: 2026-12-01T15:25:06.486004Z
updated: 2026-12-02T00:49:53.671215Z
type: task
title: Frontend dependencies move past today's advisories (react-router 7.18.7, cross-spawn 7.1.2), so the dependency scan passes again
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2349
sprint: s5b5ggc
comments:
- id: 01M8S415YQXW3YGHMEKHFPTMH7
  author: Steve Vine
  at: 2026-12-01T15:37:03.703763Z
  text: |-
    Built and merged: PR #2347 (squash on main). Lockfile only:
    - react-router-dom / react-router 7.18.2 → 7.18.7, which clears GHSA-2rq8-3rm6-2w8f and GHSA-qhgm-jj2j-75wj (high).
    - cross-spawn 7.0.6 → 7.1.2, which clears GHSA-ghv9-86vm-4v8m (critical). cross-spawn 7.1.x was published 28–29 Nov as the advisory's own fix.
    - The picomatch allowlist entry (GHSA-fc5q-39xc-vjpf) has been removed: npm no longer reports it.
    Nothing changes on screen. The PR's dependency scan and frontend checks are green, and the other sprint 136 PRs are being updated from main to pick it up.
- id: 01M8T3NEG7NQSZK9204WH02K8Z
  author: Steve Vine
  at: 2026-12-02T00:49:53.671016Z
  text: 'Pre-UAT: **Passed**. PR #2347''s dependency scan was green, and every later sprint 136 PR passed the scan after updating from main. Nothing on screen to check.'
assignee: steve
label:
- chore
priority: high
task_status: review
---
**Independent** (lockfile only). Found 1 Dec while building sprint 136: every PR's dependency scan started failing on three advisories published against packages Compass ships:
- react-router below 7.18.5: GHSA-2rq8-3rm6-2w8f (high) and GHSA-qhgm-jj2j-75wj (high)
- cross-spawn below 7.1.0: GHSA-ghv9-86vm-4v8m (critical)

## What changes
- react-router-dom (and react-router) go from 7.18.2 to 7.18.7, and cross-spawn from 7.0.6 to 7.1.2, all within the ranges Compass already allows. No code change.
- The allowlist's picomatch entry (GHSA-fc5q-39xc-vjpf, COM-1902) is removed, because the advisory is no longer reported and the scan asks for it to go.
- Nothing changes for anyone using Compass.

**Done when:** the PR's dependency scan and every other check are green, and other sprint 136 PRs pass the scan once updated from main.