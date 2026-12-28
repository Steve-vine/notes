---
id: 01MAY65AYVKQZ1K8SRXAQ9W2HF
created: 2026-12-28T11:21:52.859136Z
updated: 2026-12-28T19:58:57.293188Z
type: task
title: A finding accepted in its source keeps that source's reason and review date up to date, and says whether it was ignored or snoozed
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2761
sprint: s027cqc
comments:
- id: 01MAYJ5F0ARY8AST1P7K9YEK6M
  author: Steve Vine
  at: 2026-12-28T14:51:39.913855Z
  text: |-
    Pre-UAT: Passed for the setting; couldn't check the live behaviour. Staging (staging-20261228-1417), 28 Dec ~14:45 UTC. Screenshots: ~/compass-uat/s027cqc/COM-2761/.

    The setting
    - Aikido's Add a feed window has a new mapping row, "Set aside as". It says: Ignored, Snoozed, Muted…; with nothing mapped, the finding reads Ignored.
    - The Vulnerabilities feed settings list the same setting.
    - Looked at only; nothing was saved.

    Why the live part couldn't be checked: E2E Test Company has no vulnerabilities feed, and staging's Aikido feeds (in Test Company) don't map the setting yet.

    For Steve, after release on production, once the Aikido feeds are mapped (ignored → Ignored, snoozed → Snoozed, with the reason and Accepted until):
    - after the next read, a snoozed finding reads "Snoozed in Aikido · …" with its review date;
    - a new snooze date in Aikido moves the finding's review date and its Actions item.
- id: 01MAZ3R48DJ89Z5XH70P5VGCTK
  author: Steve Vine
  at: 2026-12-28T19:58:57.293014Z
  text: |-
    Production follow-up, 28 Dec ~20:00 (v0.68.0). Steve: "set the Aikido mapping".

    All three Aikido feeds (containers, code repositories, clouds) now map:
    - set_aside: Aikido status ignored → Ignored, snoozed → Snoozed;
    - accepted_reason: Aikido's ignore_reason or ignored_reason if given, else ignored_by (user → "set aside by a person", auto → "set aside automatically by Aikido", rule → "set aside by an Aikido rule", api → "set aside through Aikido's API");
    - accepted_until: from snooze_until, as before.

    No extra reads. The mapping change sends each feed back to waiting for approval on screen.

    Containers preview: 33,074 items, all mapped, 0 new, 0 closed, 1 reopened, ~24,490 updated, which is normal. The preview's sample records were all open issues, so an accepted one's new wording is still to be checked on real findings after the first approved run.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Found 28 Dec 2026** while tracing production's accepted figure: 684 on 21 Dec, 25,756 now. Steve: "Find where they came from", then "check what it would take to get the Aikido findings".

## What's wrong
25,744 of production's accepted findings were ignored or snoozed in Aikido. The three Aikido feeds read Aikido's open, ignored and snoozed lists and map ignored → accepted and snoozed → accepted. Compass accepted the findings on 24 Dec, 12:39–12:55, when the asset rules first placed them. Each one reads only "Ignored in Aikido · …", with no reason and no review date. Some are critical with a fix available (VUL-97807, VUL-77633).

The feeds are set up to pass a reason (`accepted_reason`) and a review date (`accepted_until`, from Aikido's snooze end), but two things stop either reaching a finding:
1. **They are copied only once, at the moment a finding is accepted** (`core/vulnerabilities/sources.py` `_accepted_in_source`, which returns early unless the finding is open). After that a finding never picks up a reason or date added later, or a snooze moved to a new date, even though its source record's reason and date are refreshed on every read. So fixing the feed settings now would leave the 25,744 as they are.
2. **The wording is always "Ignored in <source>"** (`set_aside_words`). A feed can't say how its source set the issue aside, so a snoozed finding also reads "Ignored".

Already correct, no change needed:
- When a snooze ends, Aikido lists the issue as open again and Compass reopens the finding ("Reopened: no longer ignored in Aikido · …"). The containers feed's last run reopened one.
- "Accepted by" stays blank for an acceptance made in the source: it names a person, and no Aikido endpoint says who ignored an issue. The source is named instead.

## Fix
- On every read, an accepted-in-source finding takes its reason and review date from its source records: the soonest review date, with the reason following. A new or moved snooze date moves the finding's review date, and the review item on its owner's Actions moves with it.
- Feeds get a general setting for how the source set an issue aside (for example "Snoozed" or "Ignored", mapped from a source field like any other). The finding then reads "Snoozed in Aikido · Issues in containers: <reason>, until 14 Jan". Without the setting, it reads "Ignored" as today.
- Nothing in code knows Aikido (ADR 0147 §9). Wording follows the screen.

## Done when
- On staging, a feed record accepted with no reason and no date, then read again with a reason and a date, updates the finding's reason and review date. A later read with a new date moves both.
- A feed mapping the new set-aside setting to "Snoozed" shows "Snoozed in …". One with no mapping still reads "Ignored in …".
- After release, on production, I set the Aikido feeds' set-aside and reason mapping (with Steve's approval). After the next read the 25,744 accepted Aikido findings carry how and why each was set aside, and snoozed ones carry their review date.

Production feed-setting follow-ups, decided separately with Steve:
- Map the reason from Aikido's `ignored_by` (user / auto / rule / api → "Ignored by a person in Aikido" etc.). This adds no extra reads.
- Optionally fetch Aikido's own reason text per issue (`/issues/{id}`). That's about 25,700 extra calls per read, so only if Steve wants it.

Independent if it needs no migration (the finding already has a reason and review date); otherwise on the chain.