---
id: 01MACABZ5PAP79EZM0MM6WSKRX
created: 2026-12-21T12:49:04.694433Z
updated: 2026-12-21T15:21:14.087036Z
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
assignee: steve
label:
- bug
priority: high
task_status: active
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