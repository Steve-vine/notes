---
id: 01M9G560F22K7A0JECSWRKHFXC
created: 2026-12-10T14:19:42.434938Z
updated: 2026-12-10T14:42:21.334719Z
type: task
title: 'Staging fake device sources: the fixture matches what the README promises, the Automox feed doesn''t map patch compliance as Compliant, and E2E-LT-09''s Same device? suggestion is back'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2510
sprint: sajrxtp
assignee: steve
label:
- bug
priority: medium
task_status: active
---
Found in pre-UAT of COM-2502 and COM-2498 on staging 9e400f309 (10 Dec, E2E Test Company). Compass shows what the sources say correctly; the test data says things the README doesn't promise.

## What's wrong
- **E2E-LT-03 reads Not protected**, though the README says it's healthy everywhere. The fake SentinelOne marks an agent active only if the laptop was seen today (`isActive: seen < 1`), and LT-03 was seen yesterday. The same rule hits E2E-LT-11.
- **E2E-LT-05's Encrypted reads Disagree**, though the README says it's unencrypted. SentinelOne's `encryptedApplications` defaults to true for every laptop.
- **Compliant reads Disagree on E2E-LT-05, 06, 11 and 12.** The staging Automox Devices feed maps Automox's `compliant` (its *patch policy*) to the Compliant slot, which means Intune's *device policy* (ADR 0195 §4, §6). A missing patch is already in Missing patches. Unmap it here, and make sure COM-2504's production Automox feed doesn't map it either.
- **E2E-LT-09's Same device? suggestion is gone.** Pre-UAT merged and then split it (Activity, E2E Admin A, 14:16), and a split stops Compass suggesting the pair again. Put the suggestion back for Steve's UAT, e.g. by clearing that pair or giving the SentinelOne record a new ID in the fixture.

## Done when
- [ ] Each laptop's row matches the README's case table: only the case it's built for shows (LT-03 protected; LT-05 not encrypted everywhere; Compliant Disagree only where a source really says the device policy differs).
- [ ] The Automox Devices feed on staging no longer maps patch compliance to Compliant; COM-2504 carries a note to do the same in production.
- [ ] E2E-LT-09 shows "Same device as E2E-LT-09?" again on both rows.

Independent (fixture, configuration and staging data).