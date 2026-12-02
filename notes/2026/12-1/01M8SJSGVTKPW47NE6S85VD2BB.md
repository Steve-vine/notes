---
id: 01M8SJSGVTKPW47NE6S85VD2BB
created: 2026-12-01T19:55:01.370043Z
updated: 2026-12-02T02:19:43.497987Z
type: task
title: The Vendor Portal and Polaris's public address rate-limit each visitor, not everyone together
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2355
sprint: s5b5ggc
comments:
- id: 01M8T0604HJS8RFDZNYPHBZXCN
  author: Steve Vine
  at: 2026-12-01T23:49:01.713756Z
  text: |-
    Built and merged: PR #2365 (0ea262346 on main). No migration. Nothing on staging or production was changed: the route edits are Steve's (below).

    **Chosen: Option 2**, the public hostnames going straight from the tunnel to Compass's front end, as the agent door already does in production. Compass's existing rule then picks the address Cloudflare wrote, and an address a visitor writes into the request can't choose their bucket.
    - Option 1 (Traefik trusts the connector) is the right fix for every app behind the tunnel, but it's a platform/CAB change. Recommendation only (below).
    - Option 3 (reading Cloudflare's own header) was rejected, because other things than the tunnel can reach those hosts.

    What changes:
    - **The bare Vendor Portal address now redirects properly.** This was a real bug: on staging, `https://vendor-portal.citops.net/` sent you to `http://vendor-portal.citops.net:8080/vendor-portal`. Compass's redirects now give only the path, so they work whatever sits in front. **This fix must be released before production's Vendor Portal route skips Traefik.**
    - The portal host check script now checks where the redirect goes.
    - **Proven on staging** by reading the rate-limit counters on the assistant's host:
      - through the current route (Traefik), a visitor (81.2.69.162) was counted as 10.42.0.1;
      - sent straight to the front end, each visitor got their own counter;
      - a visitor who wrote someone else's address in front of their own was still counted under their own.
    - ADR 0120 has an Amended block, and the production guide has a new section, *The public hostnames go straight to the frontend*.

    **Finding:** the Vendor Portal limits nobody per address today, because a supplier's link is their key. So the per-visitor fix matters now for the assistant's sign-in steps (and the agent door, and a Trust Centre once published). Moving the Vendor Portal's route as well is recommended, for one rule on every public host, but can wait.

    **Steve to do:**
    - **Staging** (Cloudflare tunnel ▸ Public hostnames): `compass-mcp.citops.net` → HTTP `10.43.56.56:80`, as in COM-2353.
    - **Production**, with steps in `scripts/infra/production/README.md`:
      1. `compass-mcp.moneypenny.uk` → HTTP `compass-frontend.compass-prod.svc.cluster.local:80`, Host Header empty (no release needed). Check that `/.well-known/oauth-authorization-server` answers, `/login` gives 404, and claude.ai and Copilot still list their tools.
      2. `vendor-portal.moneypenny.uk` → the same, but **only after a release containing this fix**. Check that `/` gives a 302 to `/vendor-portal`, and that a supplier's link opens.
      3. Prove it: POST `https://compass-mcp.moneypenny.uk/api/oauth/token` once from each of two networks; `valkey-cli -n 2 --scan --pattern 'ratelimit:assistant-token:*'` then shows one key per address.
      4. Later tidy-up: the old Traefik Ingresses and the vendor-portal-root middleware in devops.application.compass. Keep them until the routes are proven, so rollback is just undoing the Cloudflare edit.
    - **CAB recommendation (Option 1):** the platform Traefik trusts forwarded headers from the cloudflared pods only, never the whole cluster range, because Twingate traffic shares it.
- id: 01M8T8SY09RA7JQN40ZNCCC0EM
  author: Steve Vine
  at: 2026-12-02T02:19:43.497687Z
  text: |-
    Pre-UAT: **Passed** for what can be checked now (the Vendor Portal's bare address). **Couldn't check** the per-visitor counting, which needs Steve's Cloudflare route change first.

    1. **The bare Vendor Portal address now redirects properly.** On staging, `https://vendor-portal.citops.net/` answers 302 with the address given as a path only (`/vendor-portal`). In the browser it lands on `https://vendor-portal.citops.net/vendor-portal`. Before, it sent you to `http://vendor-portal.citops.net:8080/vendor-portal`. With no supplier link it shows "This link is no longer valid", as expected.
    2. The assistant's host still answers as the build note describes: `https://compass-mcp.citops.net/.well-known/oauth-authorization-server` gives 200, and `/login` gives 404.
    3. **Couldn't check:** whether each visitor is counted on their own. The staging tunnel still sends traffic to Traefik (`localhost:80`, per the tunnel's log on g5 at 00:00 2 Dec), so every visitor still arrives as one address.

    **Steve to do:**
    - **Staging** (Cloudflare tunnel ▸ Public hostnames): `compass-mcp.citops.net` → HTTP `10.43.56.56:80`, Host Header empty (the same as COM-2353).
    - **Production**, following scripts/infra/production/README.md → "The public hostnames go straight to the frontend":
      1. `compass-mcp.moneypenny.uk` → HTTP `compass-frontend.compass-prod.svc.cluster.local:80`, Host Header empty. Then check that `/.well-known/oauth-authorization-server` answers, `/login` gives 404, and claude.ai and Copilot still list their tools.
      2. `vendor-portal.moneypenny.uk` → the same, **only after a release that contains this fix**. Then check that `/` gives a 302 to `/vendor-portal` and that a supplier's link opens.
      3. Prove it: POST to `https://compass-mcp.moneypenny.uk/api/oauth/token` once from each of two networks. The valkey scan for `ratelimit:assistant-token:*` should then show one key per address.
    - CAB recommendation, as in the build note: the platform Traefik should trust forwarded headers from the cloudflared pods only.

    Screenshot: ~/compass-uat/sprint-136/COM-2355/COM-2355-1-vendor-portal-root-redirect.png. Nothing was changed on staging, production or Cloudflare.
assignee: steve
label:
- bug
priority: low
task_status: review
---
**Independent** (platform configuration, possibly a Compass fallback; no migration, no API change). Found 30 Nov while publishing production's agent door (COM-2256 session).

## What's wrong
Compass limits some things anyone on the internet can do per visitor: asking for access on a Trust Centre page, the Vendor Portal's unauthenticated steps, the assistant's sign-in steps. It tells visitors apart by their address, read from the forwarding header (the right-most public address).

In production, `vendor-portal.moneypenny.uk` and `compass-mcp.moneypenny.uk` come through the Cloudflare Tunnel to **Traefik**. Production's Traefik doesn't trust forwarded headers, so it replaces each visitor's real address with the Cloudflare connector's internal one. Compass therefore sees every supplier and every AI assistant's cloud as the same few internal addresses, and each limit is shared by all of them: one busy visitor can use up everyone's allowance, and the limits can't single out an abuser. (Staging's Traefik is the same.)

## Options
1. **Traefik trusts the connector:** the platform's Traefik (devops.library.crossplane appcluster template) trusts forwarded headers from the cloudflared pods only. That fixes it for every app behind the tunnel. The trust must be narrow: the pods share the cluster network's addresses with traffic arriving through Twingate, so trusting the whole range would let anyone inside the network fake an address. A platform change through CAB.
2. **Those two routes skip Traefik**, like the agent door: the tunnel goes straight to `compass-frontend`. Simpler, Compass-only; loses Traefik's middlewares (the Vendor Portal's root redirect, which Compass now does itself since 0.4.0).
3. **Compass reads Cloudflare's own header** (`CF-Connecting-IP`) on those hostnames. Only safe if nothing but the tunnel can reach them.

**Done when:** in production, two visitors from different addresses on the Vendor Portal (or the assistant's sign-in) are counted separately; an address written into the request by the visitor still can't choose which bucket it lands in.