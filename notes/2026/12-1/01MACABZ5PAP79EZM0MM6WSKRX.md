---
id: 01MACABZ5PAP79EZM0MM6WSKRX
created: 2026-12-21T12:49:04.694433Z
updated: 2026-12-22T10:53:05.002492Z
type: task
title: 'Intune''s Devices feed has been broken since 20 Dec: Windows, iOS and Android devices are going stale'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2655
sprint: shmmcvn
comments:
- id: 01MACJWEGJEPNDXQZFSA51H4GT
  author: Steve Vine
  at: 2026-12-21T15:17:53.298102Z
  text: Track 1 (asset register) — first up, as a quick win. Built by the Track 1 builder started 21 Dec.
- id: 01MACNS1J9F2BF2BQFB1B6CX25
  author: Steve Vine
  at: 2026-12-21T16:08:27.464767Z
  text: |-
    Merged in PR #2650 (main a96ed4c52). Not on staging yet: the testing session coordinates that.

    What was wrong: on 20 Dec the device service answered "server error" once, when Compass asked for one laptop's installed apps. Compass didn't ask again, and that single failure failed the whole Intune Devices run. Production needs no change: the feed's run at 13:39 UTC on 21 Dec read normally (1,192 devices). Optional: a slower pace would avoid the throttling waits that run noted.

    What changes:
    - When a service answers with a passing fault (server error, bad gateway or gateway timeout), Compass asks again, the same way it already does when the service says it's busy.
    - If one device's details keep failing after that, the run still finishes. That device keeps what was last read about it, and the run's problems say how many devices it was. If more than ten fail, the run fails as before.
    - Inventory ▸ Devices shows an orange notice at the top while a Devices feed is Broken: "A Devices feed is broken". It names the feed and the date of its last good read, with how long ago. Integration admins get a link to the feed.
    - The integration's tile on Admin ▸ Integrations shows Needs attention with the same line while one of its feeds is Broken or hasn't read one of its lists for 3 days.
- id: 01MAEP49KA4EPTNEC9MDC0WSH5
  author: Steve Vine
  at: 2026-12-22T10:53:05.002175Z
  text: |-
    Pre-UAT pass, 22 Dec (staging d8ad002dc), E2E Test Company as E2E Admin A: Couldn't check. The tile part is seen working.

    Steps and what I saw:
    - Admin ▸ Integrations ▸ Collection: the Aikido tile reads "Needs attention" and "Issues in clouds feed is broken: what it fills is as of its last good read, 22 Dec 2026 (today)". That's right.
    - No Devices feed is broken in E2E, so I couldn't see the orange "A Devices feed is broken" notice on Inventory ▸ Devices. The retry of a passing 500 needs a real fault from a live service.

    For Steve: look at production's Intune Devices feed health after the release, and at the Devices notice the next time a Devices feed fails.

    Screenshots: ~/compass-uat/sprint-144/COM-2655/
assignee: steve
label:
- bug
priority: high
task_status: review
---
**What's wrong**
On production, Intune's **Devices** feed (Admin ▸ Integrations ▸ Intune ▸ Feeds) shows **Broken**. Its last run, on 20 Dec 2026 at 13:24 UTC, failed with an error from Microsoft's side ("internal server error 500"). Nothing has been read since. The Intune account's sign-in test is still OK; its last read was 19 Dec 13:09.

**Why it matters**
Intune is the only source for these on Windows, iOS and Android devices:
- managed and compliant, and the rules a device fails;
- encrypted (BitLocker);
- installed software.

Jamf covers only the 19 Macs. So for most of the fleet, these are frozen as of the last good run. Installed software feeds Discovered ▸ Software and each Software entry's Advisories (the devices "Not patched" counts). Those go stale too, and nothing on the Devices screens says so.

**Done when**
- Find out why the run fails. Is it a temporary Microsoft fault, a page of Graph's managedDevices or detectedApps the reader can't get past, throttling, or something in the request? Then fix it, or make the feed retry so a passing 500 doesn't leave it Broken.
- A feed that keeps failing is obvious where people look. Devices (and the Integrations tile) say the Intune data is as of its last good read and how long ago that was, rather than presenting it as current.
- After the fix, the feed runs successfully on production and Devices show fresh Intune data.

**Notes**
Found 21 Dec 2026 while mapping what feeds what on production (read-only). Every other feed was live and applied on its last run.