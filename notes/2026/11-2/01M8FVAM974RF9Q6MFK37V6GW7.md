---
id: 01M8FVAM974RF9Q6MFK37V6GW7
created: 2026-11-28T01:11:46.215797Z
updated: 2026-12-02T00:49:49.47296Z
type: task
title: 'The staging Browser smoke has outgrown its 15-minute limit: every screen passes, but the deploy reads as failed'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2221
sprint: s5b5ggc
comments:
- id: 01M8S6B02C4PJWBQFVDFPZEGC6
  author: Steve Vine
  at: 2026-12-01T16:17:22.508034Z
  text: |-
    Built and merged: PR #2343 (fc469d439 on main). CI only.

    What changes:
    - The staging deploy's Browser smoke has 25 minutes to finish instead of 15. A run that passes every test no longer turns the deploy red just for running long. The on-demand Browser smoke gets the same room (28 minutes for the job, including checkout).
    - Every run logs how long it took against its limit ("Browser smoke took 11 of its 25 minutes"). Over two thirds of the limit (17 minutes or more), it raises a warning and adds a line to the job summary, so the suite's growth is noticed before it's cut off again.
    - Every screen and tab is still opened for every test account. A failing test still turns the step red, and a hung test is still stopped by its own 6-minute limit.
    - Not made more parallel: that would load staging and g5, which other work shares (ADR 0136), and COM-1449 showed parallel walks starving staging's API.

    Proof so far: the on-demand run after the merge took 13 minutes ("11 of its 25 minutes", no warning) and correctly read as failed on two checks that aren't this change. One expects COM-2336's new Discovered tab, which isn't on staging yet. The other is the menu-click time-out logged as its own task. A real staging deploy going green comes with this sprint's deploy.

    Found along the way: the red deploys since 29 Nov weren't time-outs. A walk sometimes times out (15 s) clicking a page in the Compass menu (Frameworks, Reports, Evidence). Logged as a separate task.
- id: 01M8T3NAD0KF79KY23TME4HPRC
  author: Steve Vine
  at: 2026-12-02T00:49:49.472791Z
  text: 'Pre-UAT: **Passed** (staging 958a8994e, 2 Dec 00:48 GMT, deploy run 46779190177). The staging deploy''s Browser smoke ran to the end and the deploy is green: journeys 13 of 13 passed (2.1 min), screen checks 42 of 42 passed (9.2 min). The step logged "Browser smoke took 12 of its 25 minutes", with no warning.'
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Independent** (CI only). Seen twice on 28 Nov 2026 (staging cb5b5e49f and 89c46a222).

The staging deploy's Browser smoke step stops at its 15-minute limit. On 89c46a222 all 41 tests passed before it was cut off; on cb5b5e49f the 41st was cut off after 40 passes. Each time, the deploy run reads as **failed** although staging is healthy, and `gh workflow run browser-smoke.yml --ref main` passes 41/41 on its own.

## What changes
- The deploy's Browser smoke has room to finish: a longer step limit, or the accounts run in parallel. Every screen and tab is still opened for every test account.
- A real failure still reads as failed.

**Done when:** a staging deploy's run is green when all 41 pass.