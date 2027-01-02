---
id: 01MBATEHBHT1C6TYA7TEP2SRD0
created: 2027-01-02T09:07:19.025479Z
updated: 2027-01-02T11:41:35.987906Z
type: task
title: 'Inventory ▸ Overview: mark on Missing patches over time where the way of counting changed'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2844
sprint: svc4rgm
comments:
- id: 01MBB05B8NRGY7GZKVPQABC3NB
  author: Steve Vine
  at: 2027-01-02T10:47:09.333364Z
  text: |-
    Done in PR #2817, merged to main 2 Jan 2027 (not yet on staging).

    Missing patches over time draws a line at the first day devices' own Windows builds were checked, named "Windows builds checked too", and the note under the graph says that earlier days count fewer. It shows for Devices and for All, not for Servers alone. Each company's day is worked out from its own history, and there is no mark where every kept day was counted the same way. Polaris says the same. Past days' figures are unchanged, and so is Known vulnerabilities over time.
- id: 01MBB391BKSBZB66K0VAXMEM7Z
  author: Steve Vine
  at: 2027-01-02T11:41:35.987732Z
  text: |-
    Pre-UAT on staging (28e87d0a5), E2E Test Company: **Passed**

    - Missing patches over time has a line marked "Windows builds checked too" at 1 Jan 2027, and the note under the graph says earlier days count fewer.
    - The mark shows for All and for Devices, and not for Servers alone. Its label is clear of the lines.

    Screenshot: ~/compass-uat/svc4rgm/COM-2844/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Found checking production's Inventory ▸ Overview, 2 Jan 2027 (v0.74.0).

## What's wrong
The graph goes from about 430 missing patches on 1 January to 674 on 2 January. Most of that isn't patching getting worse: v0.74.0 began comparing each device's own Windows build with Microsoft's updates (COM-2826), so patches no tool had listed are now counted. Devices' rated patches went from 396 to 635. Earlier days weren't recounted for devices, and nothing on the screen says so.

## To do
Mark the day on the graph, with a short note: from this day, devices' own Windows builds are checked too, so earlier days count fewer. Show it for Devices and for both together, not for Servers alone. Polaris says the same when asked about the trend.

## Know before
- The day differs by installation: it is the first one counted with build checks, not a fixed date.
- Servers' history was recounted (COM-2797), so their line has no such step.
- Earlier device days can't be recounted from what is kept: only each day's totals are.
- The graph's drawing is shared with Vulnerabilities ▸ Overview's Known vulnerabilities over time, which must not change.
- COM-2841 changes the same graph, so do the two together.

## Done when
- Production's graph marks 2 January 2027 with the reason.
- Servers alone shows no mark, and Known vulnerabilities over time looks as it did.