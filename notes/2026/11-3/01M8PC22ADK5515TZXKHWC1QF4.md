---
id: 01M8PC22ADK5515TZXKHWC1QF4
created: 2026-11-30T13:59:38.061666Z
updated: 2026-11-30T20:14:42.447598Z
type: task
title: In Polaris's conversation history the bin icon (and Delete/Cancel) sit clear of the scroll bar, not under it
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2318
sprint: sx39tkg
comments:
- id: 01M8PNPW98KFM43BGTTDW2SF12
  author: Steve Vine
  at: 2026-11-30T16:48:17.192489Z
  text: |-
    Built: PR #2328, merged to main (67e002c57).

    What people now see: when the conversation history is long enough to scroll, the scroll bar has its own strip. Each row's bin, and Delete/Cancel while confirming, sits just left of it and is fully visible. A short list that doesn't scroll looks exactly as before. Titles, hover and dates are unchanged, and no sideways scroll bar can appear.
- id: 01M8Q1G7BQGQZG216EVDJSJ8Y3
  author: Steve Vine
  at: 2026-11-30T20:14:22.071501Z
  text: |-
    Pre-UAT: Passed (staging ed8bc253f).
    - E2E Admin A (53 conversations, the list scrolls): every bin ends where the scroll bar starts, none overlap it. The confirm row's Delete and Cancel also sit clear of it (cancelled).
    - E2E Admin B with one test chat (short list): no empty strip, the bin sits flush at the right. Deleted that test chat afterwards.
    Small thing noticed (not part of this task): Esc doesn't close the conversation list while focus is on its list button; a click elsewhere does.
    Screenshots: ~/compass-uat/sprint-135/COM-2318/
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Independent** (screen only). Steve, 30 Nov: deleting chats from Polaris's conversation history (the list button on Polaris's status bar), the bin icon at the end of each row is under the scroll bar on the right, so it's awkward to see and to click.

## What people see
- When the list is long enough to scroll, the scroll bar has its own strip on the right. Each row's **bin icon** sits just to the left of that strip, fully visible, with a small gap between them.
- The same goes for the **Delete** and **Cancel** buttons that replace a row's bin while you confirm a delete.
- When the list is short and doesn't scroll, the rows look as they do now: no empty strip down the right.
- Hovering a row, clicking its title to open the conversation, and the dates are unchanged.

**Done when:** on staging, as E2E Admin A with enough conversations to scroll the history (at least ten), every row's bin icon is clear of the scroll bar and clicking it asks to confirm; the confirm row's Delete and Cancel are clear of it too; and with only two or three conversations the list looks as it does today.