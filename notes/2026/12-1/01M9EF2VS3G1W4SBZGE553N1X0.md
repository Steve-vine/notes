---
id: 01M9EF2VS3G1W4SBZGE553N1X0
created: 2026-12-09T22:34:16.227445Z
updated: 2026-12-09T23:00:59.951132Z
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
assignee: steve
label:
- chore
priority: medium
task_status: active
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
- [ ] After the feed area task: their Devices feeds are approved and bring the laptops in.

## Notes (implementation)
- `scripts/infra/device-sources-test.yaml` (nginx + ConfigMap JSON, as sqlserver-test.yaml); seed the integrations via the staging seed or by hand.
- **Independent** (no migration, no API). Can start straight away; the feeds part waits for the feed area task.
- As built (PR #2486): a standard-library Python server rather than nginx (the token POST, cursor and next-link paging and dates relative to now are simpler that way), HTTPS with its own test CA, five items a page. Integrations made by hand on 9 Dec as E2E Admin A.
