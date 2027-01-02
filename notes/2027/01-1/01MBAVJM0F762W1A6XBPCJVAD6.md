---
id: 01MBAVJM0F762W1A6XBPCJVAD6
created: 2027-01-02T09:27:01.391429Z
updated: 2027-01-02T13:42:09.068541Z
type: task
title: Unmatched counts targets that have nothing open
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2849
sprint: svc4rgm
comments:
- id: 01MBB4D2F6RP2YGWDDNJP6JJVX
  author: Steve Vine
  at: 2027-01-02T12:01:16.774463Z
  text: |-
    Merged: PR #2821.

    **What changed**
    - A target waits on Unmatched only while something is open on it. The list, tab count, Overview, Security Dashboard, its history and Actions all give the same number.
    - It comes back by itself when something is found on it again. Matching rules and suggestions still apply to it meanwhile.
    - Previews of matching, ignore and asset rules, and what saving one reports, count the same way.
    - Ignored is unchanged, and past history points are left. The change log mentions the drop.

    **On staging's real data:** 767 waiting becomes 308. The list query took 84 ms there and the counts about 1 ms.

    **Checked:** ruff and mypy clean; new tests plus the Unmatched, rules, dashboard, feed and Polaris tests, and the full CI run on the PR.
- id: 01MBB5SFENCJ7H8QHXP6QRCCVJ
  author: Steve Vine
  at: 2027-01-02T12:25:31.861105Z
  text: |-
    Pre-UAT on staging (cbef9d0a4), E2E Test Company: **Passed**

    - It had two Unmatched targets with nothing open. Vulnerabilities ▸ Unmatched now shows none: list 0, Waiting 0, and the count the Overview and Security Dashboard use is also 0.
    - A target leaving with its last finding and coming back with the next is covered by the automated tests; I didn't act it out on staging.

    **For Steve:** Test Company's Unmatched should read about 308 (it was 767).

    Screenshot: ~/compass-uat/svc4rgm/COM-2849/
- id: 01MBBA5RXC9J7ZZYEM6STW4DV9
  author: Steve Vine
  at: 2027-01-02T13:42:09.068298Z
  text: 'Production on v0.75.0, 2 Jan: **Passed.** Unmatched lists 9 targets with 17 findings; the 3 others with nothing open are no longer listed.'
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Found on production, 1–2 Jan 2027.** Unmatched's number includes targets whose findings have all gone at source, so it asks for work that isn't there. It read 781 before the first matching rules and 666 after. Examples: 20 AWS targets named 826764636751… had no open findings at all, and 30 EBS volumes had 8 open findings between them.

**What should happen**
- A target with nothing open doesn't wait on Unmatched: it isn't in the list, the tab's count, the Overview, or the Security Dashboard's Unmatched findings card and its history. All give the same number.
- If one of its findings comes back, or a new one is found, the target returns to Unmatched by itself.
- Nothing is deleted. Matching rules and suggestions still apply to it, so it is placed correctly if it returns.
- Ignored targets stay listed under Ignored as now.

**Done when**
- The list, tab count, Overview and Security Dashboard card agree, and no target in the list shows 0 findings.
- A target leaves when its last finding goes, and returns when one is seen again.
- Previews of matching, ignore and asset rules say how many targets with something open they cover, so their counts agree with the tab.
- Past history points are left as they were; the drop on release day is mentioned in the change log.

**Technical:** `unmatched()` in `core/vulnerabilities/unmatched.py` counts targets by state alone, while its findings count already leaves out gone ones. The list and its view counts in `api/v1/vulnerability_targets.py` also filter by state alone. Check the query plan against real data: the list was tuned in COM-2443 and COM-2446. Independent: no migration expected.