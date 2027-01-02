---
id: 01MBAVJES1HXMNY7FD6F8JBFK5
created: 2027-01-02T09:26:56.033673Z
updated: 2027-01-02T13:44:17.167753Z
type: task
title: A vulnerability reopened because a second source sees it wrongly says "no longer ignored" in the first
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2848
sprint: svc4rgm
comments:
- id: 01MBB2ZD08W31G4JHV5HMNR16G
  author: Steve Vine
  at: 2027-01-02T11:36:20.232793Z
  text: |-
    Merged: PR #2820.

    **What changed**
    - When a vulnerability one source ignores is reported by another source, it still reopens, but the reason is now true: "Azure also reports it, and it isn't ignored there. Still ignored in …".
    - "No longer ignored in …" is only said when that source really did stop ignoring it. The source's own word is kept (snoozed, suppressed, exempt, muted).

    **Those already wrong**
    A one-off correction (`correct-reopened-reasons`) adds the right reason to each one's timeline. By default it only lists them and changes nothing. After the release I'll show Steve production's count before it is run for real.

    **Checked:** ruff and mypy clean; 3 new tests, plus the source, cloud, lifecycle and retest tests, and the full CI run on the PR.
- id: 01MBB5SK6NYZZHRC050T4AEGB7
  author: Steve Vine
  at: 2027-01-02T12:25:35.701002Z
  text: |-
    Pre-UAT on staging (cbef9d0a4): **Couldn't check**

    It needs two real sources reporting one vulnerability, one of them ignoring it. Staging has none reopened this way: the correction, run there without changing anything, finds 0 to correct. The automated tests cover the wording.

    **For Steve:** after the release I'll run the same list on production and show you the count (about 12 expected) before correcting any.
- id: 01MBBA5R75WKGGJ5DJY44ACP7C
  author: Steve Vine
  at: 2027-01-02T13:42:08.35688Z
  text: 'Production on v0.75.0, 2 Jan: the correction was run as a list only and would correct 12 (VUL-74562, 74567, 74636, 81458, 81607, 85199, 86628, 86640, 86659, 86864, 86945, 86978). Each would read "Azure also reports it, and it isn''t ignored there. Still ignored in Aikido · Issues in containers." Nothing changed; waiting for Steve''s go.'
- id: 01MBBA9P0FNG1RX19J8QMKP5E7
  author: Steve Vine
  at: 2027-01-02T13:44:17.167562Z
  text: 'Production, 2 Jan 13:44: Steve approved and the correction was run. All 12 vulnerabilities now have the true reason on their timeline, one line each. Listing again finds 0 to correct.'
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Found on production (v0.74.0), 2 Jan 2027.** Matching rules put Azure's findings on container images Aikido already covers. 12 vulnerabilities accepted because Aikido ignores them reopened, as Azure still reports them open. Those checked say "Reopened: no longer ignored in Aikido · Issues in containers", on the record and in the timeline. That's untrue: Aikido still ignores them.

**Examples:** VUL-86659, VUL-86628 (ritatwilio/api-client-orchestration). The Aikido sighting on each still reads Ignored.

**What should happen**
- The reason says what really happened, for example: "Reopened: Azure also reports it, and it isn't ignored there. Still ignored in Aikido · Issues in containers."
- "No longer ignored in …" appears only when that source really has stopped ignoring it.
- The same for suppressed and snoozed wording, for any source.
- Whether it reopens does not change; only the words do.

**Done when**
- A vulnerability ignored in one source and then reported open by another names the second source, and says it is still ignored in the first.
- One whose only source stops ignoring it still reads "no longer ignored in …".
- If the first source stops ignoring it while a second also reports it, the reason is still true.
- The existing wrong reasons (the 12 above, and any others) are corrected, or the task says why they are left. Show Steve the count before changing production.

**Technical:** `_accepted_in_source` in `core/vulnerabilities/sources.py`. The last branch runs whenever not every open finding is set aside, and always uses `set_aside_words(accepted_by_source)[1]`. It needs to tell "the accepting source has an open finding not set aside" from "another source has one". No per-service logic. Independent: no migration or API change expected.