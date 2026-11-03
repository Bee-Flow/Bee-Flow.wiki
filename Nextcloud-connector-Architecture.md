# Architecture

## Transport (deploy daemon)

AppAPI delivers browser/API traffic to the connector container in one of two ways, decided by the **deploy daemon** the admin registered. The same connector image supports both and selects its mode at startup from the `HP_SHARED_KEY` environment variable HaRP injects.

| Mode | Path of a browser request | Listens on | Notes |
|------|---------------------------|------------|-------|
| **`manual-install` / Docker-Socket-Proxy** (legacy) | browser → Nextcloud `app_api/proxy` route → **Nextcloud PHP process** → connector (TCP `APP_PORT`) | TCP `0.0.0.0:$APP_PORT` | Every request occupies a PHP-FPM worker for its whole lifetime. Long-lived streams + bursts can exhaust the pool → intermittent stalled/`502` calls. |
| **HaRP** (recommended, NC 32+) | browser → **HaRP HAProxy** → FRP tunnel → connector (Unix socket) | Unix socket `/tmp/exapp.sock`, tunnelled out via `frpc` | Bypasses the Nextcloud PHP process entirely; no inbound ports; native streaming/WebSockets. Removes the PHP-worker bottleneck. |

In HaRP mode the entrypoint (`scripts/harp-start.sh`) writes an `frpc` config from the `HP_*` env vars and dials out to HaRP's FRP server (restarting `frpc` if it exits); the connector binds `/tmp/exapp.sock` instead of a TCP port (`src/server.js`). The embedded app also frames itself differently: under HaRP the iframe points at `/exapps/bee_flow/`, otherwise at `/apps/app_api/proxy/bee_flow/index.html`.

