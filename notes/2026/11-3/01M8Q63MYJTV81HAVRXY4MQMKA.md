---
id: 01M8Q63MYJTV81HAVRXY4MQMKA
created: 2026-11-30T21:34:52.882503Z
updated: 2026-12-01T00:27:00.230501Z
type: task
title: With the New request picker open, Polaris's status bar names the screen once, not "Requests · Requests · Requests"
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2326
sprint: sx39tkg
comments:
- id: 01M8QC3JBSHYWFMQ6Z8T3XD1MB
  author: Steve Vine
  at: 2026-11-30T23:19:41.689513Z
  text: |-
    Built: PR #2338, on auto-merge (screen only).

    What people now see: on Access Control ▸ Requests with the New request picker open, the status bar reads "Company · Access Control ▸ Requests · New request". The rule is general: a part that repeats the one just before it is left out, wherever it comes from. What Polaris is told with each message is unchanged.

    The workflow builder's Add picker reads "Company · Automation ▸ Workflow · <its name> · Workflow · Add a block": the second "Workflow" is the open tab (Workflow, Runs or Versions), with the workflow's name between them, so it stays. If you'd rather any earlier repeat dropped too, that's a one-line change.
- id: 01M8QFYGR97GJDP5FCFD870GZT
  author: Steve Vine
  at: 2026-12-01T00:26:50.505469Z
  text: |-
    Pre-UAT: Passed (staging f301f597e, E2E Admin A).
    - Access Control ▸ Requests: the status bar reads "E2E Test Company · Access Control ▸ Requests"; with the New request picker open, "E2E Test Company · Access Control ▸ Requests · New request" ("Requests" once). Closed the picker without raising anything.
    - Workflow builder Add picker: "E2E Test Company · Automation ▸ Workflow · <workflow name> · Workflow · Add a block": "Workflow" twice, from the trail and the tab, with the name between, as noted in the build comment.
    Screenshots: ~/compass-uat/sprint-135/COM-2326/
assignee: steve
label:
- bug
priority: low
task_status: review
---
**Independent** (screen only). Noticed in the pre-UAT pass of COM-2315, 30 Nov.

## What's wrong
On Access Control ▸ Requests with the New request picker open, Polaris's status bar (where it says what it can see) reads "Access Control ▸ Requests · Requests · Requests · New request". "Requests" appears three times.

## What people see
The status bar says where you are once, then what's open: e.g. "Access Control ▸ Requests · New request". The same holds for any other screen whose tab and picker or window would repeat a name.

**Done when:** on staging, as E2E Admin A in E2E Test Company, opening the New request picker on Access Control ▸ Requests shows "Requests" once in Polaris's status bar, and the workflow builder's Add picker reads just as sensibly.