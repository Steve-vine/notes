---
id: 01M8MPW355AY4CVD377JNZGH9Q
created: 2026-11-29T22:30:07.781213Z
updated: 2026-11-29T22:30:15.254465Z
type: task
title: A workflow's "Unsaved changes" pill sits on the line above the title, beside its ID and status, so making a change never wraps the title or moves the page down
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2301
sprint: sx39tkg
assignee: steve
label:
- bug
priority: high
task_status: active
---
**Independent** (screen only). Steve, 29 Nov, testing sprint 135 on staging 6a4d47c8c (against COM-2288).

## What's wrong
As soon as a change is made, the orange **Unsaved changes** pill appears after the title. On a longer name it overflows the line, so the title wraps and the whole page, canvas included, moves down a line.

## What people see
- **Unsaved changes moves to the line above the title**, after the ID and status: "WFL-3 · Disabled · **Unsaved changes**". That line has room to spare, so the pill appearing or going never changes the title's width, and nothing below it moves.
- The **V3** version pill stays after the name. It is there from the moment the page opens, so it never shifts anything.
- Everything else is as before: the pill shows only while there are unsaved changes, and Discard changes and Save behave as they do now.

**Done when:** on staging, changing a block on WFL-3 (whose name is long) shows Unsaved changes beside "WFL-3 · Disabled" without the title wrapping or the canvas moving.