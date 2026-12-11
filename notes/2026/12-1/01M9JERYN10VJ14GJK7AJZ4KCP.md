---
id: 01M9JERYN10VJ14GJK7AJZ4KCP
created: 2026-12-11T11:45:49.217163Z
updated: 2026-12-11T12:22:50.40961Z
type: task
title: A feed's follow-on reads can be paced, and a service asking Compass to slow down is waited out, not a failed run
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2531
sprint: sajrxtp
comments:
- id: 01M9JGWQS9P4NDBE48TVGGV7VY
  author: Steve Vine
  at: 2026-12-11T12:22:50.409407Z
  text: |-
    11 Dec: added scope. A paced run can outlive its access token: `_client_token()` caches the client-credentials token for the whole run and never refreshes it, so a token expiring mid-run fails the run with a 401.

    Done when (added):
    - [ ] A run gets a fresh token when its token expires partway: from `expires_in`, or on one 401 drop the token, re-fetch once and retry once.
    - [ ] Test: a fake service's token expires mid-way through a paced run, and the run completes.

    The coding session has been told.
assignee: steve
label:
- improvement
priority: medium
task_status: active
---
Found 11 Dec 2026 while setting up COM-2503 (Intune) on production.

## What happened
The Intune Devices feed reads 1,192 devices, then each device's installed apps: one follow-on read per device. Microsoft Graph throttled the burst. Compass retries a throttled request four times, waiting at most a minute each time, and then **fails the whole run**: devices included, nothing applied. The feed showed "The service kept asking Compass to slow down".

There's no way round it in configuration today:
- Graph's v1.0 has no per-device apps read; only beta has `/managedDevices/{id}/detectedApps`.
- `$expand=detectedApps` on the device list is accepted, but every device comes back with an empty list.
- No setting spaces requests out.

So production's Intune feed is back to devices only. Software from Intune waits on this.

## What people see after this
- **A feed's read can say how fast to ask.** For example, at most N requests a second, or a minute. Follow-on reads and paging keep to it. Set on the read like the other limits; Polaris can propose it.
- **A throttled service is waited out.** When a service asks Compass to slow down during a run, Compass waits as long as the service asks, within a bounded total, and carries on. A run that still can't finish says so. It never applies half a read, as now.
- **The feed's page says when a run was slowed**, and by how much, so a person can choose a slower pace.

## Rules
- General capability in the configuration language (ADR 0147 §9 / 0148): no Intune or Graph knowledge in code.
- Preview keeps its sample behaviour: it stops at the first 429 and says so.
- Bounded: a run never waits longer than the feed's own run allowance.

## Done when
- [ ] A read can carry a pace; follow-on reads keep to it (tests with a fake service that answers 429 above a rate).
- [ ] A 429 with Retry-After during a run is waited out up to the bound, and the run completes.
- [ ] Production: the Intune Devices feed with the beta detectedApps follow-on read, paced, completes daily, and devices show their software (COM-2503 step 4).

## Notes
- On the chain? Probably not: no migration if the pace lives in the read's JSON. It may touch the feed API's schema text, so check before merging.
- Logged To do; don't start until Steve says.