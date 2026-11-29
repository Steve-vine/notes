---
id: 01M8MHQRZ55RTC0DZN8GE55V07
created: 2026-11-29T21:00:23.397737Z
updated: 2026-11-29T21:00:30.554722Z
type: task
title: 'The Browser smoke''s Workflows walk follows the new builder: it names the workflow before choosing Blank, expects an empty canvas, and adds blocks through + Add''s picker'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2293
sprint: sx39tkg
assignee: steve
label:
- bug
priority: high
task_status: active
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