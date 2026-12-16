---
id: 01M9XW0GPAQ4TEB07S7XGMKZZA
created: 2026-12-15T22:08:47.306445Z
updated: 2026-12-16T02:31:31.847041Z
type: task
title: 'Discovered ▸ Software: searching for the name as shown ("SQL Server 2017") finds nothing, because the version isn''t searched'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2568
sprint: szastez
comments:
- id: 01M9Y127VCPK1NN0HD0SH9T80Q
  author: Steve Vine
  at: 2026-12-15T23:37:06.668427Z
  text: |-
    Done — merged in PR #2556 (27c60c1dd). Not on staging yet; it goes with the rest of the sprint.

    What people see
    - Discovered ▸ Software now finds a name typed as the screen shows it: "SQL Server 2017", "sql server 2017", ".NET 8". The edition shown after a name counts too ("Windows Server 2019 Datacenter").
    - Part of a name still works ("SQL", "2017", "Server 2017"); case and extra spaces don't matter.
    - Works in Awaiting decision, In Inventory, Discarded and "On this asset", and in Polaris's search of discovered software. The link from an asset's Software tab still lands.
    - Searching doesn't change a row's counts (technology assets, servers, devices).

    The other two searches
    - The Software register's own search already matched the full shown name, so nothing to change there.
    - Devices ▸ Installed software search matches name and publisher; the version is its own column, so "Datadog Agent 7" won't find a device's "Datadog Agent". Left as it is — a small change if you'd like the version included.

    Checks: a new test against a real database covers name + version, case, part of a name, a version alone, the edition, the other views and Polaris's search (it fails on the old code); the unit suite, lint and type checks pass; CI green.
- id: 01M9YB1KR79622KFPQ7AMKNKJ3
  author: Steve Vine
  at: 2026-12-16T02:31:31.846767Z
  text: |-
    Pre-UAT on staging afa60011d (E2E Test Company): **Passed.**
    Discovered ▸ Software search now matches name and version together:
    - "7-Zip 23" finds only 7-Zip 23;
    - "7-Zip" finds both 19 and 23;
    - "Google Chrome 131" finds Chrome 131;
    - "Chrome 999" finds nothing.
    On production, "SQL Server 2017" should now find it.
    Screenshot: ~/compass-uat/sprint-141/COM-2568/
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Found by Steve testing Technology Assets, 15 Dec 2026.

## What's wrong
MPWXDataWH (AST-14)'s Software tab shows **SQL Server 2017**, "Not in the Software register". Steve searched Discovered ▸ Software for it and found nothing.

It is there: awaiting a decision, type Database, found by the directory, on 4 technology assets, extended support to 12 Oct 2027. But the search box only matches a piece of software's **name** ("SQL Server") and publisher. It doesn't match the major version that's shown after the name. So:
- "SQL Server 2017" → nothing (checked on production 15 Dec)
- "SQL Server" → SQL Server 2012, 2016, 2017, 2019, 2022

The same happens with anything whose version is shown as part of its name: ".NET 8", "Windows Server 2019", "Datadog Agent 7", "osquery 5".

(The link from the asset's Software tab works, because it searches by the bare name on that asset. Typing what you see doesn't.)

## What people see
- Typing the name **as the screen shows it** finds it: "SQL Server 2017", "sql server 2017", ".NET 8", "Datadog Agent 7".
- Part of it still works: "SQL", "2017", "Server 2017".
- The same in the In Inventory and Discarded views, the "On this asset" view, and Polaris's search of discovered software.
- The asset's Software tab link carries on working.

## Done when
- [ ] On production, searching Discovered ▸ Software for "SQL Server 2017" shows SQL Server 2017 (4 technology assets), and "SQL Server 2017 Batch Parser 14" etc. too, as they also contain the words.
- [ ] ".NET 8" finds .NET 8; "2017" finds every 2017 item.
- [ ] Polaris (inventory_list_software_suggestions with search "SQL Server 2017") finds it.
- [ ] Tests: name + version, case, part of a name, a version on its own.

## Notes
- **Independent** (no API shape change, no migration).
- Code: `core/discovery/software_view.py` `_grouped`: `q` matches `lower(name)`, `lower(publisher)` and `key`. Add a match on the name as displayed (name and major version together, the same words `display_name` builds), e.g. `lower(name || ' ' || major_version)`. The key (`kind:name:version`, hyphenated) never matches typed text with spaces.
- Check the Software register's own search and the Devices "software on this device" search for the same gap while there.
