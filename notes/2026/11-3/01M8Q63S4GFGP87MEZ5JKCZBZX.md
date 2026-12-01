---
id: 01M8Q63S4GFGP87MEZ5JKCZBZX
created: 2026-11-30T21:34:57.168205Z
updated: 2026-12-01T00:27:01.27725Z
type: task
title: Esc closes Polaris's conversation list, even while its list button has the focus
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2327
sprint: sx39tkg
comments:
- id: 01M8QC3M8RM3F9J01YFC1N6SDT
  author: Steve Vine
  at: 2026-11-30T23:19:43.640043Z
  text: |-
    Built: PR #2340, on auto-merge (screen only).

    What people now see: Esc closes the conversation list whether the cursor is in the list or on its button, and the cursor goes back to the list button. That same press doesn't close the Polaris window; the next Esc closes it, as today. Picking a conversation still puts the cursor in the Ask box (COM-2320 unchanged).

    Small thing: a second Esc pressed within about 150 ms, while the list is still fading out, does nothing.
- id: 01M8QFYJJ3BA9MFD0JQZ68FDGS
  author: Steve Vine
  at: 2026-12-01T00:26:52.35497Z
  text: |-
    Pre-UAT: Passed (staging f301f597e, E2E Admin A).
    - Opened Polaris, opened its conversation list (7 conversations), pressed Esc straight away: the list closed, the list button kept the focus, the Polaris window stayed open.
    - A second Esc closed the Polaris window.
    Screenshots: ~/compass-uat/sprint-135/COM-2327/
assignee: steve
label:
- bug
priority: low
task_status: review
---
**Independent** (screen only). Noticed in the pre-UAT pass of COM-2318, 30 Nov.

## What's wrong
Opening Polaris's conversation history (the list button on its status bar) and pressing Esc does nothing while the focus is still on that button. A click elsewhere does close it.

## What people see
Esc closes the conversation list wherever the focus is inside it or on its button, and the focus goes back to the list button. Esc then works as it does now (it doesn't close the whole Polaris window at the same press).

**Done when:** on staging, as E2E Admin A, opening the conversation list and pressing Esc straight away closes it, with the focus back on the list button; a second Esc behaves as Esc does today.