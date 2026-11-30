---
id: 01M8Q63S4GFGP87MEZ5JKCZBZX
created: 2026-11-30T21:34:57.168205Z
updated: 2026-11-30T22:59:27.650193Z
type: task
title: Esc closes Polaris's conversation list, even while its list button has the focus
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2327
sprint: sx39tkg
assignee: steve
label:
- bug
priority: low
task_status: active
---
**Independent** (screen only). Noticed in the pre-UAT pass of COM-2318, 30 Nov.

## What's wrong
Opening Polaris's conversation history (the list button on its status bar) and pressing Esc does nothing while the focus is still on that button. A click elsewhere does close it.

## What people see
Esc closes the conversation list wherever the focus is inside it or on its button, and the focus goes back to the list button. Esc then works as it does now (it doesn't close the whole Polaris window at the same press).

**Done when:** on staging, as E2E Admin A, opening the conversation list and pressing Esc straight away closes it, with the focus back on the list button; a second Esc behaves as Esc does today.