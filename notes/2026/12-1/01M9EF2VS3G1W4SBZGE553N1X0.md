---
id: 01M9EF2VS3G1W4SBZGE553N1X0
created: 2026-12-09T22:34:16.227445Z
updated: 2026-12-09T22:53:20.976505Z
type: task
title: 'Staging test device sources: a throwaway service in the staging cluster that answers like Intune, Automox and SentinelOne for a dozen fake laptops, so pre-UAT can test feeds, joining and checks'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2502
sprint: sajrxtp
blocked_by:
- 01M9EEWQ66FF55QN9C6SHH646P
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
- [ ] The service runs on staging; its address is approved under Admin ▸ Integrations ▸ Internal addresses.
- [ ] E2E Test Company has the three integrations, test reads OK.
- [ ] The fixture covers every case above, written down in `scripts/e2e/README.md` so pre-UAT knows what to expect.
- [ ] After the feed area task: their Devices feeds are approved and bring the laptops in.

## Notes (implementation)
- `scripts/infra/device-sources-test.yaml` (nginx + ConfigMap JSON, as sqlserver-test.yaml); seed the integrations via the staging seed or by hand.
- **Independent** (no migration, no API). Can start straight away; the feeds part waits for the feed area task.
