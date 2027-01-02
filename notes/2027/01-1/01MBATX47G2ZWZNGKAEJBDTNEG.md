---
id: 01MBATX47G2ZWZNGKAEJBDTNEG
created: 2027-01-02T09:15:17.104009Z
updated: 2027-01-02T14:13:32.686831Z
type: task
title: Production's API ran out of memory while the Inventory lists were being read
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2847
sprint: st5307n
comments:
- id: 01MBBAGX6YK8JEPNCPS56M0HEX
  author: Steve Vine
  at: 2027-01-02T13:48:13.918062Z
  text: |-
    Merged to main in PR #2824. Not on staging or production yet.

    Cause: every heavy read in the minutes before the 1 January stop came from Polaris. To answer about one device it read the whole Devices list (about 2,100 devices, 15 MB), often several at once. The same pattern was seen again on 2 January on 0.74.0.

    Fix: Polaris asks only for the devices it needs, with the same matching rules and wording. The Devices screen still reads the whole list, but each device is written out as it is built instead of all being held twice.

    Extra memory at peak, measured in a separate process on staging (2,115 devices):
    - Whole list: 173 MB before, 83 MB after
    - Three whole lists at once: 292 MB before, 118 MB after
    - One device: 43 MB at most after (before, it was the whole list)
    - Six one-device questions at once: 160 MB after (no before figure)

    Other lists (technology assets, software, products, figures): about nothing extra, so not the cause. Inventory summary was not measured.
    Agreement figure on Vulnerabilities: a smaller contributor, 127 to 165 MB a read. Not changed.
    The malloc setting from COM-1457 is still in place.
    No higher memory limit is proposed on these figures. Whether production stays well under its limit can only be confirmed once this is released.

    Note: one measurement (the old whole list, eight at once) ran the staging API out of memory at 13:12 on 2 January. It restarted by itself.

    To check: ask Polaris which patches a named laptop is missing, and for the laptops that are not compliant; open Inventory > Devices and filter it. Answers should be as before.
- id: 01MBBBZ8CEG6AFTQV9QKPN0P8J
  author: Steve Vine
  at: 2027-01-02T14:13:32.686606Z
  text: |-
    On staging (7dc9c3ce2) since 2 January, browser smoke 44 of 44.

    Checked through Polaris on staging, in Test Company: one device by its reference; the unknown-name and unknown-source messages read as they should; a filtered list (not compliant, patches overdue, no EDR) was returned.

    Still for Steve: open Inventory > Devices and try the filters, and ask Polaris about a laptop you know.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
## Why

On 1 Jan 2027 at 12:04 GMT, on 0.73.0, one copy of production's API ran out of memory (limit 3 GiB) and restarted in under a minute. Anything it was answering at that moment failed.

## What is known

- **Memory:** about 2.0 GB at 11:54, 2.3 GB at 11:55, 2.5 GB at 12:00 and 3.0 GB by 12:04, when it was stopped.
- **Slow requests in the last five minutes (11:59 to 12:04), each holding a database connection for more than a few seconds:**
  - Devices list: 20, the longest 27.6 s
  - Code and images list: 19, the longest 42.8 s
  - Software assets: 6, the longest 9.5 s
  - Discovered software: 4, the longest 30.6 s
  - Security Feed products: 3, the longest 41.1 s
- **Who was asking:** Polaris was making several hundred requests between 11:52 and 12:09, so these may be its reads. Not confirmed.
- **After the restart:** memory settled at about 2.3 GB (71% of the limit) and stayed there until the 0.74.0 upgrade on 2 Jan at 08:17.

## Not known

- Which request used the memory. These lists are the suspects, not the proven cause.
- Whether 0.74.0 changes anything. It altered several Inventory lists.

## Done when

- The requests that use the memory are known from a measurement, on data the size of production's.
- Those reads hold only the page they return, or are shown not to be the cause.
- Several of these lists read at once, by people or by Polaris, don't take the API near its limit.
- If the real answer is a higher limit, that is put to Steve with the figures.

## Related

- Earlier API memory work: COM-1457 (memory pools) and COM-2617 (two processes, 3 GiB). Check the COM-1457 setting is still in place first.
- COM-2768 and COM-2775 are about the workers, not the API.