---
id: 01M9JHMEFB0N8503TSSAWRTWFV
created: 2026-12-11T12:35:47.307782Z
updated: 2026-12-11T12:54:11.52846Z
type: task
title: A client-credentials sign-in can send the client ID and secret in the token request's form, for services that refuse them as HTTP Basic
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2533
sprint: sajrxtp
assignee: steve
label:
- improvement
priority: medium
task_status: active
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
- [ ] The setting exists on screen and through Polaris; the default is Basic.
- [ ] Tests: a fake token address that accepts only form fields signs in with the setting and refuses without it; existing Basic integrations are unchanged.
- [ ] Production, after release: Jamf Pro (COM-2532) is set to "In the token request" and its account tests green.

## Notes
- Probably on the chain only if the setting needs a column. If it lives in the definition's JSON, it's independent, but it changes the integration API schema (OpenAPI drift), so check before merging.