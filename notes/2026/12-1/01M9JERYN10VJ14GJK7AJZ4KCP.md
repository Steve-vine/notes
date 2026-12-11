---
id: 01M9JERYN10VJ14GJK7AJZ4KCP
created: 2026-12-11T11:45:49.217163Z
updated: 2026-12-11T16:38:02.232255Z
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
- id: 01M9JKCC4C5J1N9FCD99ZA2D90
  author: Steve Vine
  at: 2026-12-11T13:06:19.916115Z
  text: |-
    Merged 11 Dec as e013e00f5 (PR #2523). Independent: no migration and no API shape change. ADR 0148 is amended.

    What it does:
    - A feed's read has "Requests a minute" (1 to 6,000) beside its other limits. The read's paging and every follow-on and details read keep to it. Polaris knows it.
    - During a run, a 429, or a 503 that says when to come back, is waited out as long as the service asks: at most 5 minutes a time, up to 30 minutes in all. After that the run fails as before, saying how long it waited and to set a slower pace. A service that is simply down still fails after the short retries. Nothing partial is ever applied.
    - A slowed run says so in the feed's Runs ("What it did"): "The service asked Compass to slow down N times; Compass waited X in all and carried on. A slower pace on the read (requests a minute) avoids the wait."
    - Preview still stops at the first 429.
    - Added at the testing session's request: a client-credentials token is fetched again a minute before its expires_in. A 401 part way through a read fetches a fresh token and asks once more, so a long paced run outlives its token.
    - Staging's fake Intune now behaves like Graph: detectedApps only at /beta (v1.0 answers 400), and more than 10 reads in 10 seconds gets 429 with Retry-After 5. Its configuration on staging needs reloading to take effect (waiting on Steve's OK for that change in the cluster).

    Tests: test_collection_pace.py (new), test_feed_follow.py (a slowed run applies everything and says so), FeedsTab.test.tsx. The feed integration tests passed 18; the client, follow and pace tests passed 63.

    For production after release, Intune Devices feed:
    - set the follow-on read to `/beta/deviceManagement/managedDevices/{id}/detectedApps`;
    - set Requests a minute to about 50 (Graph allows roughly that per app per tenant for Intune reads);
    - run it once and check its Runs line.
- id: 01M9JP5RSWV9421HQAB0Z2XCW6
  author: Steve Vine
  at: 2026-12-11T13:55:09.244174Z
  text: |-
    Pre-UAT: Couldn't check fully on staging (testing session, 424aee9b1, 11 Dec ~13:55, E2E Admin A).

    Checked:
    - Fake Intune ▸ Feeds ▸ Devices ▸ the read shows "Requests a minute" ("Optional, up to 6,000: paging and follow-on reads keep to it, for a service that asks Compass to slow down"), beside the other limits. I didn't save, as that would send the feed back for approval.

    Not checked live: waiting out a slow-down, and the "slowed" Runs line.
    - Staging's fake Intune still runs its old script: no throttling, and detectedApps still at v1.0.
    - Reloading it needs the device-sources-test configmap recreated and the service restarted in the compass namespace. That's waiting on Steve's go-ahead, which the coding session has asked for.
    - These rest on test_collection_pace.py and test_feed_follow.py (PR #2523) for now.

    For Steve to look at: with the go-ahead, run the Fake Intune Devices feed once without a pace, then once at about 50 a minute. Expect "The service asked Compass to slow down N times; Compass waited X in all and carried on." on the first, and no slow-down on the second. The production Done-when (Intune beta detectedApps, ~50 a minute) follows the release.

    Screenshot: ~/compass-uat/sajrxtp/COM-2531/com2531-requests-a-minute.png.
- id: 01M9JST9JYPZ30J1D9BBJBEX2H
  author: Steve Vine
  at: 2026-12-11T14:58:47.517974Z
  text: |-
    Pre-UAT update: Passed for what staging can show (testing session, 424aee9b1, 11 Dec ~14:58, E2E Admin A). Steve decided not to reload staging's fake Intune; he will check the waiting-out on production after release. This replaces the "Couldn't check" above.

    - Fake Intune ▸ Feeds ▸ Devices: I set Requests a minute to 600 → Save. The page said "Saved." and the feed went back to Waiting for approval, as it should after a change to its reads.
    - After a reload the field still read 600. Polaris shows the read with limits per_minute 600.
    - With the pace set, Preview read 12 items and mapped all 12, with no problems: 12 updated, 0 new, 0 gone. Software is still attached from the follow-on read.
    - I put it back: cleared the field → Save → Approve. It's live again with no pace, approved by E2E Admin A. The run at 14:58 read 12, mapped 12 and updated 12, with no problems. The follow-on read is left on v1.0, because the deployed fake answers there.

    Not seen live, by Steve's choice: waiting out a slow-down, and the "slowed" Runs line. These are covered by test_collection_pace.py and test_feed_follow.py (PR #2523), and get checked on production with Intune beta detectedApps at about 50 a minute.

    Minor, not a defect: after saving on screen, the mapping's fixed values are stored as text. "managed" reads "true" where it was true, and compliant's map reads "true"/"false". Preview and the run still give true/false, so the result is the same.

    Screenshots: ~/compass-uat/sajrxtp/COM-2531/com2531-requests-a-minute.png, com2531-pace-saved-600.png.
- id: 01M9JZG0QRYBWCNQN6FWYKR5E5
  author: Steve Vine
  at: 2026-12-11T16:38:02.232031Z
  text: |-
    Production Done-when: Passed (testing session, v0.43.0, 11 Dec).

    - **Setup:** the Intune · Devices read now has Requests a minute 50, and a follow-on read to /beta/deviceManagement/managedDevices/{id}/detectedApps, attached as apps and mapped to installed software (name, version, publisher). Steve approved it.
    - **Preview:** sampled 25 devices: 25 mapped, software attached to each (51–152 titles), no problems.
    - **First run:** started 16:08 and applied.
      - 1,191 items, 1,191 mapped, 1,191 updated, 1,191 follow-on reads, 1 gone (MP-13560's deleted enrolment), no problems.
      - Graph never asked Compass to slow down, so there's no "slowed" line at 50 a minute.
      - It finished in about 20 minutes, which fits 50 a minute.
    - **Software:** MP-13560 now lists 126 titles from Intune, e.g. Sentinel Agent 26.1.177, Automox Agent 2.7.29, Google Chrome 158.0.8127.37 and Twingate 2025.27.9401.

    Waiting out a slow-down wasn't triggered live, as Graph didn't throttle at this pace. That part rests on test_collection_pace.py.
assignee: steve
label:
- improvement
priority: medium
task_status: review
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
- [x] A read can carry a pace; follow-on reads keep to it (tests with a fake service that answers 429 above a rate).
- [x] A 429 with Retry-After during a run is waited out up to the bound, and the run completes.
- [ ] Production: the Intune Devices feed with the beta detectedApps follow-on read, paced, completes daily, and devices show their software (COM-2503 step 4).

## Notes
- On the chain? Probably not: no migration if the pace lives in the read's JSON. It may touch the feed API's schema text, so check before merging.
- Logged To do; don't start until Steve says.