The SSE chunked-encoding workaround (see [Troubleshooting](Troubleshooting#err_invalid_chunked_encoding-on-sse-responses)) is applied **only** on the legacy path, because the double-chunking it fixes happens inside Nextcloud's PHP proxy, which HaRP doesn't use. See the [install guide](Install-on-Nextcloud#2d-harp-recommended-for-nextcloud-32) to set up HaRP.

Before it makes any call to Nextcloud, the entrypoint also decides the TLS posture for the Nextcloud origin. A certificate the public roots trust is verified normally. A self-signed or internal-CA certificate is trusted for the Nextcloud origin only and pinned on first use (the Bee Flow server channel and all other TLS stay fully verified); after a renewal with a new key, an administrator accepts it on the [setup page](Connect-to-Bee-Flow-Cloud-or-self-hosted#nextcloud-certificate). `BEEFLOW_NC_TLS_PIN=off` turns the automatic trust off, and `BEEFLOW_NC_CA_CERT` pins an explicit CA instead.

## Routes and access levels

The connector serves a strict allow-list of paths declared in [`appinfo/info.xml`](https://github.com/Bee-Flow/connector/blob/main/appinfo/info.xml). Anything not matched is rejected by AppAPI before it reaches the connector.

| Path | Verb | Access | Purpose |
|------|------|--------|---------|
| `^$`, `^index.html`, `^favicon.ico`, `^assets/`, `^js/`, `^img/`, `^bee-flow-logo.*`, `^BeeFlow-logo.*` | GET | PUBLIC | Static SPA shell |
| `^api/` | GET / POST / PUT / DELETE / PATCH | USER | SaaS-proxied REST + SSE. USER (not PUBLIC) so AppAPI forwards the NC userId in `AUTHORIZATION-APP-API`; the connector mints a per-user SaaS JWT from it. |
| `^auth/` | GET / POST / PUT / DELETE / PATCH | USER | SaaS-proxied auth + OAuth flows. Same USER requirement as `^api/`. |
| `^heartbeat$` | GET | PUBLIC | AppAPI liveness probe |
| `^init$` | POST | ADMIN | AppAPI lifecycle install hook |
| `^enabled$` | PUT | ADMIN | AppAPI lifecycle enable/disable hook |
| `^setup/?$` | GET / POST | ADMIN | Setup picker UI + form submit (Bee Flow Cloud vs self-hosted). |
| `^setup/(status\|test\|diagnostics\|rotate-tenant-key\|apply-pairing-code\|public-nc-url\|diagnose\|clear-cache\|nc-certificate\|accept-nc-certificate)$` | GET / POST | ADMIN | Setup status, connectivity test, diagnostics and the admin actions on the setup page. |
| `^hooks/` | POST | PUBLIC, brute-force protected | Deliveries from Nextcloud's `webhook_listeners` job (`/hooks/nextcloud`) and the Bee Flow push "re-sync the app menu now" (`/hooks/studio-menus`). Nextcloud throttles a source IP after repeated 401/403 answers. |
| `^webhook/` | POST | ADMIN | Legacy user/group sync bridge (`/webhook/nc-events`). Nothing subscribes to it today. |
| `^nc/` | GET / POST / PUT / DELETE / PATCH / PROPFIND / REPORT / MKCOL / MOVE / COPY | PUBLIC | HMAC-signed reverse proxy back to NC |
| `^.*` (catch-all) | GET / POST / PUT / DELETE / PATCH | USER | Every other path the SPA calls (`/agents`, `/chat`, `/knowledge`, ...) is forwarded to the Bee Flow server. Also carries `/trigger` (Task Processing) and `/files-action` (Files menu). |

The email-code endpoints `/setup/verify-email-code`, `/setup/request-verification-code` and `/setup/resend-email-code` fall under the USER catch-all, because they run before a tenant key exists; the connector itself checks that the caller is a Nextcloud admin and rate-limits them.

AppAPI signs every call regardless of access level. The level only controls what user attribution AppAPI injects: `USER` makes AppAPI forward the NC userId, `ADMIN` additionally requires the caller to hold the admin role, and `PUBLIC` skips the user-id requirement entirely (used for the lifecycle probe, assets and the callers that are not browsers).

## Lifecycle

Per the [NC AppAPI spec](https://nextcloud.github.io/app_api/notes_for_developers/ExAppLifecycle.html):

```
Install → POST /init           ─▶ HTTP 200 immediately
       ⌙                          background work runs in setImmediate()
       PUT /ocs/v2.php/apps/app_api/ex-app/status {progress: N}
       PUT /ocs/v2.php/apps/app_api/ex-app/status {progress: 100}

Up    → GET /heartbeat          ─▶ {"status":"ok"}

Enable/disable → PUT /enabled?enabled=0|1
```

The same registration pipeline also runs on **every container start**, because AppAPI calls `/init` only on install and upgrade. A `docker restart` therefore re-registers the top-bar entry and everything else; each registration accepts "already registered" (HTTP 409) as success.

### `/init`

1. Returns `{"status":"ok"}` within ~50 ms.
2. Schedules `runInitInBackground()` via `setImmediate`. Overlapping runs share one in-flight run.
3. Background work in three phases:
   - **25%** — bootstrap (provision the tenant key if `BEEFLOW_TENANT_KEY=auto` and none is cached).
   - **60%** — register the top-bar entry, the embed script, the admin settings form and the App Studio app menu entries (parallel).
   - **100%** — register the Talk bot, then, once a tenant key exists, the Task Processing providers, the Files menu entries and the `webhook_listeners` subscriptions. These key-dependent registrations run again whenever a key becomes active (an emailed code entered later, a pairing code, a server switch, a rotation).
4. Errors during background setup → `reportInitProgress(0, errorMessage)` so the AppAPI deploy log surfaces them.

The AppAPI 33.0.0 events-listener short-circuit no longer exists: the connector does not use AppAPI's `events_listener` API at all (see [Event subscriptions](#event-subscriptions)).

### `/heartbeat`

Unauthenticated, always answers `status: ok` (the only thing AppAPI reads). Nextcloud requires the connector to respond within 10 minutes of startup. While the tenant key is not yet in place it adds a `bootstrap` field:

| `bootstrap` | Meaning |
|-------------|---------|
| `awaiting_email_verification` | The Bee Flow server wants a code emailed to a Nextcloud admin; the admin enters it in the embedded app. Carries `expiresAt`. |
| `awaiting_admin_approval` | A pending binding waits for approval by an organisation admin. Carries `expiresAt`. |
| `failed` | Bootstrap failed. A caller that presents the AppAPI shared secret also gets `category`, `error`, `remediation`, `lastAttemptAt` and `nextRetryAt`; everyone else only gets a pointer to `/setup/diagnostics`. |

### `/enabled?enabled={0|1}`

Logs the state change and answers 200. It performs no other action (it deliberately does not unregister anything), and no teardown happens on `SIGTERM` either; AppAPI cleans up on a real uninstall.

`/init` and `/enabled` are reached without an AppAPI auth header (AppAPI sends none on lifecycle calls). A caller that does not present the shared secret gets the same `200` answer but is limited to 3 calls per 15 minutes, so a neighbour on the Docker network cannot make the connector flood Nextcloud with registrations.

## AppAPI signature on inbound calls

Every AppAPI-proxied call to `/api/*`, `/auth/*`, `/setup/*` and the other authenticated routes carries:

```
AUTHORIZATION-APP-API: base64(<userId>:<APP_SECRET>)
EX-APP-ID: bee_flow
EX-APP-VERSION: <version>
AA-VERSION: <AppAPI version>
AA-REQUEST-ID: <id for log correlation>
```

The connector compares the secret half in constant time and rejects a mismatch with `401` (`appapi_secret_mismatch`, logged at most once a minute with the `occ` command that repairs it), and an `EX-APP-ID` other than its own with `401`. The `userId` half is empty for service-level calls (such as the Task Processing `/trigger`) and holds the Nextcloud uid for user calls. For a user call the connector looks the account up through OCS (cached 60 s, one lookup per user at a time, retried once on a network error; if Nextcloud does not answer, the last known account of up to a day old is used) and mints the per-user JWT for the Bee Flow server from it.

## HMAC `/nc/*` reverse-proxy

The Bee Flow service can call back into Nextcloud through a separate proxy. Used for any API the assistant needs (Files via WebDAV, Mail via the Mail app REST API, Calendar via CalDAV, etc.).

### Allowed paths

| Path prefix | Used for |
|-------------|----------|
| `/ocs/*` | Provisioning, capabilities, user info |
| `/remote.php/dav/*` | WebDAV, CalDAV, CardDAV |
| `/index.php/apps/*` | Mail, Deck, Notes, Talk, Activity |

Anything else returns 404. The path is decoded and normalised before the check, so a `..` segment is refused. A WebDAV `Destination` header (MOVE, COPY, restore) must point back into `/remote.php/dav/` on this Nextcloud, otherwise the call is refused with 403.

### Signature

```
message = "{unixSeconds}\n{REAL_METHOD}\n{path?canonical query}\n{ncUid}\n{sha256(body) hex}\nc1"
sig     = HMAC-SHA256(message, tenantKey)
header  = X-Beeflow-Sig: {unixSeconds}.{hexSig}
```

The real method matters because AppAPI rejects raw WebDAV verbs: the Bee Flow server tunnels them over `POST` with `X-HTTP-Method-Override`, and the connector verifies the signature against the override and then restores the real method. The body hash means a captured signature cannot be replayed with different content.

Required headers:

- `X-Beeflow-Sig` — timestamp + HMAC signature
- `X-Beeflow-NC-Uid` — Nextcloud user ID to impersonate (empty for service-level)

Verification (connector side):

1. Reject if there is no tenant key yet (fail closed), or `unixSeconds` is outside ±300s clock skew (`BEEFLOW_SIG_SKEW_SECONDS`). These checks run before any body byte is read.
2. Read the body (capped at 100 MB per request, 512 MB across requests still waiting for verification; `BEEFLOW_NC_PROXY_MAX_BODY_MB` and `BEEFLOW_NC_PROXY_MAX_INFLIGHT_MB`, `0` = no cap), recompute the HMAC with the loaded tenant key and compare with `timingSafeEqual`.
3. Answer `401` (`Missing or invalid X-Beeflow-Sig`) on failure, or `429` once more than 60 failures a minute have been seen. Only failures count, so valid traffic is never throttled.

The connector then replaces the credentials with `AUTHORIZATION-APP-API` for the given uid and forwards the call. Under HaRP a run of rejected signatures (about 10 within 300 s) can get the calling IP banned, so consecutive rejections are counted and shown in `/setup/diagnostics`.

### Tenant key source

| Source | Priority |
|--------|----------|
| `BEEFLOW_TENANT_KEY` env var | 1 (highest) — used if not literal `auto` |
| `${APP_PERSISTENT_STORAGE}/tenant-key.json` | 2 — cached after first bootstrap, file mode `0600` |
| Bootstrap call to the Bee Flow server | 3 — issued on first start or `/init` |

## Bootstrap flow

Triggered on startup and again on `/init` if no cache is found. A failed first attempt is retried by itself after `BEEFLOW_BOOTSTRAP_RETRY_MS` (default 60 s, doubling up to 15 minutes, `0` = off).

1. **Skip if explicit** — if `BEEFLOW_TENANT_KEY` is not `auto`, use that key directly.
2. **Cache check** — read the persistent file at `APP_PERSISTENT_STORAGE/tenant-key.json`. The cache also remembers which server issued the key, and the connector stays on that server even if the configured URL changes.
3. **Gather metadata** — anonymous OCS call to fetch the NC instance ID, version, and theming name.
4. **Discover admins**:
   - **Fast path** — `GET /ocs/v2.php/cloud/groups/admin/users`, then each member's profile.
   - **Fallback** — walk the user list in parallel batches of 5, looking for members of the `admin` group.
   - Only admins with an email address count; if none has one, bootstrap fails with `admin_email_missing`.
5. **Call the Bee Flow server** — `POST {apiBaseUrl}/auth/connector/bootstrap` with the NC instance metadata and the admin list (plus the pairing code, if `BEEFLOW_PAIRING_CODE` is set). A re-bootstrap of a known instance proves itself with the key it held.
6. **Anti-spoofing** — the server independently re-fetches NC capabilities to confirm the metadata matches.
7. **Outcome** — one of:
   - a tenant key (a new organisation on servers that auto-create them, such as Bee Flow Cloud; a pairing-code or returning bind);
   - `202 email_verification_required`: the Nextcloud admin who opens the embedded app is emailed a 6-digit code and enters it there;
   - `202` pending admin approval, polled every 30 s;
   - `403 pairing_required`: the server does not auto-create organisations (the default on a self-hosted server), or this Nextcloud is already bound and the connector no longer holds its key. Use a [pairing code](Connect-to-Bee-Flow-Cloud-or-self-hosted#bind-to-an-existing-organisation).
8. **Persist** — store the returned `{tenantKey, organizationId, organizationName}` in the cache file.

If any step fails, the connector logs `[Bootstrap] <category> (<phase>): <error>` and keeps serving. `/heartbeat` and `/setup/diagnostics` report the category and its remediation, and the embedded app shows it to the admin.

## Event subscriptions

Real-time triggers use Nextcloud's bundled **`webhook_listeners`** app. It ships with Nextcloud but is not enabled by default (`occ app:enable webhook_listeners`); without it the connector still works and Bee Flow falls back to activity-feed polling. AppAPI's own `events_listener` API no longer exists, and Nextcloud's user, group, share and Talk events are not webhook-compatible, so they are not subscribed.

The connector registers one webhook row per event class, pointing at its `/hooks/nextcloud` route and authenticated by an `X-Beeflow-Hook-Secret` header (derived from the tenant key):

| Area | Nextcloud events | Bee Flow trigger |
|------|------------------|------------------|
| Files | `NodeCreatedEvent`, `NodeWrittenEvent`, `NodeDeletedEvent`, `NodeRenamedEvent`, `NodeCopiedEvent`, `NodeRestoredEvent` | `file.new`, `file.changed`, `file.deleted`, `file.renamed`, `file.copied`, `file.restored` |
| Tags | `TagAssignedEvent`, `TagUnassignedEvent` | `file.tagged`, `file.untagged` |
| Calendar | `CalendarObjectCreated/Updated/Deleted/MovedEvent` | `calendar.event.created`, `.changed`, `.deleted`, `.moved` |
| Forms (if installed) | `FormSubmittedEvent` | `forms.submitted` |
| Tables (if installed) | `RowAddedEvent`, `RowUpdatedEvent`, `RowDeletedEvent` | `tables.row.added`, `.updated`, `.deleted` |
| Deck (if installed, v1.18+) | `CardCreatedEvent`, `CardUpdatedEvent`, `CardDeletedEvent` | `deck.card.created`, `.changed`, `.deleted`; `deck.card.moved` and `.completed` are derived from the last state seen |

Classes that a given Nextcloud refuses are skipped; the connector logs `[Webhooks] <n> registered, <n> skipped (optional apps), <n> failed`. If `webhook_listeners` is not enabled, it logs a warning and retries quietly in the background. Check the rows with `occ webhook_listeners:list`.

The user and group mirror does not depend on events: the Bee Flow server reads users and groups through the `/nc/*` proxy, automatically every 6 hours and on demand with **Sync now** (Settings → Organisation → Nextcloud Sync).

## Webhook `/hooks/nextcloud`

Nextcloud's background job POSTs here for every delivery, with an envelope like:

```json
{
  "event": { "class": "OCP\\Files\\Events\\Node\\NodeCreatedEvent", "node": { "id": 437, "path": "/alice/files/report.txt" } },
  "user":  { "uid": "alice", "displayName": "Alice" },
  "time":  1700100000
}
```

The connector maps the event class to the Bee Flow trigger id, normalises the payload (file path relative to the user, calendar and share identifiers, form and row ids), signs it with the tenant key and forwards it to the Bee Flow server at `POST /api/automation/events/nextcloud`. It never forwards credentials a delivery might carry. A wrong secret gets `401`; repeated failures are throttled by the connector and by Nextcloud.

## Other registrations

| What | How it shows up in Nextcloud |
|------|------------------------------|
| Top-bar entry | A **Bee Flow** icon that opens the embedded app. A deep link such as `.../embedded/bee_flow/main?path=/app/projects/p1` opens that screen inside the frame. |
| Admin settings form | **Administration settings → Artificial Intelligence → Bee Flow**: deployment mode, self-hosted API URL and web app URL. The connector polls the stored values every 60 s and applies a change (re-bootstrapping against the new server). |
| Task Processing providers | Bee Flow registers as a provider for 11 text task types (free text, chat, summary, headline, topics, proofread, reformulate, simplify, formalise, improve, translate) and for the agent task type. Nextcloud calls `POST /trigger` when a task is scheduled; the connector also polls for queued tasks, because Nextcloud suppresses the trigger while a task of that type is already running. |
| Files right-click menu | **Ask Bee Flow about this**, **Summarise with Bee Flow** (text files) and **Run a Bee Flow automation…**. They open Bee Flow. |
| App Studio app menu entries | An App Studio app whose owner enables "Show in the Nextcloud app menu" gets its own top-bar icon and page. The Bee Flow server pushes the change to `/hooks/studio-menus`; a poll every 5 minutes (`BEEFLOW_STUDIO_MENU_SYNC_SECONDS`) is the backstop. |
| Talk bot | **Bee Flow** appears as a bot a conversation moderator can add. It answers when someone @mentions it, with read-only tools scoped to that person, in a separate thread per person and room. Its replies follow each user's Nextcloud language (English or Dutch). |

## Connector environment variables

Set by AppAPI / Dockerfile (you don't normally touch these):

| Var | Default | Purpose |
|-----|---------|---------|
| `APP_ID` | `bee_flow` | ExApp identifier |
| `APP_SECRET` | (required) | AppAPI shared secret |
| `APP_VERSION` | `0.0.0` | Version string |
| `APP_HOST` | `0.0.0.0` | Always bound to all interfaces (HaRP compat) |
| `APP_PORT` | `8080` | Internal listen port |
| `APP_PERSISTENT_STORAGE` | `/data` | Directory for the tenant-key cache, `setup-config.json`, pending-bootstrap state, Talk bot secret and certificate pins |
| `NEXTCLOUD_URL` | (required) | Base URL of the NC instance |

Admin-configurable via `occ app_api:app:setenv` (the ones `info.xml` declares are also shown in the install dialog):

| Var | Default | Purpose |
|-----|---------|---------|
| `BEEFLOW_TENANT_KEY` | `auto` | Tenant key, or literal `auto` for one-click install |
| `BEEFLOW_API_BASE_URL` | `https://server.beeflow.nl` | Bee Flow service URL. A value other than the Cloud default locks the [setup page](Connect-to-Bee-Flow-Cloud-or-self-hosted) |
| `BEEFLOW_EMBED_BASE_URL` | `https://beeflow.nl` | Where the embedded app shell is loaded from. Leave at the default in almost all cases; a different value pins one frontend host |
| `BEEFLOW_NC_PUBLIC_URL` | (empty) | Public Nextcloud URL the Bee Flow server calls back; set it when Nextcloud is behind NAT or a tunnel |
| `BEEFLOW_PAIRING_CODE` | (empty) | One-shot pairing code that binds this Nextcloud to an existing organisation |
| `BEEFLOW_TRUSTED_EMBED_ORIGINS` | (empty) | Extra origins allowed to frame the app (comma-separated), for a reverse proxy or second domain the connector never sees |
| `BEEFLOW_NC_CA_CERT` | (empty) | PEM of your Nextcloud's CA, to pin an explicit trust anchor |
| `BEEFLOW_NC_TLS_PIN` | `auto` | `auto` trusts and pins a self-signed Nextcloud certificate; `off` disables that |
| `BEEFLOW_JWT_TTL_SECONDS` | `300` | JWT expiry (short on purpose) |
| `BEEFLOW_SIG_SKEW_SECONDS` | `300` | HMAC clock-skew tolerance (±5 min) |

Rarely needed (`0` means off or no limit): `BEEFLOW_UPSTREAM_MAX_SOCKETS` (default `0`), `BEEFLOW_UPSTREAM_HEADERS_TIMEOUT_MS` (`60000`), `BEEFLOW_BOOTSTRAP_RETRY_MS` (`60000`), `BEEFLOW_NC_PROXY_MAX_BODY_MB` (`100`), `BEEFLOW_NC_PROXY_MAX_INFLIGHT_MB` (`512`), `BEEFLOW_STUDIO_MENU_SYNC_SECONDS` (`300`), `BEEFLOW_NC_TLS_PROBE_BUDGET_MS` (`30000`) and `LOG_LEVEL`.

## Why returning 200 immediately matters

Earlier versions of the connector ran every step of `/init` synchronously, which could take minutes in the worst case; AppAPI's `--wait-finish` polled until it gave up. The current implementation returns within ~50 ms and runs setup in `setImmediate`, reporting progress to AppAPI via `PUT /ocs/v2.php/apps/app_api/ex-app/status`. This is the spec — see [NC AppAPI lifecycle docs](https://nextcloud.github.io/app_api/notes_for_developers/ExAppLifecycle.html).
