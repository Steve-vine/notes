---
id: 01M8K98KZWMDKVZAWRT4RBVYJ1
created: 2026-11-29T09:13:03.740636Z
updated: 2026-11-29T12:31:12.909033Z
type: task
title: The staging deploy's Browser smoke finishes within its time limit
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2258
sprint: stm49ky
comments:
- id: 01M8KMKD8V9GJHD6SZGBZPK4W2
  author: Steve Vine
  at: 2026-11-29T12:31:11.643059Z
  text: |-
    Built and merged: PR #2263 (main 5e16d9224).

    What changes: the Browser smoke inside each staging deploy now runs in two parts, one after the other:
    - the journeys (the tests that add, change and delete records) first, one browser at a time as before;
    - then everything else, two browsers at a time: every screen and tab for each test account, plus the role, phone, Polaris and house-style checks, all of which only read.
    Same 41 checks; red still means a screen or journey broke. The second part runs even if a journey fails, so a broken screen can't hide behind a broken journey. Journeys and screen walks never run side by side (some journeys archive the very folder and register entry the walks open).

    Timing: before 14.8 min against the 15-min limit; measured after 10.2 min, 41/41 (journeys 2.0 min, checks 8.3 min) — about 4.5 min headroom, and new screens now add about half their walk time. Limits unchanged (15 min in the deploy, 17 standalone).

    Technical: E2E_PHASE=journeys|checks drives playwright.config.ts (which files, workers 2 for checks, separate result/report dirs); summary.mjs merges both parts; the browser-smoke composite action runs both and fails if either did; mail catcher on for journeys, off at the end of checks. scripts/e2e/README.md updated.

    Done when (three staging deploys in a row green inside the deploy) is checked on this sprint's deploys; I'll add each result here.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Independent** (CI only).

## What's wrong
Since sprint 132, the Browser smoke that runs inside each staging deploy hits its 15-minute step limit at 40 of 41 tests. Nothing fails, but every deploy shows red until the standalone Browser smoke is run, which passed 41 of 41 in 14.8 minutes on 28 Nov. "Every screen opens for…" takes 1.5 minutes per account and is most of the time.

## What changes
One of these, chosen in the task:
- the step's limit is raised with headroom, the deploy job's own limit to match; or
- the smoke is split into two parallel parts (journeys, and every screen per account); or
- "every screen opens" gets faster.

It stays the same set of checks, and red still means a screen or journey broke.

**Done when:** three staging deploys in a row show the Browser smoke green inside the deploy, with every test run.