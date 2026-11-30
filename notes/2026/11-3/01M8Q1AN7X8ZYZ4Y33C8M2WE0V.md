---
id: 01M8Q1AN7X8ZYZ4Y33C8M2WE0V
created: 2026-11-30T20:11:19.677699Z
updated: 2026-11-30T20:45:56.418738Z
type: task
title: Switching a custom check on changes its page's Delete to Archive straight away, without leaving the page
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2325
sprint: sx39tkg
comments:
- id: 01M8Q3A0FFM20H6NF28XGES9KG
  author: Steve Vine
  at: 2026-11-30T20:45:55.567113Z
  text: |-
    Built: PR #2336, merged to main (cf0f9eeb5). Saving the For-company panel now also refreshes the check, so its page shows Archive at once.

    Pre-UAT: Passed (staging cf0f9eeb5, E2E Admin A, E2E Test Company).
    - Created CHC-33 "E2E pre-UAT 30 Nov COM-2325", tried it on srv-rig-ubuntu (Pass, nothing came back) and saved it: Saved, OFF, offering Delete.
    - Switched it on in the For E2E Test Company panel and pressed Save: the header changed to Saved / ON for E2E Test Company and the button changed from Delete to Archive straight away, without leaving the page.
    - Archived it afterwards ("pre-UAT clean-up (COM-2325)"); the window named E2E Test Company as switched on. It's Off for every company.
    Screenshot: ~/compass-uat/sprint-135/COM-2325/01-archive-after-switch-on.png
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Independent** (screen only). Found in the pre-UAT pass of COM-2323, 30 Nov.

## What's wrong
On a saved custom check that has never been switched on, switching it on in its **For *company*** panel and pressing Save updates the header to Saved / ON, but the button still says **Delete**. It only changes to **Archive** after leaving the page and opening it again. Compass would still refuse the delete (a check that has been switched on can't be deleted), so nothing could be lost, but the button is wrong.

## What people see
Saving the For-company panel brings the check's page up to date at once: once a check has been switched on, its page offers **Archive**, not Delete.

**Done when:** on staging, as E2E Admin A in E2E Test Company, a saved, never-used custom check offers Delete; switching it on and saving changes the button to Archive without leaving the page.