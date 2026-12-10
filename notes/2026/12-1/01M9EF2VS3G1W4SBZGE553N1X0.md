---
id: 01M9EF2VS3G1W4SBZGE553N1X0
created: 2026-12-09T22:34:16.227445Z
updated: 2026-12-10T14:20:12.415715Z
type: task
title: 'Staging test device sources: a throwaway service in the staging cluster that answers like Intune, Automox and SentinelOne for a dozen fake laptops, so pre-UAT can test feeds, joining and checks'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2502
sprint: sajrxtp
blocked_by:
- 01M9EEWQ66FF55QN9C6SHH646P
comments:
- id: 01M9EGKSXF0RC5CZXH17SPHF4D
  author: Steve Vine
  at: 2026-12-09T23:00:59.950939Z
  text: |-
    9 Dec, 23:05 GMT. The service runs on staging at device-sources-test.compass.svc.cluster.local:443, and E2E Admin A approved the address. Three integrations were added: "Fake Intune / Automox / SentinelOne (staging test, COM-2502)". Each has an E2E Test Company account with any key, since none is real, and the test CA as its CA certificate. All three test reads say Connected.

    Thirteen machines: E2E-LT-01 to 12 and E2E-SRV-01. What each is for is in scripts/e2e/README.md ▸ Fake device sources. PR #2486 is set to auto-merge.

    This task stays Active until COM-2497 adds the Devices area. Then the three Devices feeds are set up, approved and run, and the last tick goes on.
- id: 01M9G2JVQS6ACPW2T50BBRBEX8
  author: Steve Vine
  at: 2026-12-10T13:34:17.849251Z
  text: |-
    10 Dec, 13:34 GMT, staging eb448e806 (COM-2496 + COM-2497). Each fake integration now has a "Devices" feed into Devices, every six hours, closing when a complete read no longer has a device. Polaris set them up and previewed them, with nothing unmapped. E2E Admin A approved them on screen, and each first run applied: Intune 12 devices, Automox 12, SentinelOne 11.

    Inventory ▸ Devices for E2E Test Company now lists them under "From Devices feeds, not tied to an Entra ID device" (35 sightings, one row per source). They become one row per laptop when COM-2498 (joining) reaches staging. What each feed maps:
    - Intune: name, serial, Entra ID device ID, make and model, OS, user, ownership, enrolled and last sync, managed, compliant, encrypted.
    - Automox: name, serial, OS, user, IPs, compliant, pending patches, needs reboot, agent.
    - SentinelOne: name, serial, OS, user, encrypted, protected (active agent), active threats, agent.

    Moved to Review.
- id: 01M9G56XQZBEGNARTY3CMZ0DPW
  author: Steve Vine
  at: 2026-12-10T14:20:12.415467Z
  text: |-
    Pre-UAT, 10 Dec 14:12–14:18 GMT, staging 9e400f309 — **Failed**: the data doesn't match the README's case table. Fix forward: **COM-2510**.

    Works:
    - The three Fake integrations are Connected and read only. Their Devices feeds are live and brought in 12, 12 and 11 machines.
    - Each case's row is there: LT-04 has no EDR; LT-06 and LT-12 each have 1 missing patch; LT-07 was last seen 11 Oct; LT-08 is Intune-only; LT-09 has a suggestion; LT-10's Encrypted reads Disagree; SRV-01 is a Server.

    Doesn't match, in COM-2510:
    - **E2E-LT-03 and E2E-LT-11 read Not protected.** The fake SentinelOne counts an agent as active only if it was seen today.
    - **E2E-LT-05's Encrypted reads Disagree.** SentinelOne says encrypted for every laptop unless told otherwise.
    - **Compliant reads Disagree on LT-05, 06, 11 and 12.** The Automox feed maps Automox's patch-policy "compliant" into Compliant. Production's Automox feed (COM-2504) must not do the same.

    Screenshot: ~/compass-uat/sajrxtp/COM-2502/.
assignee: steve
label:
- chore
priority: medium
task_status: review
---
ADR 0195. Staging has no real Intune, Automox or SentinelOne keys, and never should. Without something to read, the sprint's pre-UAT would read "Couldn't check" on every task. This is the device equivalent of the SQL Server test box (`scripts/infra/sqlserver-test.yaml`).

## What it is
- A small service in the staging cluster, at a named internal address an administrator approves (ADR 0148 §8). It serves **static JSON** in each service's published shape, with paging as each pages:
  - an Intune-like managed-devices list;
  - an Automox-like device list, with groups and per-device packages;
  - a SentinelOne-like agents list.
- **A dozen fake laptops**, designed to exercise every case:
  - most in all three sources;
  - one missing from the EDR list;
  - one unencrypted;
  - one with a critical patch 30 days old;
  - one not seen for 60 days;
  - one personal;
  - one that matches only by name (so a "Same device?" suggestion appears);
  - one where two sources disagree on encryption;
  - software lists that overlap.
- Three Collection integrations on staging for **E2E Test Company**, pointing at it, with Devices feeds approved once the feed area exists.
- Nothing in Compass's code knows it exists: it's test infrastructure and configuration.

## Done when
- [x] The service runs on staging; its address is approved under Admin ▸ Integrations ▸ Internal addresses.
- [x] E2E Test Company has the three integrations, test reads OK.
- [x] The fixture covers every case above, written down in `scripts/e2e/README.md` so pre-UAT knows what to expect.
- [x] After the feed area task: their Devices feeds are approved and bring the laptops in.

## Notes (implementation)
- `scripts/infra/device-sources-test.yaml` (nginx + ConfigMap JSON, as sqlserver-test.yaml); seed the integrations via the staging seed or by hand.
- **Independent** (no migration, no API). Can start straight away; the feeds part waits for the feed area task.
- As built (PR #2486): a standard-library Python server rather than nginx (the token POST, cursor and next-link paging and dates relative to now are simpler that way), HTTPS with its own test CA, five items a page. Integrations made by hand on 9 Dec as E2E Admin A.
