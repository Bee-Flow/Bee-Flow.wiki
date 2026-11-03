# Nextcloud connector

The connector is the Nextcloud ExApp that bridges your Nextcloud to the Bee Flow service. It runs as a Docker container next to your Nextcloud, deployed and managed by [AppAPI](https://apps.nextcloud.com/apps/app_api).

- **Source**: [github.com/Bee-Flow/connector](https://github.com/Bee-Flow/connector)
- **License**: AGPL-3.0-or-later
- **Image**: `ghcr.io/bee-flow/connector:latest` (multi-arch: amd64, arm64)
- **App ID**: `bee_flow`
- **Port**: assigned by AppAPI and passed to the container as `APP_PORT` (8080 when unset)

## What it does

| Responsibility | Mechanism |
|----------------|-----------|
| Serve the Bee Flow web UI | Proxies the web app shell (the `agent-hub` frontend) from the frontend host: `beeflow.nl` while it talks to Bee Flow Cloud, your own web app URL when you set one for a self-hosted server. A copy baked into the image is the fallback |
| Authenticate users | Nextcloud session validated by AppAPI's signed proxy — no second login |
| Forward API calls | Reverse-proxy `^api/` and `^auth/` to the Bee Flow service over TLS |
| Call back into Nextcloud | HMAC-signed `/nc/*` proxy lets the Bee Flow service reach Files / Mail / Calendar / Deck / Talk on the user's behalf |
| Trigger automations | Registers Nextcloud `webhook_listeners` subscriptions (files, tags, calendar, Forms, Tables, Deck); forwards each delivery, signed, to the Bee Flow service |
| Sync users and groups | The Bee Flow service reads them through the signed `/nc/*` proxy (automatically every 6 hours, or **Sync now**); Nextcloud's user and group events cannot be webhooked |
| Run Nextcloud's AI features | Registers Bee Flow as a Task Processing provider, so the Nextcloud Assistant and apps that schedule AI tasks can use it |
| Add entries to Nextcloud's UI | A top-bar entry, Files right-click entries, an admin settings form under Administration settings → Artificial Intelligence, and a top-bar icon for each App Studio app published to the Nextcloud app menu |
| Answer in Talk | A Talk bot that replies when someone @mentions it in a conversation it was added to |

## Deployment topology

```
                ┌──────────────────────────────┐
                │  Browser (Nextcloud UI)      │
                └──────────────┬───────────────┘
                               │
                               ▼
                ┌──────────────────────────────┐
                │  Nextcloud server            │
                │  ─ AppAPI signed proxy       │
                │  ─ Auth, sessions            │
                └──────────────┬───────────────┘
                               │ AppAPI signature
                               ▼
                ┌──────────────────────────────┐
                │  Bee Flow connector (ExApp)  │
                │  ─ Express on :APP_PORT      │
                │  ─ Static SPA + reverse proxy│
                └───┬─────────────────┬────────┘
                    │                 │
       browser SPA  │                 │ HMAC-signed /nc/*
     (agent-hub SPA)│                 │ reverse proxy
                    │                 │
                    ▼                 ▼
        ┌────────────────────┐  ┌──────────────────┐
        │  Bee Flow service  │  │  Nextcloud APIs  │
        │  server.beeflow.nl │  │  Files / Mail /  │
        │  or self-hosted    │  │  Calendar / ...  │
        └────────────────────┘  └──────────────────┘
```

The connector and Nextcloud always sit on the same network. The connector talks to the Bee Flow service over the public internet (or a private network if you self-host both).

## Supported Nextcloud versions

| NC | Status |
|----|:------:|
| 32 | ✅ |
| 33 | ✅ |
| 34 | ✅ |
| 35 | ✅ |

Nextcloud 31 and older are not supported.

The supported range is declared in [`appinfo/info.xml`](https://github.com/Bee-Flow/connector/blob/main/appinfo/info.xml):

```xml
<dependencies>
  <nextcloud min-version="32" max-version="35"/>
</dependencies>
```

## Trust model in one paragraph

The connector trusts the AppAPI shared secret on every inbound `/api/*`, `/auth/*` and `/setup/*` request (the `AUTHORIZATION-APP-API` header), checked in constant time. `/heartbeat`, `/init` and `/enabled` skip that check because AppAPI sends no header on them; `/init` and `/enabled` are rate-limited for callers without the secret. It trusts an HMAC signed with the tenant key on every inbound `/nc/*` request and every `/hooks/studio-menus` push from the Bee Flow service, and a static header secret on Nextcloud webhook deliveries. It trusts no other input. Outbound, it sends the Bee Flow service a short-lived JWT signed with the tenant key (HS256, 300 seconds by default) for each user request, and calls Nextcloud's OCS and DAV APIs with AppAPI's user-impersonation header. There is no shared secret beyond the AppAPI app secret (set by Nextcloud) and the tenant key (provisioned at first install).

## Deeper reading

- [Architecture](Nextcloud-connector-Architecture) — transport, routes, lifecycle, HMAC spec, bootstrap, registrations.
- [Permissions & scopes](Permissions-and-access-scope) — exactly what data leaves your tenant.
- [Privacy & data flow](Privacy-and-data-flow) — what's sent to the Bee Flow service and when.
- [Connect to Bee Flow Cloud or self-hosted](Connect-to-Bee-Flow-Cloud-or-self-hosted) — the setup page, server URL, pairing codes, tenant-key rotation.
- [Troubleshooting](Troubleshooting) — install hangs, heartbeat failures, log locations, error matrix.
