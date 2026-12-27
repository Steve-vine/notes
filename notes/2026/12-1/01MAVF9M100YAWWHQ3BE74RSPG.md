---
id: 01MAVF9M100YAWWHQ3BE74RSPG
created: 2026-12-27T10:03:47.104099Z
updated: 2026-12-27T13:20:39.429452Z
type: task
title: A Windows Server advisory row for one release applies only to servers on that release
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2737
sprint: shmmcvn
comments:
- id: 01MAVN5MPY47HVYRYAZQ3V3VAJ
  author: Steve Vine
  at: 2026-12-27T11:46:28.190076Z
  text: |-
    PR #2728 (auto-merge on): https://github.com/RootCause-IT/compass/pull/2728

    Point 1, built: an advisory row filed under one Windows Server release's Security Feed name (windows_server_2016, _2019, and so on) now applies only to servers on that release. Servers on other releases aren't affected by it. A server whose release can't be read is still judged by every row, as before. This is configuration: the version table gets a rule for the source "feed name" saying which release line each name means. The shared table says it for Windows Server. A company can add its own rules for its own products. The rule works by product, so Moneypenny's own copy of Windows Server picks it up as it is: nothing to re-save after release. Independent: no migration, no API or Polaris tool change. Benchmark cases added; benchmark passes.

    Point 2, investigated, not built:
    - Version match isn't recorded as coverage. Inference leaves the OS to Version match through the map's exact_on = ["server"] setting instead.
    - A company's own copy of a product loses exact_on (and one_copy). COM-2729's feed-name change makes such a copy, and so does the software move when it adds a feed name. Moneypenny's Windows Server is one, which is why the preview counts Windows Server on servers at all. With exact_on in force, the 198,114 would all be left to Version match.
    - Recommended follow-up task: a company copy keeps the shared product's exact_on and one_copy. Small change, no migration. The same bug hits company copies of Chrome and Edge (one_copy, COM-2700).
- id: 01MAVTHRANVGVZJWWQ6R6NTX29
  author: Steve Vine
  at: 2026-12-27T13:20:27.98894Z
  text: |-
    Pre-UAT on staging 25d06520a (deploy, smoke check and Browser smoke green), E2E Test Company — **Passed as far as staging allows**.
    - Benchmark: 217 cases, no breaks, including the two new cases (a 2019 "all versions" row is Possible on a 2019 server and not affected on a 2022 server).
    - Couldn't check on staging: E2E has no reporting Windows Server (its only one, mpwxautomate, hasn't reported since 30 Nov), so the preview has no Windows Server row.
    - Point 2 (investigated, not built) found the real cause of the 198,114: a company's own copy of Windows Server lost the "leave servers to Version match" setting → logged and fixed as COM-2739 (also on this staging build).
    After release: rerun Moneypenny's preview — Windows Server on servers should be gone (COM-2739), and Zerologon on no 2022/2025 server.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Found on production, 27 Dec 2026 (Moneypenny inferred-findings preview).** Windows Server would raise **198,114 Possible** findings on 48 servers, about 4,100 per server.
- Taking off two wrong Security Feed names (Windows 10 1507, Windows Server 2003; Steve agreed, done the same day) only removed about 2,000.
- **Example:** CVE-2020-1472 (Zerologon, 2020) reads *Possible: all versions* on **every** server, including Windows Server 2022 (20348) and 2025 (26100), which it never affected.

**Cause (to confirm in code).**
- One product, `microsoft/windows-server`, is filed under every release's Security Feed name: `windows_server_2012_r2`, `_2016`, `_2019`, `_2022`, `_2025`.
- Older NVD records name a release with no version (`cpe:…:windows_server_2019:-`), stored as "all versions".
- The release named by the Security Feed name is lost when the row is matched to the product. So a row for 2016 or 2019 is judged against servers on every release and reads Possible "all versions" on each.
- Compounded by every Windows CVE NVD has back to 2018 (backfilled on 19–20 Dec).

**What changes**
1. **A row keeps the release its Security Feed name names.** When a product's version table gives release lines (Windows Server's give 2012 R2 / 2016 / 2019 / 2022 / 2025), a row filed under `windows_server_2019` applies only to machines on line 2019. The other machines are Not affected by that row: it says nothing about them.
   - This must be configuration, not code that knows Windows (ADR 0147 §9 spirit, ADR 0203 §… "rules, never code"). For example, a product's feed name can carry the release line it means: `{name = "microsoft:windows_server_2019", line = "2019"}`. Check how COM-2729's per-company feed names are stored, and whether a migration is needed.
2. **Investigate, and report before building:**
   - Windows Server's own builds are already judged exactly against Microsoft's fixed builds (ADR 0188 Version match, `security_feed_who_is_exposed`).
   - Find out whether that check is recorded as *coverage* of the Windows OS on those servers (ADR 0203 §coverage). If it is, inference shouldn't add Possible for the OS there at all. If it isn't, say whether recording it is configuration, then do it or leave it for a person.

**Done when**
- A test: a row "all versions" under a Security Feed name for line 2019 gives Possible on a 2019 server and nothing on a 2022 server.
- After release, Moneypenny's preview shows Windows Server Possible falling by most of the 198,114. Zerologon is not Possible on any 2022/2025 server.
- The software benchmark still passes.
- Note in the PR whether it's on the chain (a migration or a tool output change).