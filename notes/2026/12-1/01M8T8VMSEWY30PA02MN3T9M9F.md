---
id: 01M8T8VMSEWY30PA02MN3T9M9F
created: 2026-12-02T02:20:39.598887Z
updated: 2026-12-02T03:41:28.042945Z
type: task
title: After Reset password, Admin ▸ Users shows "Must choose a new password" straight away, and the staging tunnel notes say which routes are still waiting on the Cloudflare change
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2364
sprint: s5b5ggc
comments:
- id: 01M8T9YFMYT8FE2CVJMQFD296P
  author: Steve Vine
  at: 2026-12-02T02:39:41.214175Z
  text: |-
    Built and merged: PR #2375 (99190e21f on main). Screen and docs only.

    What people now see:
    - After **Admin ▸ Users ▸ Reset password**, the person's row shows "Must choose a new password" as soon as the new password appears in the dialog, with no reload, the same as after Create user. The dialog itself is unchanged.
    - `scripts/infra/README.md` ▸ *Staging's Cloudflare Tunnel* now says plainly that agent.citops.net and compass-mcp.citops.net both still go to Traefik (`localhost:80`) today. A table puts each hostname's route today beside the route waiting for Steve (`10.43.56.56:80`). It gives the steps, the undo (set each back to `HTTP localhost:80`) and "update the table afterwards". It also says the `10.42.0.0/24` allowed address must stay until the change is made.
    - "Production's tunnel does the same" now reads "Production's guide asks for the same", because whether production's route has changed couldn't be confirmed.

    A new vitest fails if the refresh is removed. Staging check after the redeploy.
- id: 01M8TDFKKANPN0XDSDX4EFN7E5
  author: Steve Vine
  at: 2026-12-02T03:41:28.042722Z
  text: |-
    Pre-UAT: **Passed** (staging 2bcb6e1c2, E2E Admin A, E2E Test Company)

    1. Admin ▸ Users ▸ Create user: I made the throwaway local account com-2364-preuat@example.com (Viewer). Its row showed "Must choose a new password" straight away, as before.
    2. I signed in as that account and chose a new password, so its row read plain "Active".
    3. Back as E2E Admin A, I used Reset password on that row. The dialog was headed with that account, and I confirmed. With the new-password dialog still open, the row underneath already read "Active · Must choose a new password". After Done it still showed, with no reload.
    4. I then deleted the account ("Delete permanently"). It is gone from the list. No shared test account was touched.
    5. README: on origin/main, scripts/infra/README.md ▸ Staging's Cloudflare Tunnel reads correctly. It says both hostnames still go to Traefik (http://localhost:80) today, and the change to http://10.43.56.56:80 "has not been made yet". The table puts each hostname's route today beside the route waiting for Steve. It gives the steps, the undo (back to HTTP localhost:80) and "update the table afterwards", and says to keep the 10.42.0.0/24 entry until then. This matches the connector's own last configuration on g5 (29 Nov: both hostnames → http://localhost:80).

    A small wording nit, not part of this task: the Delete user dialog says "Also going: 1 roles."

    Screenshot: ~/compass-uat/sprint-136/COM-2364/
assignee: steve
label:
- bug
priority: low
task_status: review
---
**Independent** (screen + docs, no migration). Found in sprint 136's pre-UAT on staging (958a8994e), 2 Dec.

## What happens
1. **COM-2222:** after **Admin ▸ Users ▸ Reset password ▸ Done**, the person's row doesn't show "Must choose a new password" until the page is reloaded (seen twice, over 4 seconds). After **Create user** it appears at once. Screenshot: ~/compass-uat/sprint-136/COM-2222/COM-2222-11-after-reset-list-not-updated.png
2. **COM-2353:** `scripts/infra/README.md` ▸ *Staging's Cloudflare Tunnel* shows the new routes (agent.citops.net and compass-mcp.citops.net straight to the frontend) as if they were already live. They aren't: the route change is Steve's, in the Cloudflare dashboard, and the tunnel still sends both to Traefik (`localhost:80`).

## What should happen
1. Reset password refreshes the Users list when it finishes, as Create user does, so the mark shows at once.
2. The README says plainly what's live today (both hostnames → `localhost:80`, Traefik) and what's waiting for Steve (→ `10.43.56.56:80`), with the undo.

**Done when:** a vitest covers the list refreshing after a reset; on staging the mark appears without a reload; the README reads correctly.