---
id: 01M8MHQRZ55RTC0DZN8GE55V07
created: 2026-11-29T21:00:23.397737Z
updated: 2026-11-29T22:14:00.319706Z
type: task
title: 'The Browser smoke''s Workflows walk follows the new builder: it names the workflow before choosing Blank, expects an empty canvas, and adds blocks through + Add''s picker'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2293
sprint: sx39tkg
comments:
- id: 01M8MNYHBJ3BNR0YG9E24QEZ0A
  author: Steve Vine
  at: 2026-11-29T22:13:59.282398Z
  text: |-
    Built: PR #2302, merged to main (8607e40db), with a follow-up commit choosing the picker's group by its attribute (the security scan blocks building a regular expression from a variable).

    The Browser smoke's Workflows walk now names the workflow, chooses Blank, expects no blocks, and adds Triggers ▸ Evidence collected then Conditions ▸ The evidence's status through + Add's picker. Then it tests, cancels and discards. Nothing is saved.

    Pre-UAT: Passed.
    - Before merging, I ran Admin A's slice 3/3 and Assessor's slice 2/3 from the branch against staging: both passed.
    - The Browser smoke on staging 8607e40db (run 46312612348) passed: 13 journeys and all 42 screen checks, Workflows included for every account.
assignee: steve
label:
- bug
priority: high
task_status: review
---
**Independent** (test only). A fix-forward from this sprint. Found by Sprint 133's Browser smoke on staging f43cf7041 (run 46306503064, 29 Nov): 3 failed, 39 passed. All three failures are `screens.spec.ts › every screen opens for … › Workflows` (Admin A, Assessor), at `app/e2e/src/crawl.ts` crawlWorkflows: `[data-workflow-block]` count 1 expected, 0 found.

## What's wrong
The walk still follows the old New workflow flow:
- It clicks **Blank** without a name, which since COM-2288 asks for one ("Name it to start") and goes no further.
- It expects a trigger box on a blank canvas, which since COM-2287 starts empty.
- It adds a block from the palette ("Add check that: …"), which COM-2287 replaced with + Add's picker.

Compass itself is behaving as designed; only the walk is out of date.

## Fix
In crawlWorkflows:
- type a name in **Name**;
- choose **Blank**;
- expect **no** blocks;
- open **+ Add**, choose **Triggers ▸ Evidence collected** and expect one block;
- open **+ Add**, choose **Conditions ▸ The evidence's status** and expect two blocks, with the settings panel showing;
- then test, Cancel and Discard as before.

Nothing is saved, as before.

**Done when:** the Browser smoke on staging passes the Workflows screen for every account.