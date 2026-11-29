---
id: 01M8KTBKJAQQDXJMAB7317XEC8
created: 2026-11-29T14:11:47.402197Z
updated: 2026-11-29T15:16:38.636882Z
type: task
title: Journey 6's tidy-up sometimes leaves its draft behind, and the staging deploy shows red
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2273
sprint: stm49ky
comments:
- id: 01M8KY2AQ8ER87D164AWKDEMYM
  author: Steve Vine
  at: 2026-11-29T15:16:37.73647Z
  text: |-
    Built and merged: PR #2273 (main e17d796e0). Test suite only.

    Journeys 6 and 6b now wait for their draft's delete to be answered (DELETE /api/v1/content/{slug} OK) before opening Content and checking it's gone, so a quick navigation can't leave the draft behind. The seven leftover "E2E … policy/flowchart" drafts on staging (18–29 Nov) were deleted.

    Checked on staging: deploy aa4b0abf0 (15:00) Browser smoke green inside the deploy — journeys 13/13 (2.1 min, 6 and 6b included), checks 28/28 (7.6 min). No E2E drafts left behind.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Independent** (test suite only). Found by the staging deploy of e7116a0b9 (29 Nov 2026), sprint 134's first deploy.

## What's wrong
The Browser smoke journey "6 · draft a policy, add and reorder its sections, draw a flowchart — never published" deletes its own draft at the end, then opens Content straight away and expects the draft gone. It clicks Delete and navigates before the delete has been sent, so sometimes the draft is never deleted: the check fails and the deploy shows red. Seven leftover "E2E … policy/flowchart" drafts on staging (18–29 Nov) show it has happened before.

## What changes
- The tidy-up waits for the delete to be answered before going on (and journey 6b's likewise, if it does the same).
- The leftover E2E drafts on staging are deleted.

**Done when:** the journey's tidy-up waits for the delete, staging has no leftover E2E drafts, and the next staging deploys' Browser smoke is green.