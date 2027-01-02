---
id: 01MBATX47G2ZWZNGKAEJBDTNEG
created: 2027-01-02T09:15:17.104009Z
updated: 2027-01-02T12:56:40.470617Z
type: task
title: Production's API ran out of memory while the Inventory lists were being read
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2847
sprint: st5307n
assignee: steve
label:
- bug
priority: medium
task_status: active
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