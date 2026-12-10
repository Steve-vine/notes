---
id: 01M9G560F22K7A0JECSWRKHFXC
created: 2026-12-10T14:19:42.434938Z
updated: 2026-12-10T17:30:58.528749Z
type: task
title: 'Staging fake device sources: the fixture matches what the README promises, the Automox feed doesn''t map patch compliance as Compliant, and E2E-LT-09''s Same device? suggestion is back'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2510
sprint: sajrxtp
comments:
- id: 01M9G7ZNG6W2BQ433DYKYDVQCM
  author: Steve Vine
  at: 2026-12-10T15:08:40.32667Z
  text: |-
    PR #2503 (auto-merge on): SentinelOne isActive = checked in within 7 days (LT-03, LT-11 protected); encryptedApplications follows the laptop's own (LT-05 unencrypted everywhere; LT-10 still disagrees by design); LT-09's SentinelOne record gets a new identity so the Same device? suggestion returns after the pre-UAT split. README updated.

    Done on staging already (10 Dec 14:49): the Fake Automox Devices feed no longer maps `compliant`; approved and its held run applied as E2E Admin A. Inventory ▸ Devices now shows no Compliant "Disagree" (LT-05 reads Not compliant, from Intune). COM-2504 has a comment that production's Automox feed mustn't map it.

    Still to do: replace the device-sources-test configmap and restart the fake service so the new fixture is served (waiting for Steve's OK for the kubectl change), then run the three feeds and check LT-03/05/09/11.
- id: 01M9GEM96HWE0VVMEZGMTCBGB4
  author: Steve Vine
  at: 2026-12-10T17:04:47.313174Z
  text: '10 Dec ~17:15 GMT, with Steve''s OK: the device-sources-test configmap was replaced with main''s fixture (#2503) and the fake service restarted (rolled out cleanly). Spot-check of the served data: LT-03 and LT-11 active, LT-05 encryptedApplications false, LT-09 has a new agent ID. Next, once the edb9fb675 deploy is green: run the three Devices feeds and check LT-03/05/09/11 on Inventory ▸ Devices.'
- id: 01M9GFMCM5NFS0JBE4WX7YX58F
  author: Steve Vine
  at: 2026-12-10T17:22:19.396964Z
  text: |-
    Staging check, 10 Dec ~17:20 GMT (staging edb9fb675, E2E Test Company), after the three Devices feeds ran on the new fixture:
    - LT-03 and LT-11: Protected; no longer in CHB-40's failures.
    - LT-05: Encrypted no, with no disagreement; CHB-39 fails it on "Not encrypted" alone.
    - LT-10: still Encrypted Disagree (Intune yes, SentinelOne no), as designed.
    - Compliant: no Disagree anywhere; LT-05 Not compliant (Intune).
    - LT-09: SentinelOne's new record arrived (the old one gone); both LT-09 rows show "Same device as E2E-LT-09?" again.
    Also, configuration only: the fake Automox feed now counts critical/high missing patches from its packages (see COM-2500's comment), so "Workstations are patched" fails LT-06 again without the patch-policy Compliant.
- id: 01M9GG47K0DFR4GX1H4G5ATPFM
  author: Steve Vine
  at: 2026-12-10T17:30:58.528523Z
  text: |-
    Pre-UAT (Claude), 10 Dec ~17:25 GMT, staging edb9fb675, E2E Test Company, E2E Admin A: **Passed.**
    - LT-03 and LT-11 are Protected; LT-05 is Not encrypted and Not compliant with no Disagree; LT-10 still Disagrees on Encrypted, by design. No Compliant Disagree anywhere on the 13 E2E rows.
    - Fake Automox Devices feed: Compliant reads "Not mapped".
    - E2E-LT-09: both rows show "Same device as E2E-LT-09?" (not merged, not split; left for Steve). The SentinelOne row also has a second pill pointing at its old, now gone SentinelOne record. → COM-2516.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Found in pre-UAT of COM-2502 and COM-2498 on staging 9e400f309 (10 Dec, E2E Test Company). Compass shows what the sources say correctly; the test data says things the README doesn't promise.

## What's wrong
- **E2E-LT-03 reads Not protected**, though the README says it's healthy everywhere. The fake SentinelOne marks an agent active only if the laptop was seen today (`isActive: seen < 1`), and LT-03 was seen yesterday. The same rule hits E2E-LT-11.
- **E2E-LT-05's Encrypted reads Disagree**, though the README says it's unencrypted. SentinelOne's `encryptedApplications` defaults to true for every laptop.
- **Compliant reads Disagree on E2E-LT-05, 06, 11 and 12.** The staging Automox Devices feed maps Automox's `compliant` (its *patch policy*) to the Compliant slot, which means Intune's *device policy* (ADR 0195 §4, §6). A missing patch is already in Missing patches. Unmap it here, and make sure COM-2504's production Automox feed doesn't map it either.
- **E2E-LT-09's Same device? suggestion is gone.** Pre-UAT merged and then split it (Activity, E2E Admin A, 14:16), and a split stops Compass suggesting the pair again. Put the suggestion back for Steve's UAT, e.g. by clearing that pair or giving the SentinelOne record a new ID in the fixture.

## Done when
- [x] Each laptop's row matches the README's case table: only the case it's built for shows (LT-03 protected; LT-05 not encrypted everywhere; Compliant Disagree only where a source really says the device policy differs).
- [x] The Automox Devices feed on staging no longer maps patch compliance to Compliant; COM-2504 carries a note to do the same in production.
- [x] E2E-LT-09 shows "Same device as E2E-LT-09?" again on both rows.

Independent (fixture, configuration and staging data).
