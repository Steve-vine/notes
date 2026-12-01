---
id: 01M8SJSGVTKPW47NE6S85VD2BB
created: 2026-12-01T19:55:01.370043Z
updated: 2026-12-01T20:54:47.805515Z
type: task
title: The Vendor Portal and Polaris's public address rate-limit each visitor, not everyone together
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2355
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: low
task_status: backlog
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