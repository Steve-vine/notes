---
id: 01M8GK8RQRRWZ0X4FYR7D7FRM4
created: 2026-11-28T08:10:11.064442Z
updated: 2026-12-01T16:37:54.235475Z
type: task
title: Local user password reset
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2222
sprint: s5b5ggc
assignee: steve
label: null
priority: medium
task_status: active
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