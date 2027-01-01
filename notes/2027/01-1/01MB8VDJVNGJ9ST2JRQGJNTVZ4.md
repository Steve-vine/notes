---
id: 01MB8VDJVNGJ9ST2JRQGJNTVZ4
created: 2027-01-01T14:45:47.5092Z
updated: 2027-01-01T20:04:22.39918Z
type: task
title: 'Vulnerabilities ▸ Overview: every figure counts what it says and opens the same list (Open by source, Average days to fix, Coverage, Fix-by targets)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2830
sprint: svc4rgm
comments:
- id: 01MB9CK6PJJH2X0Z8K19DX1F6W
  author: Steve Vine
  at: 2027-01-01T19:45:57.458342Z
  text: |-
    Merged to main (#2802). Not on staging yet.

    Each figure on Vulnerabilities ▸ Overview opens the list it counts:
    - Open by source, and the Register's Source filter: an open one counts only under the sources still seeing it. A fixed one still lists every source that saw it. Past days' figures stay as they were kept.
    - Average days to fix opens those fixed in the last 90 days.
    - Coverage has a line for other assets and company-wide, so its lines add up to Open. The Register's On filter has the same choice.
    - Fix-by targets: a Critical on the shorter target counts there only.

    On a copy of production from this morning, AWS goes from 9,956 to 9,419 and Version match from 13,942 to 13,898, because of the first point.
- id: 01MB9DMXQZXH03Q5PS7FSXWV4B
  author: Steve Vine
  at: 2027-01-01T20:04:22.399017Z
  text: 'Pre-UAT on staging (E2E Test Company, 1 Jan): Passed. Every number on the Overview opens a list of that size: the cards, Open by age, all eight sources and Coverage, whose new line reads "Other assets and company-wide: 5 open". Average days to fix opens those fixed in the last 90 days.'
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Found in the Vulnerabilities review, 1 Jan 2027 (production, v0.73.0).** Independent, unless the Coverage change alters the API (then it joins the chain).

## What's wrong
1. **Open by source counts sources that no longer see it.** VUL-37186 counts under Azure and Version match, though both say it is fixed. VUL-11166 counts under Version match, which stopped seeing it on 1 Jan. The Register's Source filter does the same.
2. **Average days to fix opens the wrong list.** The card says "Over those fixed in the last 90 days" but opens every fixed vulnerability ever.
3. **Coverage leaves some out without saying so.** Its kinds add up to 32,852 open, while the Overview says 33,489. The other 637 are on other kinds of asset (cloud resources, applications, data stores) or company-wide.
4. **Fix-by targets count the same ones twice.** "Critical" says 1,459 open, which includes the 12 already counted under "Critical, known exploited, internet-facing (2 days)", the target that actually applies to them.

## Cause
1. `core/vulnerabilities/figures.py` `load`, `register_page.py` `overview` and `facets`, and the `source` filter in `register_filter.py` read every sighting without checking `gone_at`.
2. `OverviewTab.tsx` links to `state: fixed` with no time limit. `register_filter.py` has a 30-day limit (`fixed30`) but no 90-day one.
3. `core/vulnerabilities/coverage.py` `OF_CONTAINER` has only systems, cloud accounts, images and repositories.
4. `api/v1/vulnerability_fix_targets.py` `_open_counts`.

## Fix
1. For an open vulnerability, count and filter only the sources that still see it. A fixed one still lists every source that saw it. The vulnerability's own page keeps showing them all, with "no longer seen since".
2. The card opens those fixed in the last 90 days.
3. Add one line for the rest ("Other assets and company-wide: 637 open"), which opens them.
4. Critical leaves out those on the 2-day target, so the rows add up.

Past days' kept "by source" figures stay as they are. Say on the card when the count changed.

## Done when
- Each figure equals the number of rows in the list it opens, checked by a test for each.
- Coverage's lines add up to the Overview's Open.