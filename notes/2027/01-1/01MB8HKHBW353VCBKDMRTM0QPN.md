---
id: 01MB8HKHBW353VCBKDMRTM0QPN
created: 2027-01-01T11:54:16.828142Z
updated: 2027-01-01T20:04:40.01564Z
type: task
title: 'Known exploited judges each Windows server by its own release only: a fully patched Windows Server 2022 is told to install Windows Server 2025 builds'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2813
sprint: svc4rgm
comments:
- id: 01MB8Q72TWMPVJHVS6JJXHWEP5
  author: Steve Vine
  at: 2027-01-01T13:32:20.188314Z
  text: |-
    Merged in #2773.

    What changed
    - A server's Windows Server is checked only against its own release's security advisories. A fully patched 2022 server is no longer told it lacks 2025's patch.
    - Entries raised this way close by themselves on the next read as Compass's own False positive ("Closed: Windows Server 10.0.20348.x isn't affected"). They count in no fixed figure.
    - Entries that had really been fixed in December and were then reopened by this (VUL-45777, VUL-45850, VUL-46817) go back to Fixed on their original date.
    - A server whose version names no release gets nothing definite, rather than a guess.

    Tested: 2016, 2019, 2022 and 2025, patched and behind; a version naming no release; both ways of closing; a wrongly reopened one.

    Still owed before a release: the Known exploited counts on production, before and after.
- id: 01MB8VDT52M42B6BBNTREXZFTC
  author: Steve Vine
  at: 2027-01-01T14:45:54.978369Z
  text: |-
    From the Vulnerabilities review (production, 1 Jan 2027), two more test cases for after release:
    - MPWXHVHOST4 runs Windows Server 2019 and is told to install Server 2022 and 2025 builds ("Update Windows Server to 10.0.20348.5020 or later. Update Windows Server to 10.0.26100.32690 or later."). These fill most of its By fix list.
    - VUL-37186 (mpazdocshare): Azure and Version match both say it is fixed, and Known exploited reopened it on 28 Dec.
    Known exploited had 3,377 open on 1 Jan. Compare after release: Open, Overdue and the Critical count should all fall.
- id: 01MB9DNEYF9DKK93NZA8AYKF4S
  author: Steve Vine
  at: 2027-01-01T20:04:40.015401Z
  text: 'Pre-UAT on staging (1 Jan): Couldn''t check: no Windows Server 2022 in the test company. Covered by tests. Look at AST-2 after production is upgraded: its 42 false entries should close without counting as fixed.'
assignee: steve
label:
- bug
priority: high
task_status: review
---
Found by Steve on production (v0.73.0), 1 Jan 2027, on AST-2 MPATLHVHOST2. **Independent** (no migration or API change expected).

## What's wrong
AST-2 runs Windows Server 2022 at build 10.0.20348.6019. Its Patching tab correctly says no patches are missing, but its Vulnerabilities tab has 42 open "Windows Server … has a known flaw" entries from **Known exploited**, 4 of them Critical. Each compares the server with Windows **Server 2025**'s builds, for example VUL-115721: "Windows Server 10.0.20348.6019; fixed in 10.0.26100.6905". The same advisory says Windows Server 2022 is fixed in 10.0.20348.4297, which this server is past.

- 39 were first raised on 28 Dec 2026 at 10:48.
- 3 (VUL-45777, VUL-45850, VUL-46817) had been closed as fixed on 21 Dec when the server was patched, were reopened on 28 Dec, and now read overdue.

It isn't one server. 39 servers carry the same CVE-2025-59287 entry, and Windows Server 2016 and 2019 machines are compared with 2022's and 2025's builds too. 3,307 open Known exploited entries on production match "Windows Server 10.0". Some will be genuine, on servers that really are behind, so the number that should close isn't known yet.

## Cause (from reading the code; not reproduced in a test yet)
COM-2745 (merged 28 Dec) judges software the server reports whether or not a linked entry covers it. `installed_links` in `core/security_feed/advisory_match.py` makes one link per Security Feed name of the product, and Windows Server has one name per release (2012 R2, 2016, 2019, 2022, 2025). `raise_for_company` passes those links to `judge`, which compares versions only and doesn't know release lines. So every server is judged against every release, and any build is "before" a later release's fix.

Inference already handles this (COM-2737: `_by_line` / `_for_line`, using the `feed name` rules in `data/software_versions.toml`), and so does `judge_entries`. Only this path misses it.

## Done when
- A server is judged only against the advisory rows for its own release, for any product whose feed names mean a release line. Nothing names Windows in code.
- A fully patched Windows Server 2022 has no open Known exploited entry for Windows; one that is behind still has it, naming its own release's build.
- A server whose release can't be read never gets a definite finding from another release's row.
- Wrong entries close by themselves on the next run. Check what reason the timeline gives: they were never true, so they shouldn't count as patched or vulnerabilities fixed in the figures, nor the three reopened ones as late.
- Tests cover 2016, 2019, 2022 and 2025, patched and behind, and a product with one feed name is judged as before.
- After release, on production: AST-2 has none of the 42, and the before and after counts for Known exploited are given to Steve.

## Affects until then
The Open vulnerabilities counts and severities for these servers, the known-exploited figures, overdue, and the By fix view.
