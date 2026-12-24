---
id: 01MAKMC56KV36JWC6WN253PRPH
created: 2026-12-24T08:58:37.651225Z
updated: 2026-12-24T10:15:46.943904Z
type: task
title: 'A Vulnerabilities feed''s findings left on Unmatched are hard to see: its last run doesn''t say how many, and Latest reads filtered by source drops its reads when other sources are busy'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2710
sprint: shmmcvn
comments:
- id: 01MAKQ6S0YBV4PGQC7R63N0R2W
  author: Steve Vine
  at: 2026-12-24T09:48:07.070659Z
  text: |-
    Merged to main in PR #2697 (437c622c6). Not deployed yet.

    What changes:
    - A Vulnerabilities feed's last run on Admin ▸ Integrations ▸ Collection ▸ Feeds now labels each figure, and says what it left on Unmatched. For example: "4 findings closed, 1,150 findings on 39 targets wait on Unmatched". New, updated, fixed and reopened count vulnerabilities; closed and already open count findings. The feed's run history, a held run and its preview use the same words.
    - When Polaris lists the feeds, a Vulnerabilities feed's last run carries the same sentence.
    - Runs from before this change don't have the findings count. They read "39 targets on Unmatched". Other areas' feeds read as they did.
    - Latest reads for one source now lists that source's newest reads, however busy other sources have been. Polaris's "what did <source> last bring in" asks this way.

    The wording says "targets", not "servers", because a feed's targets can be servers, repositories or images.

    The Automox servers feed on Test Company will show the new sentence from its first run after deployment. Its 23 Dec run keeps its old figures as "4 findings closed, 39 targets on Unmatched".

    Tests: a read from a quiet source still comes back after 60 newer reads from another source. A run that leaves findings on Unmatched reports them. Both wordings (on screen and from Polaris) are tested.
- id: 01MAKRSDZZ7NSW1PDACWB1RJ9Z
  author: Steve Vine
  at: 2026-12-24T10:15:46.943684Z
  text: |-
    **Pre-UAT: Passed.** Checked through Polaris on staging 437c622c6 on 24 Dec at 10:20; smoke and Browser smoke are green.

    - **Latest reads by source:** asking for "Automox · Missing critical, high and medium patches (servers)" now lists its reads:
      - 23 Dec 20:27: 1,150 findings, 4 closed, 1,150 left on Unmatched;
      - 22 Dec 20:26: 910 findings, all on Unmatched;
      - 22 Dec 17:39.

      Before this change, the same question returned nothing.
    - **Run summary in words:**
      - The servers feed's last run now reads "4 findings closed, 39 targets on Unmatched". That's the older wording, as expected, because the run predates the new count.
      - The devices feed reads "839 new vulnerabilities, 7 targets on Unmatched".
      - The full sentence ("… 1,150 findings on 39 targets wait on Unmatched") arrives with each feed's next nightly run, due tonight at about 20:24.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Found on 24 Dec on staging (462983458), checking the Automox feeds Steve approved.

**What was seen (Test Company)**
- "Automox · Missing critical, high and medium patches (servers)" last ran on 23 Dec at 20:24, "applied", with new 0, unmatched 39, closed 4, open before 910.
- The Register, the Overview's figures by source, and Latest reads filtered to that source all showed nothing from it.
- It turned out that all 1,150 of its findings wait on Unmatched, on 52 servers Test Company's Inventory doesn't know. That part is by design (ADR 0202 §2–3). But nothing on the feed said so.

**Two problems**
1. **The run summary hides where findings went.**
   - "unmatched 39" counts servers, and the 1,150 findings left on Unmatched aren't shown.
   - Its figures mix units: open before and closed are findings, while new and updated are vulnerabilities.
   - A run can read "applied, new 0" while 238 new findings went to Unmatched.
2. **Latest reads filtered by source misses the source.**
   - The reads list returns the company's newest 50 reads across every source, then filters by source.
   - Test Company has had 289 reads since that feed's read, 236 of them from one feed, so a daily feed's read never shows.
   - Code: `api/v1/vulnerability_imports.py` `list_imports` (`.limit(50)`), and `assistant/tools/vulnerabilities_sources.py`.

**Done when**
- A Vulnerabilities feed's last run, on the Collection feed screen and in Polaris's list of feeds, says in words how many findings it left on Unmatched and on how many targets. For example: "1,150 findings on 39 servers wait on Unmatched". It sits beside new and updated vulnerabilities, with each figure labelled for what it counts (findings or vulnerabilities).
- Latest reads, on the screen and in Polaris, given a source lists that source's newest reads, however many reads other sources have made since. The source filter is applied before the limit.
- Tests for both.