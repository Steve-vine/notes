---
id: 01MA1HNDM1D58RCWM7M3G3RW48
created: 2026-12-17T08:24:55.681276Z
updated: 2026-12-17T19:15:07.837189Z
type: task
title: A person's window in Access Control shows whether they have MFA, and which methods they have registered
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2593
sprint: s7jttha
comments:
- id: 01MA2GWSXPP6C7DZ5KP0P7DBH6
  author: Steve Vine
  at: 2026-12-17T17:30:43.510332Z
  text: |-
    Built and merged: PR #2584.

    - A person's window now says whether they have MFA, and lists the methods they have registered, one per line, in plain names.
    - It tells apart: registered, methods registered that don't count as MFA, nothing registered, not known (the directory hasn't said), and accounts it doesn't apply to.
    - Polaris gives the same answer for a person.

    Not on staging yet: it goes with the rest of sprint 142. HubSpot's window on production can only be checked after a release.
- id: 01MA2PVZDX12W1TZHYCPDE78JW
  author: Steve Vine
  at: 2026-12-17T19:15:07.836984Z
  text: |-
    Pre-UAT on staging (39a49677d), 17 Dec, as E2E Admin A, opening real people's windows on Access Control ▸ Users.

    PASSED, with the time it was read shown where there is an answer:
    - Registered, with the methods: both HubSpot accounts. One has a mobile phone (text message or call), the other has Microsoft Authenticator and an authenticator app code.
    - Not registered.
    - Not known: "Compass hasn't read this account: it wasn't in Microsoft's latest list of MFA registrations."
    - Doesn't apply: an account only in on-premises Active Directory.

    COULDN'T CHECK:
    - Methods registered that policy doesn't accept: nobody on staging is in that state. Covered by the automated tests.
    - Polaris's answer: needs the AI provider. Steve, ask "does the HubSpot account have MFA set up?"
    - The HubSpot window on production: needs a release.

    Screenshots: ~/compass-uat/sprint-142/COM-2593/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**On the chain** (API change; no migration expected, the data is already held). Raised by Steve on production, 17 Dec 2026, looking at the HubSpot service account.

## What's wrong
Opening a person in Access Control doesn't say whether they have MFA. Compass already reads it from Entra, but only reports and the MFA checks use it. To answer "does this account have MFA?", Steve has to build a report.

## What people see after the fix
The person's window gains an **MFA** fact, with one of these answers:
- **Registered**
- **Registered, but not accepted by policy**: a method is enrolled that the tenant's policy won't accept
- **Not registered**
- **Not known**, with the reason: Compass hasn't read this account, or Microsoft refused the read

With it:
- **Methods registered**, one per line in plain words (Microsoft Authenticator, Text message, Passkey). A method Compass has no name for shows as Microsoft names it.
- **Default method**, only when there is one.
- **As of**, the date it was last read.

An account held only in on-premises AD has no Entra MFA, so the window says that instead of "Not registered".

## Done when
- [ ] HubSpot's window on production shows MFA as Registered, with its methods listed one per line.
- [ ] An account with no MFA reads Not registered.
- [ ] An account Compass hasn't read reads Not known with the reason, never Not registered.
- [ ] An account registered with a method policy won't accept reads differently from both Registered and Not registered.
- [ ] An AD-only account says MFA doesn't apply to it.
- [ ] Polaris gives the same answer when asked about a person.
- [ ] Tests cover each of the answers above, and a method with no plain name.

## Notes (technical)
- Data: `DirectoryUserAuthMethods` (`is_mfa_registered`, `is_mfa_capable`, `methods_registered`, `default_method`, `observed_at`), filled by `tasks/auth_methods_sweep.py`. **No row means unknown, never "no MFA"** (COM-497).
- API: add it to `DirectoryUserDetailOut`, or to the account facts behind `PersonAccountFacts`. Regenerate the contract.
- Screen: `access/UserDetailModal.tsx`. Error or warning text uses adaptive colours, not fixed dark shades.
- Polaris: `access_get_user` in `assistant/tools/access_directory.py`.
- The report catalogue has no field for the registered methods. That isn't part of this task.
