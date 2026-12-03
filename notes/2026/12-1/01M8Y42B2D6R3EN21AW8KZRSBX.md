---
id: 01M8Y42B2D6R3EN21AW8KZRSBX
created: 2026-12-03T14:13:53.869175Z
updated: 2026-12-03T20:14:33.219847Z
type: task
title: Overview's Dashboard is renamed Compliance Dashboard everywhere it's named (menu, page header, trail, Polaris), keeping its address so links, emails and pins still work, and its Vulnerabilities tile goes (vulnerabilities move to the Security Dashboard)
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2409
sprint: sy55wsa
comments:
- id: 01M8Y9N90WBENMEZF80PAETX5B
  author: Steve Vine
  at: 2026-12-03T15:51:37.243986Z
  text: |-
    Done — merged to main in PR #2417 (https://github.com/RootCause-IT/compass/pull/2417).

    What changed:
    - The Overview menu tile, page header, trail and Polaris all say "Compliance Dashboard", with the tile line "Company compliance posture at a glance."
    - The address is still /dashboard, so opening Compass, email links and pins still land on it. A pin saved as Dashboard now shows as Compliance Dashboard (pins are kept by address, and the name comes from the menu).
    - The Vulnerabilities tile is gone for everyone. The four tiles left close up two by two.
    - ADR 0152 has a dated amendment; the IA brief and the Browser smoke's role checks use the new name.

    Checked: ruff, prettier, eslint, tsc, and the full frontend suite (one known flaky flowchart test passes when run alone). Not yet on staging; it goes with the sprint.
- id: 01M8YRPQ830GHAFYGH2QD5D50W
  author: Steve Vine
  at: 2026-12-03T20:14:33.21947Z
  text: |-
    Pre-UAT on staging (7ea6c59ad), 3 Dec, as E2E Admin A in E2E Test Company: **Passed**.

    - Signing in lands on /dashboard, headed "Compliance Dashboard", same address as before.
    - The Overview menu tile reads "Compliance Dashboard", with "Company compliance posture at a glance."
    - No Vulnerabilities tile. Admin A can see Vulnerabilities, and the only vulnerability wording on the page is the Threat & Vulnerability Management row in the domain table.
    - Admin A's pin, saved as Dashboard, now shows as "Compliance Dashboard".
    - Browser smoke green.

    Note: on the landing page itself the top bar shows no trail, the same as before the rename, so "Overview › Compliance Dashboard" isn't visible there.

    Screenshots: ~/compass-uat/137/COM-2409/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**Independent** (screen and wording only: no migration, no API change). Steve asked for it on 3 Dec when planning sprint 137 "Security Dashboard": today's Dashboard is about compliance, and the new Security Dashboard sits beside it. Steve also decided on 3 Dec that the Vulnerabilities tile comes off the Compliance Dashboard, because the Security Dashboard covers vulnerabilities (COM-2410, COM-2412). Mock-up: https://claude.ai/artifact/2NBMf8HvVJDY9bbxbtWzVG (the "Overview menu: two dashboards" board).

## Why
Overview will have two dashboards. "Dashboard" alone no longer says which one you're on, and vulnerabilities belong with security, not compliance.

## What people see
- The Overview menu tile reads **Compliance Dashboard**, with the description "Company compliance posture at a glance."
- The page header and the trail read **Compliance Dashboard**.
- Polaris calls the screen the Compliance Dashboard.
- **The Vulnerabilities tile goes** (critical/high open, overdue, the 90-day line). The tiles left (Evidence Collection, Vendors, Inventory, Continuity) close up so there's no gap.
- **Unchanged:** everything else the page shows, who can see it, and its address. Opening Compass still lands on it, and so do email links that don't name a page. Anyone who pinned Dashboard keeps the pin, now named Compliance Dashboard. New people still start with it pinned.

**Assumption (my call):** the address stays `/dashboard`, so nothing that points at it breaks.

## Notes (technical)
- `components/nav.ts` NAV_ITEMS[0] label and note. The trail follows nav (`trailRoutes.ts`).
- `pages/DashboardPage.tsx` `PageHeader` (two places). `polaris/place.ts` screen label.
- Take `VulnerabilitySummaryCard` off DashboardPage. Keep the component if COM-2412 reuses it; delete it if not. Drop any vulnerability figures the dashboard API fetches only for that tile, and check `GET /dashboard` for anything vulnerability-only (if its response shape changes, it's an API change and joins the chain).
- Tool description wording that mentions "the dashboard" (`assistant/tools/inventory_technology.py`, `compliance.py` docstring). Leave backend route docstrings alone, or check for OpenAPI drift.
- Tests that look for the "Dashboard" heading or name, or for the Vulnerabilities tile: CompassMenu, menu, nav, PortalRouting, ErrorBoundary, kit, PolarisChat, promptFocus, DashboardPage. In e2e: phone.spec, roles.spec, screens.spec, crawl.ts. Also scripts/e2e/README.md.
- Docs: `brief/information-architecture.md` (Overview section). Amend ADR 0152's menu listing with a dated note; don't rewrite accepted ADRs.

**Done when:** on staging the Overview menu shows a Compliance Dashboard tile. Opening Compass lands on a page headed Compliance Dashboard, with a trail of Overview › Compliance Dashboard, at the same address as before, and no Vulnerabilities tile, even for someone who can see Vulnerabilities. A person who had Dashboard pinned sees it pinned as Compliance Dashboard. The Browser smoke is green.