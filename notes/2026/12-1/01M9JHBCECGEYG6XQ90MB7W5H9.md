---
id: 01M9JHBCECGEYG6XQ90MB7W5H9
created: 2026-12-11T12:30:50.316628Z
updated: 2026-12-11T17:01:33.687496Z
type: task
title: 'Jamf Pro Collection integration on production: a read-only API client and a Devices feed of the Macs (serial, model, macOS, user, last check-in, managed, FileVault, installed apps)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2532
sprint: sajrxtp
blocked_by:
- 01M9JHMEFB0N8503TSSAWRTWFV
comments:
- id: 01M9JHMJWDSMBMVM59A39P56PN
  author: Steve Vine
  at: 2026-12-11T12:35:51.821791Z
  text: |-
    11 Dec: Steve added the Moneypenny account. The test failed: "The token address refused the client ID and secret (401). The service said: invalid_client". This is the expected risk: Jamf wants client_id and client_secret as form fields (its setup string says content_type application/x-www-form-urlencoded), and Compass sends them as HTTP Basic.

    Blocked by COM-2533 (a general "send in the token request" option). Once it's released: set Jamf Pro to that option, re-test the account, then step 4 (the Devices feed).
- id: 01M9JX9RJXK3JRW6BC77Y8H6ZA
  author: Steve Vine
  at: 2026-12-11T15:59:40.125727Z
  text: |-
    11 Dec ~16:00, on v0.43.0. The sign-in works with COM-2533's "In the token request", and the Jamf Pro account is green.

    I set up the Devices feed through Polaris. It's waiting for Steve's approval.
    - **Read:** /api/v1/computers-inventory with section=GENERAL,HARDWARE,OPERATING_SYSTEM,DISK_ENCRYPTION,USER_AND_LOCATION,APPLICATIONS. Pages through the integration's page_number paging, 100 a page.
      - The sections are comma-separated in one section parameter. Compass keeps one value per query name, so writing section= six times would keep only the last. Jamf accepts the comma form: every section came back.
    - **Mapping:**
      - id → id; general.name → name; hardware.serialNumber → serial number; hardware.make → make (default Apple); hardware.model → model
      - operatingSystem.name → operating system (default macOS); operatingSystem.version → OS version
      - userAndLocation.email, else username → primary user; general.lastReportedIp → IP address
      - general.initialEntryDate → first seen; general.lastContactTime → last seen
      - general.remoteManagement.managed → managed
      - diskEncryption.bootPartitionEncryptionDetails.partitionFileVault2State → encrypted (ENCRYPTED yes; UNENCRYPTED, DECRYPTED, DECRYPTING and INELIGIBLE no; anything else doesn't say)
      - general.jamfBinaryVersion → agent version
      - applications → installed software (name and version)
    - **Schedule:** every six hours. It closes a Mac when a complete read no longer has it.

    **Preview:** 19 items, 19 mapped, no problems, 19 new sightings.
    - Example: MAC-00001, serial MVYJJ90MKP, MacBook Pro 14" M3 Pro, macOS 27.2.1, Joe.Newton@, last contact today, managed, FileVault on, 96 apps.
    - MAC-00004 (FVFG1L0MQ05F) last checked in to Jamf on 19 Aug and isn't managed: likely a retired Mac to tidy in Jamf.
    - Most Macs already have a serial number in Compass from Automox or SentinelOne, so Jamf's sightings should join them by serial on the first run.

    Still to do:
    - Steve approves the feed on screen, then we check the first run.
    - Macs currently fail CHB-43 "Workstations report in" with "Not in Intune · Devices", because Jamf, not Intune, manages them. Once Jamf is a source, that check should accept Intune or Jamf for a Mac. That's a decision for Steve.
    - Add the Jamf API client secret to the Secrets register (Steve).
- id: 01M9JXYZPT42DRBD2Y78P5QH8T
  author: Steve Vine
  at: 2026-12-11T16:11:15.546642Z
  text: |-
    11 Dec 16:03: Steve approved the Jamf Pro · Devices feed, and its first run applied: 19 items, 19 mapped, 19 new sightings, no problems, in under a minute.

    All 19 joined a device already in Compass; none stands alone.
    - **16 joined by serial number:** MAC-00001, 02, 04, 06, 10, 11, 12, 13, 15, 16, 18, 19, 20, 32, 33 and 36, to rows from Automox and SentinelOne.
    - **3 joined by name:** MAC-00034, 35 and 37, to Entra ID rows whose name no other device has.
    - Each Mac now has Jamf's answers. FileVault reads encrypted on every one except MAC-00034, a Mac assigned to InStock@ that last checked in on 30 Apr and isn't encrypted.

    Stale in Jamf, to tidy (Steve):
    - MAC-00004: last 19 Aug, not managed
    - MAC-00034: last 30 Apr, not encrypted
    - MAC-00035: last 28 Sep 2025
    - MAC-00037: last 6 Feb

    **For Steve: Macs and the Intune-based answers.** Entra ID's "managed" and "compliant" for a Mac come from Intune, which doesn't manage the Macs.
    - Every Mac fails CHB-38 ("Not compliant: Entra ID") and CHB-43 ("Not in Intune · Devices").
    - Where Entra ID says "not managed" and Jamf says managed, the worse answer counts (e.g. MAC-00032 and MAC-00033).
    - Two ways out:
      1. Let the checks accept Jamf in place of Intune for a Mac.
      2. Turn on Jamf's device-compliance link with Intune, so Entra ID gets a real answer for Macs.
- id: 01M9K0V33QJGW7XS27M87XNSQC
  author: Steve Vine
  at: 2026-12-11T17:01:33.687204Z
  text: |-
    11 Dec ~17:15 (testing session): all Done-whens are met, so I've moved this to Review. Ready for Steve to move it to Done.
    - **Secret:** SEC-23 "Jamf Pro · Jamf Pro: Compass's key" is in the Secrets register, owner Steve, rotated yearly (next due 11 Dec 2027).
      - It's recorded as long-lived because Jamf API client secrets have no expiry of their own. The yearly rotation stands in for the expiry.
    - **Sign-in:** green with "In the token request" (COM-2533).
    - **Devices feed:** approved; the first run brought in 19 Macs with their apps, all joined (16 by serial, 3 by name).

    The CHB-43 problem that adding Jamf exposed is COM-2534. Tidying stale Macs in Jamf (MAC-00004/34/35/37) is Steve's housekeeping, not part of this task.
assignee: steve
label:
- feature
priority: medium
task_status: review
---
Steve, 11 Dec: "We use JAMF for managing Macs, could we add a feed from JAMF as well?" A companion to COM-2503 (Intune). **Configuration only**, unless the sign-in needs a general option (below).

## Steps
1. **Jamf Pro (Steve):** done 11 Dec.
   - API role "Compass – read" with **Read Computers** only.
   - API client "Compass Collection", access token lifetime 1,800 s.
   - Secret to go in the Secrets register with its expiry.
2. **Compass (Claude via Polaris):** done 11 Dec. "Jamf Pro" integration, https://compass.moneypenny.uk/admin/integrations/collection/6df02f21-cb60-480d-b698-ac748c051f94:
   - base https://moneypenny.jamfcloud.com;
   - client credentials at /api/oauth/token;
   - page_number paging (page from 0, page-size 100, results, totalCount);
   - test read /api/v1/computers-inventory?section=GENERAL&page-size=1.
3. **Steve:** adds the Moneypenny account (client ID + secret) on screen and tests.
   - **Risk:** Compass sends the client ID and secret as HTTP Basic. Jamf documents them in the form body. If the token address refuses, that needs a general option to send them in the form (a new task), not Jamf code.
4. **Devices feed (Claude):** one read, /api/v1/computers-inventory with sections GENERAL, HARDWARE, OPERATING_SYSTEM, DISK_ENCRYPTION, USER_AND_LOCATION and APPLICATIONS.
   - Map: id; general.name; hardware serial, make, model; OS name and version; user email; enrolled → first seen; lastContactTime → last seen; managed from remoteManagement.managed; encrypted from the FileVault state; software from applications (name, version).
   - Compliant: Jamf doesn't say.
   - Daily; closes by missing. Preview, then Steve approves.

## Done when
- [x] The API client is read-only and its secret is in the Secrets register with an expiry.
- [x] The integration tests OK on production.
- [x] The Devices feed is previewed and approved; its first run brings the Macs in, with their software, joined to their Entra ID devices where certain, and "Same device as…?" suggested otherwise.

## Notes
- Independent (configuration only).
- Macs' Entra ID records rarely carry a serial number, so most will join by name; duplicates like MAC-00001 get suggestions.