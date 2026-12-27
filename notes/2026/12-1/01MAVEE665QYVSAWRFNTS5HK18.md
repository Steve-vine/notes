---
id: 01MAVEE665QYVSAWRFNTS5HK18
created: 2026-12-27T09:48:48.197859Z
updated: 2026-12-27T13:20:38.440213Z
type: task
title: An advisory's range is never Confirmed on a borrowed fix, a dropped "all versions" range or another product's numbers
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2736
sprint: shmmcvn
comments:
- id: 01MAVK261E7WX79A3TVW4W0RWA
  author: Steve Vine
  at: 2026-12-27T11:09:37.709981Z
  text: |-
    PR #2727 (https://github.com/RootCause-IT/compass/pull/2727), auto-merge on. Independent: no migration, no HTTP API change.

    - D1: an inferred finding takes its fix only from a range that includes the installed version. "100.0.4896.60 and later" at 149 is Confirmed with no fix yet, so it isn't raised or counted. It no longer borrows "before 72.0.3626.121".
    - D2: "all versions" beside other ranges is no longer dropped. A version past the other ranges is Possible, "all versions".
    - D3, in the version table only: an advisory's Chrome or Edge version reads only in the browser's own numbering (a major of up to three digits, then up to three numbers: "140", "140.0", "149.0.7827.201"). A ChromeOS build such as 16093.57.0 is Possible, "can't compare", never Confirmed. A machine's own version reads as before.
    - Polaris's preview now lists each product's findings by version, with "other versions" for the rest, beside the versions on most machines.
    - Pure tests cover the four Done-when cases, and the benchmark has new cases and passes. Locally the unit suite and the related integration files are green.
- id: 01MAVTHMW3S83M8PRGG8ZH10PX
  author: Steve Vine
  at: 2026-12-27T13:20:24.451312Z
  text: |-
    Pre-UAT on staging 25d06520a (deploy, smoke check and Browser smoke green), E2E Test Company — **Passed**.
    - Benchmark: 217 cases, no breaks (includes this task's 5 version + 4 judgement cases).
    - Inferred-findings preview (Polaris): each product row now has its findings by version with the reason in screen words (e.g. Chrome 131.0.6778.140: "134,541 Confirmed: the advisory's affected versions include it"; Microsoft 365 Apps: "299 Possible: all versions" — D2 now shows instead of dropping). "Confirmed with no fix yet, so not raised": 28 (D1: no borrowed fix).
    - D3 spot check: Edge 158.0.4370.45 Confirmed for CVE-2026-141685 comes from Microsoft's own Edge range "before 158.0.4370.61" (fix 158.0.4370.61), not Chrome's numbering — correct. E2E has no ChromeOS-numbered rows, so the "can't compare" path is covered by the tests and benchmark only.
    After release: Moneypenny's preview shows the by-version breakdown for Chrome.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Found 27 Dec 2026** while checking Moneypenny's inferred-findings preview, which would raise 234,878 Chrome findings on 60 machines.
- That figure turned out to be **genuine**. The Security Feed holds 5,101 Chrome advisories from the last 12 months, and those 60 laptops run Chrome 125–158.
- CVE-2019-5786 ("before 72") is correctly Not affected everywhere. CVE-2025-13107 ("before 140") is Confirmed on exactly the 13 machines below 140.

Reading the judging code (`core/security_feed/inference.py`, `data/software_versions.toml`) turned up three latent defects, each checked by running `inference.judge` on real records. Each breaks ADR 0203's rule that an unstated or unreadable range is never Confirmed.

**D1: a fix is borrowed from a range that doesn't apply** (inference.py ~665 `fixed = _fixes(taking) or every_fix`, and ~678).
- A range that takes the version in but states no fix ("X and later": NVD start-only, Polaris "introduced", OSV `introduced: "0"`) is Confirmed, then takes its fix from the advisory's *other* ranges.
- Example: `[{"introduced":"100.0.4896.60"},{"fixed":"72.0.3626.121"}]` at 149 gives Confirmed, fixed 72.0.3626.121, which is older than what's installed. Because it now has a fix, it is raised.
- **Fix:** a fix counts only if it comes from a range that takes the version in. If none states one, `fixed=()`: no fix yet, never raised.

**D2: an "all versions" range is silently dropped** (inference.py ~492–496 keeps only ranges with bounds).
- `[{"raw":"all versions"},{"fixed":"72.0.3626.121"}]` gives Not affected.
- **Fix:** if an unbounded range is present and nothing takes the version in, return Possible "all versions", as an unreadable range already does (~650).

**D3: another product's numbers are trusted as Chrome's or Edge's.**
- `[{"fixed":"16093.57.0"}]` (a ChromeOS build) at Chrome 149 gives Confirmed.
- Chrome's and Edge's version rules read advisory versions as written, all on line "current" (software_versions.toml ~101–104). So any range that takes the version in is Confirmed, which is also why Chrome shows 0 Possible.
- **Fix (configuration):** `when` patterns on the Chrome and Edge advisory rules for their own four-part shape. Anything else reads "can't compare", which is Possible.

**Also:** the preview's product row names only the three versions with the most machines (inferred.py ~749). That hid that most of the Chrome findings sit on machines running much older versions. The Polaris preview could include the per-version breakdown it already computes (`by_version`, inferred.py ~666–704), including "other versions". If this changes the tool's output, the task is on the chain.

**Done when**
- Pure tests on `inference.judge` with the shared table:
  - 149.0.7827.201 against `[{"fixed":"72.0.3626.121"}]` plus a catalogue entry with no versions gives no finding;
  - `[{"introduced":X},{"fixed":older}]` past the fix gives `fixed == ()` and isn't counted;
  - `[{"raw":"all versions"},{"fixed":older}]` gives Possible "all versions";
  - a range in another product's numbering gives Possible "can't compare", never Confirmed.
- The software benchmark still passes.
- No migration. Note in the PR whether it's independent.