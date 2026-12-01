---
id: 01M8SNRPMDQDNG8EJN9MZ5CQED
created: 2026-12-01T20:47:00.237078Z
updated: 2026-12-01T20:47:02.106771Z
type: task
title: Automation ▸ Scripts hides retired scripts by default and gets a search, filters and sortable columns, like other Compass lists
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2356
sprint: s5b5ggc
assignee: steve
label:
- improvement
priority: medium
task_status: backlog
---
**Independent** (screen only: the list already returns every script, so no API change or migration). Steve, 1 Dec, testing production.

## Why
A script can't be deleted, only retired (and restored), so its runs and history stay. That's fine. But **Automation ▸ Scripts** is one flat table by name, with no search, no filters and no sorting. Retired scripts sit among the live ones and the list only grows. The table was left without sorting because it was "by name, and a short list", which no longer holds.

## What people see
- **Retired scripts are hidden by default.** A **Status** filter offers Published, Draft and Retired, with counts. The default is everything except Retired, and "Retired (n)" is one click away. A retired script still opens from a workflow, a run or a link, as now.
- **Search** by name or description.
- **Filters**, as on other Compass lists: **Runs against** (the action integration, or Not chosen), **Language**, **Owner**, and **Unpublished changes** (published scripts with changes not yet published).
- **Every column sorts**: Script, Runs against, Published (Draft, then by version, Retired last), Owner. It's by name until someone chooses otherwise.
- Filters, search and sort live in the page address, so a filtered list can be shared and survives a refresh, as on other lists.
- When the filters hide everything, the list says so ("No script matches these filters") with **Clear filters**, rather than "No script has been written yet".

## Technical (for the PR)
`scripts/ScriptsPage.tsx`: drop the `no-sort-table` opt-out and use `SortableTh`. Use the kit `FilterBar`/`FilterButton`/`QuickChips` with `useQueryState` (COM-792). Filter on screen over `useScripts()`. Keep the screen-conventions test green.

**Done when:** on staging, as E2E Admin A in E2E Test Company, with at least one published, one draft and one retired script: the list opens without the retired one and shows its count; choosing Retired shows it; search, each filter and each column sort work and survive a refresh; an empty filtered list offers Clear filters; and vitests cover the default, a filter and a sort.