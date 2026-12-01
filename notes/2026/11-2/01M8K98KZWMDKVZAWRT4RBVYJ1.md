---
id: 01M8K98KZWMDKVZAWRT4RBVYJ1
created: 2026-11-29T09:13:03.740636Z
updated: 2026-12-01T19:51:57.652071Z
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
- id: 01M8KW1KWKRSQ0TEC1EFDGSTE3
  author: Steve Vine
  at: 2026-11-29T14:41:17.203242Z
  text: 'Pre-UAT, deploy 1 (e7116a0b9, 29 Nov 13:55): **the time limit is fixed, but the deploy was red for another reason.** All 41 tests ran inside the step: journeys 2.2 min, then the checks 7.6 min (two browsers), about 10 min against 15. One journey failed: journey 6''s tidy-up clicked Delete and navigated before the delete was sent, leaving its draft (seven such leftovers since 18 Nov). Fixed forward as COM-2273 (#2273, merged) and the leftovers deleted. The "three green deploys in a row" still to come: I''ll note each one here.'
- id: 01M8KY2HKGDS2YP19DCQSM0QY2
  author: Steve Vine
  at: 2026-11-29T15:16:44.784671Z
  text: 'Deploy 2 (aa4b0abf0, 29 Nov 15:00): **green inside the deploy**, every test run — journeys 13/13 in 2.1 min, checks 28/28 in 7.6 min (≈10 min against the 15-min step). That''s 1 green in a row (deploy 1 was red only on the journey 6 flake, now fixed by COM-2273); two more to go, on the next deploys.'
- id: 01M8M86M65SJTH7FCD71SB5TAE
  author: Steve Vine
  at: 2026-11-29T18:13:44.261104Z
  text: 'Deploy 3 (5d9439397, 29 Nov 17:45): **red, nothing broken.** Journeys 13/13 (2.1 min); checks 27/28: "every screen opens for admin a" passed its own 6-minute per-test limit as screens are added (sprint 133''s this week). The step itself still had time. Fixed forward as COM-2289: each account''s walk is split into three tests (Admin A''s now 2.5, 1.4 and 2.0 min; checks 42/42 in 8.2 min on a standalone run of the branch). The green-in-a-row count restarts with the next deploy.'
- id: 01M8M9T4PA8MGDKQ0PFD63FRM3
  author: Steve Vine
  at: 2026-11-29T18:41:52.329677Z
  text: 'Deploy 4 (e838ebd20, 29 Nov 18:30, with COM-2289): **green inside the deploy** — journeys 13/13 in 2.0 min, checks 42/42 in 8.7 min (≈11 min against the 15-min step). 1 green in a row since the count restarted; two more to go on the next deploys.'
- id: 01M8SJKXEMH9GF5F64Z76MSZEF
  author: Steve Vine
  at: 2026-12-01T19:51:57.651857Z
  text: 'Three green deploys met, and more: six staging deploys in a row green, each with the Browser smoke inside its time limit. They were 10369550b (30 Nov 15:43), 641925079 (16:43), ed8bc253f (19:33), cf0f9eeb5 (20:34), f301f597e (23:55) and 66d05ff98 (1 Dec 00:55). The two red deploys before them (8a4c681cf, 027956ead) were the viewer walk timing out on Reports in the menu, not the time limit; it passed on re-run.'
assignee: steve
label:
- bug
priority: medium
task_status: done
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