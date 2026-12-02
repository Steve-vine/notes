---
id: 01M8GK8RQRRWZ0X4FYR7D7FRM4
created: 2026-11-28T08:10:11.064442Z
updated: 2026-12-02T02:18:58.046326Z
type: task
title: Local user password reset
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2222
sprint: s5b5ggc
comments:
- id: 01M8SGN5GXH9X32XNP6Y7R1TQP
  author: Steve Vine
  at: 2026-12-01T19:17:41.532886Z
  text: |-
    Built and merged: PR #2352 (e4ec05a37 on main). Migration 0986_must_change_password (after 0985).

    What people now see:
    - **Change password** on their own menu (the initials in the top bar), for local accounts only. It asks for the current password and the new one twice: at least 12 characters, and not the current one. On success: "Password changed. You're still signed in here, and signed out everywhere else." Microsoft-sign-in accounts don't see it.
    - **A password someone else set must be changed.** After an admin creates a local account or uses **Reset password**, the person's next sign-in goes straight to **Choose a new password** (the password they were given, then a new one twice). Nothing else in Compass opens and the API refuses other calls ("Choose a new password before you go on…"). Afterwards Compass opens where they were going.
    - **Admin ▸ Users** shows "Must choose a new password" under the person until they do, and the Reset password and Add user dialogs say the person will choose their own.
    - **Activity log:** "changed their password" (including a change through the emailed reset link, now logged too); an admin reset reads "reset the password for X, who was asked to choose a new password". The password is never logged.
    - **Forgot password? and its email** work as before, and a reset by email also clears the "must choose" mark.
    - **The Browser smoke's test accounts** are never left needing a new password. The setup script chooses a fresh one after creating or resetting an account, and if one is ever left marked the smoke stops at once with a clear message.

    Decisions:
    - **Machine access isn't held back.** API keys and assistant connections keep working while a person must choose a new password; only the browser session is held. They are credentials the person made, and an admin reset already left them working (COM-405). Polaris and connecting a new assistant start from the browser session, so they wait.
    - **The new password must differ from the current one**, so the admin's one-time password can't be kept.
    - Existing accounts start unmarked; the command-line bootstrap admin is never marked.
    - No new ADR: ADR 0007 has an Amended block.
- id: 01M8T8RHKYS64K1PRN1TWKGCWG
  author: Steve Vine
  at: 2026-12-02T02:18:58.046112Z
  text: |-
    Pre-UAT: **Passed, except** one small display defect (below) and one step I couldn't check (a Microsoft sign-in account). Staging 958a8994e, as E2E Admin A plus a throwaway local account I made for this, "COM-2222 pre-UAT throwaway" (com-2222-preuat@example.com, Viewer). No shared test account's password was touched.

    What I did and saw:
    1. **Admin ▸ Users ▸ Create user** with an initial password. The dialog says "They choose their own when they first sign in". The new row shows "Must choose a new password".
    2. **Signed in as the throwaway with the given password.** It went straight to "Choose a new password" ("An administrator set your password, so choose your own before you go on"). Opening /risks or /inventory brought me back to that page, with the address remembered. Other API calls were refused (403, "Choose a new password before you go on: your password was set by an administrator."). The user's own details still loaded.
    3. **On Choose a new password:** a wrong given password was refused ("Your current password is not right"). Re-using the given password was refused ("Choose a password different from your current one"). A valid new one opened Compass on /risks, where I'd been going. In Admin ▸ Users the mark had cleared.
    4. **Change password** is on the person's own menu (Preferences / Change password / Log out). A wrong current password was refused. The right one worked: "Password changed. You're still signed in here, and signed out everywhere else." The browser session stayed signed in. A second session I'd opened beforehand, outside the browser, was signed out (it now gets "Not authenticated"). The old password no longer signs in ("Invalid email or password"); the new one does.
    5. **Admin ▸ Users ▸ Reset password:** the dialog explains the person must choose their own, and API tokens keep working. The new password is shown once. The pre-reset password then stopped working. Signing in with the one-time password led only to Choose a new password, and other screens and API calls were refused. After choosing a new one, Compass opened where I'd been going (/inventory).
    6. **Activity log** (E2E Test Company): "created user COM-2222 pre-UAT throwaway", "changed their password" (three times), and "reset the password for COM-2222 pre-UAT throwaway, who was asked to choose a new password". No password appears anywhere in it.
    7. **Test accounts:** none of the E2E accounts shows "Must choose a new password" in Admin ▸ Users. This build's Browser smoke was green (42/42), so it signed in every test account.

    **Defect (small):** after **Reset password ▸ Done**, the Users list doesn't show "Must choose a new password" under the person until the page is reloaded. I saw this twice; 4 seconds after Done it still wasn't there, and after a reload it was. It does show at once after Create user. Screenshot: COM-2222-11-after-reset-list-not-updated.png.

    **Couldn't check:** that a Microsoft (Entra/SSO) account sees no Change password. The pre-UAT browser can only sign in with local accounts. Steve: open your own menu while signed in with Microsoft and check that Change password isn't there.

    Clean-up: the throwaway account has been **deleted** (Admin ▸ Users ▸ Delete permanently). Its activity entries stay in the log by name.

    Screenshots: ~/compass-uat/sprint-136/COM-2222/. COM-2222-7-reset-shows-once.png shows the deleted account's one-time password, which no longer works.
assignee: steve
label: null
priority: medium
task_status: review
---
There is currently no way for local users to reset their passwords.

**On the chain** (a "must choose a new password" mark on an account: a migration and an API change). Scope written 1 Dec from what's there.

## What's there now
- The sign-in page has **Forgot password?**, which emails a reset link to an active local account (Entra accounts have no password), and the reset page sets a new password and signs out every other session.
- **Admin ▸ Users ▸ Reset password** makes a new password and shows it to the admin once.
- Compass can change a signed-in person's own password (current password + new one), but **no screen offers it**. So a local user who knows their password can't change it, and someone given a password by an admin keeps using it.

## What people see
- **Change password** on the person's own menu (their name in the top bar ▸ Preferences / account), for local accounts only. It asks for the current password and the new one twice, applies the same password rules as the reset page, says so when it's done, and keeps this session while signing out the person's other sessions. Entra and SSO accounts don't see it: their password is changed in Microsoft.
- **A password someone else set must be changed.** After an admin creates a local account with an initial password, or uses Reset password, the person's next sign-in goes straight to **Choose a new password** before anything else, with the same rules. Nothing else in Compass opens until it's done, and the API refuses other calls with a clear message.
- Forgot password? and its email stay as they are. Each change is in the activity log ("changed their password", "was asked to choose a new password after an admin reset"), never with the password.

**Done when:** on staging, as a local test account: Change password with the wrong current password is refused and with the right one works, and the old password no longer signs in; another open session is signed out; after Admin ▸ Users ▸ Reset password, signing in with the one-time password leads only to Choose a new password, other screens and API calls are refused until it's done, and afterwards Compass opens normally; an Entra/SSO account sees no Change password; and the Browser smoke crawl still signs in every test account (none of which may be left needing a new password).