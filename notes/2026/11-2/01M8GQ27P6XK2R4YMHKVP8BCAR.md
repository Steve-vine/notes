---
id: 01M8GQ27P6XK2R4YMHKVP8BCAR
created: 2026-11-28T09:16:31.302973Z
updated: 2026-11-28T19:29:40.695458Z
type: task
title: 'Action integration of the Web/API family: a web service scripts can change things in, signed in the ways a Collection integration can be'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2227
sprint: s09wwd3
comments:
- id: 01M8H0WTSZ4BVEDFK14GTAX72D
  author: Steve Vine
  at: 2026-11-28T12:08:20.031351Z
  text: 'Done in PR #2235 (merged). Admin ▸ Integrations ▸ Action ▸ Add now asks Web/API or Server. Web/API gives the same address-and-sign-in form a Collection integration uses (API key in a header or in several headers, bearer token, basic, OAuth client credentials, app sign-in; fixed headers; a test request), with the key below it. The key is entered once, never shown again, and goes in the Secrets register. One small thing: the register still describes the secret as a "password" even when it''s an API key. It reads "Can change things", with "Compass can do whatever this key is allowed to do. Grant it only what your scripts need." Test connection makes the test request from the worker and says what answered ("Signed in to api.example.com: 200"). Private addresses still need approving under Internal addresses. A SQL script can''t use it. Compass now has a single place that sends an API call with the integration''s key, so a script never sees the key. That send is never retried and never follows a redirect, and the call can''t override the sign-in headers. PowerShell and Python (COM-2231/2232) will use it, so the "generator''s call sent and answered" part of Done-when can only be checked once those land.'
- id: 01M8HT4YTQEA1H1PR3Q9BCPZQ1
  author: Steve Vine
  at: 2026-11-28T19:29:40.695251Z
  text: |-
    Pre-UAT on staging (E2E Test Company): **Failed, now fixed forward.** I added a Web/API action integration for a public echo service (httpbin.org) with a made-up token. Test connection reported "Signed in to httpbin.org: 200". The token can't be read back: the page shows only its last four characters, and Polaris's listing omits it. A Python generator's API call to it was sent and answered (200), and the output was read from the answer.
    **Defect:** the echo service returned the request headers, and the run kept the token in its stored answer. Raised as COM-2240, fixed in #2248, and re-checked on staging: a new run shows "Authorization: (hidden)" and the token appears nowhere on it. The page's database wording went to COM-2243 and now reads "token set" and "makes the test request". Screenshots: ~/compass-uat/132/COM-2227/, COM-2240/.
assignee: steve
label:
- feature
priority: high
task_status: review
---
**On the chain.** After the Scripting phase 2 ADR (COM-2225) and the Web/API-or-Server task (COM-2226).

## What people see
- **Admin ▸ Integrations ▸ Action ▸ Add ▸ Web/API**: a web service's address and sign-in, set up as a Collection integration's are:
  - API key in a header (or several parts in several headers), bearer token, basic, OAuth client credentials, or app sign-in;
  - fixed headers;
  - a test request.
- It reads **Can change things**, with the same warning as a SQL one ("Compass can do whatever this key is allowed to do. Grant it only what your scripts need"), an owner, and an entry in the Secrets register. The key is entered once and never shown again.
- **Test connection** makes the test request and says what answered ("Signed in to api.cloudflare.com: 200"). It changes nothing.
- A private address must be approved under Internal addresses, as for every integration.
- **How it's used:** a PowerShell or Python script (COM-2231, COM-2232) builds an API call. **Compass sends it to this integration with its key**, so the script never sees the key, and reads the answer back. A SQL script can't use it. The integration lists the scripts that use it, and can't be deleted while one does.

**Done when:** on staging, an admin adds a Web/API action integration for a test API, Test connection reports it, the key can't be read back, and a generator script's API call to it is sent and answered.