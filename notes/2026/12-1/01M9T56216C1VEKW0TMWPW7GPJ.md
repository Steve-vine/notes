---
id: 01M9T56216C1VEKW0TMWPW7GPJ
created: 2026-12-14T11:32:08.358494Z
updated: 2026-12-14T14:16:26.858955Z
type: task
title: 'Collection feeds: a second list that''s refused or slow no longer fails the whole feed; it keeps its last answers, has its own pace, and can be narrowed with "any of" conditions'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2551
sprint: sajrxtp
comments:
- id: 01M9T72EYB2VA9Q9N03V4PKFJY
  author: Steve Vine
  at: 2026-12-14T12:05:07.659091Z
  text: |-
    14 Dec (testing session): the real run on production, with the nine named rules.

    - Started 11:34, applied. 1,192 read and mapped, 1,191 updated, 1 new, 1,201 follow-on reads.
    - It was asked to slow down 18 times, and waited only 36 seconds in all. So the list does get through when Compass waits; the three previews failed because they give up sooner.
    - A preview that waits a little longer, or skips the list and says so, would have avoided a wrong "this doesn't work".

    Being refused for longer than a run waits would still fail the whole feed, so the rest of this task stands.
- id: 01M9T9YZGJS2RJRDKR0DJ2PFVB
  author: Steve Vine
  at: 2026-12-14T12:55:39.282344Z
  text: |-
    Merged to main in PR #2539 (0560f548b). Not on staging yet.

    - A second list can fail the run, or carry on and keep the answers it last gave. Only Devices feeds can keep last answers; Vulnerabilities, Inventory and Secrets refuse it.
    - It can have its own pace and time limit, and a condition can say "any of".
    - A preview now waits within the list's two minutes, then says it left that list out, instead of reading as "this doesn't work".

    Checked: 5,762 unit tests, the feed and fleet database tests, and the feed screen's tests. Nothing was run against production or the real Intune.

    Left for Steve: approving production's Intune feed once it uses this.
- id: 01M9TEJXFADQZ4FMJRP635ZDMM
  author: Steve Vine
  at: 2026-12-14T14:16:26.858596Z
  text: |-
    Pre-UAT on staging c2561d895, E2E Test Company: **Passed**, on the fake Intune feed.

    1. Pointed its second list at an address that doesn't exist, set to carry on. The run applied: 27 read, 27 updated, and the feed says which list it couldn't read and why. E2E-LT-05 and -22 kept their reasons, now with the date they were last read. E2E-LT-23, which never had any, says they couldn't be read, not that there are none.
    2. A preview showed everything else, and said the list wasn't read.
    3. Switched to "failing above 0 or in error above 0" with the list's own pace. Same reasons as before, with no date.
    4. Put the feed back exactly as it was, and ran it. It's live.

    **Couldn't check:** a list that's slowed down or refused part way, only tested automatically; "Partly read" after three days; and production's Intune feed, which needs Steve's approval once it's changed.
assignee: steve
label:
- improvement
priority: high
task_status: review
---
Found on production (v0.47.0), 14 Dec 2026, setting up the Intune feed for COM-2547's compliance reasons.

## What's wrong
The reasons come from a second list, read once a run and matched to the laptops. Intune allows far fewer requests for that list than for its others.

- Three previews of the changed feed were refused with "The service kept asking Compass to slow down": two with every Windows rule, one with nine rules (about 10 requests).
- Small test previews earlier that day got through with 5 to 7 requests, then were refused about a minute later. Waiting about five minutes cleared it.
- If that list fails, the whole run fails. Managed, Encrypted, last seen and installed software then don't update either, for about 1,190 devices, just because the reasons couldn't be read.
- The list is read at the main read's pace (50 a minute). There's no way to slow only the list: a pace slow enough for it would make the main read take hours.
- Conditions are all "and". "Rules with a laptop failing **or** in error" can't be said, so the feed names nine rules by hand. A rule that starts failing later gives no reason until someone adds it.

## What people see
- **If the second list can't be read,** the laptops still update. Their reasons stay as they were, with their date: "Reasons last read 13 Dec 2026". The feed shows the run as applied, with a note saying what it couldn't read.
- **After several days of that** the feed says so clearly, so it isn't missed.
- **A laptop that became compliant** still loses its reasons at once.
- **A preview that's slowed down** shows everything else it read and says the list was skipped, rather than failing.

## Done when
- [ ] A matched list can say what to do when it can't be read: fail the run (as now), or carry on and keep the last answers.
- [ ] Only what that list fills is kept. Nothing else is held back, and a missing list never reads as "fails nothing".
- [ ] A matched list can have its own pace and timeout.
- [ ] Conditions can be grouped as "any of", as well as all.
- [ ] Polaris's guidance and the feed's screen cover all three.
- [ ] Production's Intune feed uses them: rules with a failing or error count above 0, instead of nine named ones. Steve approves.
- [ ] Tests: list refused, slow, refused part way, refused on the first run ever, and a laptop turning compliant while the list is down.
- [ ] Amendment to ADR 0148.

## Notes
- ADR 0147 §9: general capabilities, no service names in code.
- Check whether it needs a migration, to hold when the reasons were last read. If so it joins the chain.
- The 10:47 run on 14 Dec failed for a different reason: one request among about 1,200 took over 30 seconds, with no retry set. The feed now allows 120 seconds and one retry.
- Code: `core/collection/match.py`, `choose.py`, `limits.py`, `client.py`, and `core/feeds/run.py`, `preview.py`, `devices.py`.
