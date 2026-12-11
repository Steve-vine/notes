---
id: 01M9JHBCECGEYG6XQ90MB7W5H9
created: 2026-12-11T12:30:50.316628Z
updated: 2026-12-11T12:35:52.527812Z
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
assignee: steve
label:
- feature
priority: medium
task_status: active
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
- [ ] The API client is read-only and its secret is in the Secrets register with an expiry.
- [ ] The integration tests OK on production.
- [ ] The Devices feed is previewed and approved; its first run brings the Macs in, with their software, joined to their Entra ID devices where certain, and "Same device as…?" suggested otherwise.

## Notes
- Independent (configuration only).
- Macs' Entra ID records rarely carry a serial number, so most will join by name; duplicates like MAC-00001 get suggestions.