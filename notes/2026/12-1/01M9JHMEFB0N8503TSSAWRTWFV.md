---
id: 01M9JHMEFB0N8503TSSAWRTWFV
created: 2026-12-11T12:35:47.307782Z
updated: 2026-12-11T15:59:32.176687Z
type: task
title: A client-credentials sign-in can send the client ID and secret in the token request's form, for services that refuse them as HTTP Basic
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2533
sprint: sajrxtp
comments:
- id: 01M9JMHCC38E4Q1EY2RJSFSB25
  author: Steve Vine
  at: 2026-12-11T13:26:32.579169Z
  text: |-
    Merged 11 Dec as 424aee9b1 (PR #2524). On the chain: migration 1027_token_in_form, and the integration API has token_auth. ADR 0148 is amended.

    What it does:
    - A client-credentials integration has a new setting, "How the ID and secret are sent", with the token address and scope:
      - "In a sign-in header (Basic)" is the default, so every existing integration is unchanged.
      - "In the token request" sends client_id and client_secret as fields of the token request's form.
      - Any other sign-in always keeps Basic.
    - Polaris sets it as token_auth (basic or form) on posture_add/update_collection_integration, and knows to choose form when a service's docs show the ID and secret in the request body or it answers invalid_client to Basic.
    - When a token address answers invalid_client, the account test adds, after what the service said: "If the ID and secret are right, try sending them in the token request: the integration's How the ID and secret are sent." The hint reverses when the integration is already set to the token request.
    - The secret is never logged or shown, either way. COM-2531's token renewal works either way.

    Tests:
    - test_collection_integrations.py: a fake token address that takes only form fields refuses Basic with the hint and without the secret, then signs in once the setting is the token request. A bearer integration keeps basic.
    - test_collection_pace.py: a form-sent token lapses mid-run and a new one is fetched.
    - test_collection_service_said.py, and DefinitionForm.test.tsx for the screen.
    The backend unit suite passed, and PR CI was green.

    Production after release (COM-2532): set Jamf Pro to "In the token request", then test its account.
- id: 01M9JNYYX74CJ206SJ2DBFQ987
  author: Steve Vine
  at: 2026-12-11T13:51:26.119373Z
  text: |-
    Staging check passed on 424aee9b1 (11 Dec ~13:51).
    - The migration applied: every integration reads token_auth "basic", and the existing accounts (Fake Intune, Fake Automox, Fake SentinelOne, the CRM database) still test green.
    - Fake Intune's Settings tab shows "How the ID and secret are sent: In a sign-in header (Basic)" under Scope, with its hint line.
    Screenshot: ~/compass-uat/sajrxtp/COM-2533/com2533-setting.png.
    Staging has no service that needs "In the token request". The production check is Jamf Pro after release.
- id: 01M9JP5M5CG4EBVQSPF5MM5CAW
  author: Steve Vine
  at: 2026-12-11T13:55:04.491989Z
  text: |-
    Pre-UAT: Passed on staging (testing session, 424aee9b1, 11 Dec ~13:53–13:55, E2E Admin A). The production Done-when (Jamf) follows the release.

    - Fake Intune ▸ Settings: "How the ID and secret are sent" offers two choices: "In a sign-in header (Basic)", which was selected, and "In the token request".
    - I chose "In the token request" → Save and test every account. After a reload it still reads "In the token request", and Polaris shows token_auth "form".
    - With it set, the account test is still green: "Signed in. The test read answered with: @odata.context, value, @odata.nextLink". The fake token address, like Microsoft's, accepts the ID and secret as form fields, so the new way signs in end to end.
    - Put back to Basic → Save and test: token_auth "basic", and the account is green (13:54:32).

    Couldn't check on staging: the invalid_client hint. No staging token address refuses Basic, so the tests cover it. Jamf on production will show it.

    Minor, not a defect: after Save and test, the header line "Being read now: testing an account" stayed for ~30 s after the account already showed its new result, then cleared.

    Screenshot: ~/compass-uat/sajrxtp/COM-2533/com2533-form-signed-in.png.
- id: 01M9JX9GTG27HDMD5WBAGJ63WA
  author: Steve Vine
  at: 2026-12-11T15:59:32.17641Z
  text: |-
    Production Done-when: Passed (testing session, v0.43.0 on production, 11 Dec ~16:00).

    Jamf Pro had been failing to sign in: "The token address refused the client ID and secret (401). The service said: invalid_client".
    - I set "How the ID and secret are sent" to "In the token request" through Polaris; token_auth now reads form.
    - Saving re-tested the account, which is now green: "Signed in. The test read answered with: totalCount, results". The integration is Connected.
    - So Jamf needed the form way, and the general setting is enough. No code knows Jamf.
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Found 11 Dec 2026 setting up COM-2532 (Jamf Pro) on production.

## What's wrong
For "client ID and secret" sign-in, Compass always sends the pair as an HTTP Basic header to the token address (OAuth's client_secret_basic). Some services accept only the other standard way: `client_id` and `client_secret` as fields of the form-encoded token request (client_secret_post). Jamf Pro is one. Its API client setup shows `{"client_id": …, "client_secret": …, "grant_type": "client_credentials", "content_type": "application/x-www-form-urlencoded"}`, and its token address answers 401 `invalid_client` to Basic. So Steve's Jamf account test fails although the client and secret are right.

## What people see after this
- **A choice on the integration:** a client-credentials integration can say how the ID and secret are sent: "In a sign-in header (Basic)", the default and today's behaviour, or "In the token request". On screen in the integration's settings; Polaris can set it (posture_add/update_collection_integration).
- **A hint when the default is refused:** when a token address refuses Basic with `invalid_client`, the account test's message suggests trying "In the token request".

## Rules
- General: no service named in code (ADR 0147 §9 / 0148); an ADR 0148 amendment says what a definition can express.
- The default stays Basic, so every existing integration (Intune, Aikido, MongoDB Atlas) is unchanged.
- The secret is never logged or shown, in either form.
- Works with COM-2531's mid-run token renewal.

## Done when
- [x] The setting exists on screen and through Polaris; the default is Basic.
- [x] Tests: a fake token address that accepts only form fields signs in with the setting and refuses without it; existing Basic integrations are unchanged.
- [ ] Production, after release: Jamf Pro (COM-2532) is set to "In the token request" and its account tests green.

## Notes
- Probably on the chain only if the setting needs a column. If it lives in the definition's JSON, it's independent, but it changes the integration API schema (OpenAPI drift), so check before merging.
- It needed a column: on the chain (migration 1027_token_in_form).