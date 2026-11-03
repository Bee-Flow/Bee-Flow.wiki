# Troubleshooting

A reference of common problems with the connector. For each: symptom → cause → fix.

## Some API calls intermittently stall or fail (only under load)

Symptom: the app mostly works, but **some** requests randomly hang or return `502` — often on page load (when the app fires many requests at once) or while a chat is streaming. Reloading sometimes helps. The connector logs look clean; in the browser **Network** tab a handful of `…/apps/app_api/proxy/bee_flow/…` requests sit in **(pending)** or come back `502`, frequently while a `…/stream` request is open. It "should work exactly the same" for every call — and the connector does treat them identically.

Cause: you're on a `docker-install` / Docker-Socket-Proxy daemon, where **every** browser→connector request is proxied **through a Nextcloud PHP-FPM worker**, held for the full lifetime of the request. A long-lived chat stream pins a worker for minutes; the burst of calls the app makes on load needs several more at once. When Nextcloud's PHP-FPM pool (often only 5–16 workers) is exhausted, whichever requests lose the race for a free worker stall → time out → `502`, non-deterministically. This is a property of the transport, not the connector.

Confirm it (run during a reproduction — replace the container name as needed):

```bash
# Connector logs are quiet but the browser still got 502s → failure is upstream in PHP:
docker logs nc_app_bee_flow --tail 500 2>&1 | grep -E "\[Proxy\]|User lookup failed|502"

# PHP-FPM saturation is the smoking gun — look for "max children reached" / a non-zero listen queue
# during the burst (path/method depends on your image's FPM status config):
docker exec <nextcloud-container> sh -c 'ps -C php-fpm --no-headers | wc -l'   # sampled repeatedly during load
```

Fix: **[migrate to HaRP](#migrate-to-harp)** (Nextcloud 32+). HaRP routes browser→connector traffic directly, bypassing PHP, so concurrent requests and streams no longer compete for PHP workers.

## Migrate to HaRP

Moving the connector from a `docker-install` / Docker-Socket-Proxy daemon to [HaRP](Install-on-Nextcloud#2d-harp-recommended-for-nextcloud-32) (Nextcloud 32+) fixes the intermittent-dropped-calls problem above and improves streaming. The connector image is already HaRP-aware — it switches transport automatically when HaRP is in use; this is a **daemon change**, not an app change.

> [!WARNING]
> **Capture your tenant key first**
>
> The tenant key lives in the connector's container-local `/data/tenant-key.json`. Re-deploying onto a new daemon starts a **fresh container with empty `/data`**, so the connector no longer holds the key of the organisation your Nextcloud is already bound to, and the Bee Flow server refuses to hand it out again (`403 pairing_required`). Capture the key and re-inject it explicitly so your organisation and all its data are preserved. (A [pairing code](Connect-to-Bee-Flow-Cloud-or-self-hosted#bind-to-an-existing-organisation) also works as a fallback.)

```bash
# 0. Preconditions + capture state
sudo -u www-data php occ status | grep versionstring          # must be 32+
docker exec nc_app_bee_flow cat /data/tenant-key.json         # save the "tenantKey" value
sudo -u www-data php occ app_api:daemon:list                  # note the CURRENT daemon (for rollback)

# 1. Register the HaRP daemon (see Install guide §2d for the full command + UI path)
#    occ app_api:daemon:register harp1 "HaRP" docker-install https <harp-host>:8780 ... --harp ...
sudo -u www-data php occ app_api:daemon:test harp1

# 2. Move bee_flow onto HaRP, re-injecting the captured key so bootstrap is a no-op
sudo -u www-data php occ app_api:app:disable bee_flow
sudo -u www-data php occ app_api:app:unregister bee_flow      # removes the old container
sudo -u www-data php occ app_api:app:register bee_flow harp1 \
  --info-xml https://raw.githubusercontent.com/Bee-Flow/connector/main/appinfo/info.xml \
  --env "BEEFLOW_TENANT_KEY=<captured-tenant-key>" \
  --env "BEEFLOW_API_BASE_URL=https://server.beeflow.nl" \
  --env "BEEFLOW_NC_PUBLIC_URL=https://cloud.example.com"
sudo -u www-data php occ app_api:app:enable bee_flow

# 3. Verify
sudo -u www-data php occ app_api:app:heartbeat bee_flow                       # → {"status":"ok"}
docker inspect --format '{{.State.Health.Status}}' nc_app_bee_flow           # → healthy
docker logs nc_app_bee_flow 2>&1 | grep -i "HaRP mode"                       # confirms socket transport
```

To prove the bug is fixed: open a chat (keep the stream running) and hard-reload a few times while watching the Network tab — every request should return `200`, even under the concurrent load that previously produced `502`s.

**Rollback** (symmetric, no data loss — re-use the *same* captured key): `app:disable` → `app:unregister` → `app:register bee_flow <old-daemon>` with the same `--env BEEFLOW_TENANT_KEY=…` → `app:enable`. The HaRP daemon can stay registered (inert) for a later retry.

## "Install" button in the App Store does nothing

The Nextcloud Apps page accepts the install request but no ExApp container ever appears:

```bash
sudo -u www-data php occ app_api:daemon:list
# → (empty)
```

You need a deploy daemon. Bee Flow can't be installed without one — AppAPI has no idea where to put the container. Pick the right setup:

| Your Nextcloud | Action |
|---|---|
| Vanilla self-hosted | [Register a `docker-install` daemon](Install-on-Nextcloud#2a-vanilla-nextcloud) — one `occ app_api:daemon:register` command. |
| Nextcloud All-in-One | The AIO master container usually pre-registers it. If `daemon:list` is empty, [register the AIO socket proxy](Install-on-Nextcloud#2b-nextcloud-all-in-one). |
| Shared / multi-tenant | Use [HaRP](https://docs.nextcloud.com/server/latest/admin_manual/app_api/harp.html). |

After registering, click **Install** in the App Store again — it'll succeed this time.

## Bee Flow cannot reach your Nextcloud

Symptom: the bee icon shows up and chat works, but automations that react to Nextcloud never fire, files or calendars cannot be read, or user sync does nothing. During setup the heartbeat or `/setup/diagnostics` reports `nc_not_publicly_reachable`.

Cause: Bee Flow Cloud can't reach your Nextcloud at the URL it was told to use. Common with reverse-proxied or NAT'd instances where `NEXTCLOUD_URL` is an internal hostname.

Fix: set `BEEFLOW_NC_PUBLIC_URL` to your **public** Nextcloud URL (or enter it under **Public Nextcloud URL** on the [setup page](Connect-to-Bee-Flow-Cloud-or-self-hosted#public-nextcloud-url)):

```bash
sudo -u www-data php occ app_api:app:setenv bee_flow \
  BEEFLOW_NC_PUBLIC_URL "https://cloud.example.com"
sudo -u www-data php occ app_api:app:redeploy bee_flow
```

Verify from outside (your laptop / a phone on cellular):

```bash
curl "https://cloud.example.com/status.php"
# → {"installed":true,...}
```

## Bootstrap "failed" state in heartbeat

`/heartbeat` always answers `"status":"ok"` (that is what AppAPI reads), but when the handshake with the Bee Flow server has not produced a tenant key it adds a `bootstrap` state: `failed`, `awaiting_email_verification` or `awaiting_admin_approval`. The detail of a failure (category, error, remediation, next retry) is only given to a caller that presents the AppAPI shared secret, because it names internal addresses. From the host:

```bash
docker exec nc_app_bee_flow sh -c \
  'curl -s -H "AUTHORIZATION-APP-API: $(printf ":%s" "$APP_SECRET" | base64 -w0)" http://127.0.0.1:${APP_PORT:-8080}/heartbeat'
# → {"status":"ok","bootstrap":"failed","category":"saas_unreachable","error":"...","remediation":"...","nextRetryAt":"..."}
```

(Under HaRP the connector listens on a Unix socket: add `--unix-socket /tmp/exapp.sock` and use `http://localhost/heartbeat`.) The same data is on the setup page as a Nextcloud admin, at `/setup/diagnostics`.

| Category | Meaning | Fix |
|---|---|---|
| `saas_unreachable` | Connector can't reach the Bee Flow server | Test `curl https://server.beeflow.nl/api/health` from inside the container. Whitelist that hostname in your egress firewall. |
| `nc_not_publicly_reachable` | The Bee Flow server couldn't reach your NC, or the connector couldn't read Nextcloud's capabilities | Set `BEEFLOW_NC_PUBLIC_URL` (see section above), or switch to self-hosted Bee Flow via the setup page. |
| `admin_lookup_failed` | No admin user found in NC's `admin` group | `occ user:add --group admin <uid>` then `occ app_api:app:redeploy bee_flow`. |
| `admin_email_missing` | The Nextcloud admins have no email address | Set an email on an admin account in Nextcloud, or bind to an existing organisation with a pairing code. |
| `saas_auth_rejected` | The Bee Flow server answered 401 or 403 | Check that this Nextcloud has not been disabled in your Bee Flow organisation, and the clocks (NTP). |
| `pairing_required` | The Bee Flow server does not auto-create organisations (the default on self-hosted servers), or this Nextcloud is already bound and the connector no longer holds the key | Generate a pairing code and apply it: see [Bind to an existing organisation](Connect-to-Bee-Flow-Cloud-or-self-hosted#bind-to-an-existing-organisation). |
| `nc_capabilities_mismatch` | The server's own check of your Nextcloud's capabilities did not match what the connector sent | Check `BEEFLOW_NC_PUBLIC_URL` points at this Nextcloud and not another one. |
| `too_many_pending` | Too many open verification attempts for the organisation | Wait for them to expire (15 minutes) and retry. |
| `appstore_signature_invalid` | Downloaded tarball signature mismatch (rare) | Uninstall and reinstall from the App Store. |

`awaiting_email_verification` is not an error: the Nextcloud admin who opens Bee Flow gets a code screen and enters the 6-digit code from the email (see [Email verification](Connect-to-Bee-Flow-Cloud-or-self-hosted#email-verification)).

A failed first bootstrap retries by itself (first after 60 s, then doubling up to 15 minutes), so you don't need to redeploy unless you've changed the underlying problem.

## Install hangs at "Deploying…"

| Symptom | Cause | Fix |
|---------|-------|-----|
| AppAPI deploy log shows `Image pull failed` | Daemon can't reach `ghcr.io` | `docker pull ghcr.io/bee-flow/connector:latest` from the host running the daemon. Whitelist `ghcr.io` + `pkg-containers.githubusercontent.com` in your egress firewall. |
| HaRP deploy returns `500 Internal Server Error` on `images/create` from a local registry | HaRP's Docker daemon doesn't trust HTTP registries | Add `{"insecure-registries":["registry:5000"]}` to the HaRP daemon's `/etc/docker/daemon.json` and restart, **or** switch to the `manual-install` daemon for local dev. |
| Deploy succeeds but heartbeat times out | The port AppAPI assigned (`APP_PORT`) is already in use on the host | Stop the conflicting container, or change the AppAPI port mapping for the daemon. |
| Init reports `progress=0` and an error | Setup step failed (e.g. a registration call to Nextcloud) | Check `docker logs nc_app_bee_flow` — the `[Init]` lines name the step. If it is bootstrap, see "Tenant key bootstrap fails" below. |

## "Heartbeat failed" in Nextcloud admin

The connector container is up but Nextcloud can't reach it. Run:

```bash
sudo -u www-data php occ app_api:app:heartbeat bee_flow
```

| Returns | Likely cause |
|---------|--------------|
| `{"status":"ok"}` from CLI but UI still red | Stale UI cache — refresh **Administration → AppAPI**. |
| `Connection refused` | Container not running. `docker ps \| grep bee_flow`, then `docker logs nc_app_bee_flow`. |
| `404 Not Found` | Wrong port mapping. Inspect `docker inspect nc_app_bee_flow` and confirm the port in `APP_PORT` is published. |
| `Network unreachable` | NC and connector aren't on the same Docker network. Verify with `docker network inspect`. |

## Tenant key bootstrap fails

Bootstrap failures are logged as `[Bootstrap] <category> (<phase>): <error>`:

| Symptom in `docker logs nc_app_bee_flow` | Cause | Fix |
|------------------------------------------|-------|-----|
| `[Bootstrap] nc_not_publicly_reachable (capabilities): …` | Connector can't read Nextcloud's capabilities | Check the `NEXTCLOUD_URL` env. Test it from inside the container: `docker exec nc_app_bee_flow sh -c 'curl -s "$NEXTCLOUD_URL/status.php"'`. |
| `[Bootstrap] admin_lookup_failed (admin): …` | NC has no user in the `admin` group | Create one: `occ user:add --group admin alice`. |
| `[Bootstrap] admin_email_missing (admin): …` | No Nextcloud admin has an email address | Add an email to an admin account. |
| `[Bootstrap] saas_auth_rejected (saas_post): Bootstrap rejected by SaaS (HTTP 401…)` | Bee Flow service rejected the request | Check clocks (NTP) on both hosts. Verify `BEEFLOW_API_BASE_URL` is reachable and that this NC instance is not disabled in your organisation. |
| `[Bootstrap] pairing_required (saas_post): Bootstrap rejected by SaaS (HTTP 403…)` | The server does not create organisations for new Nextcloud instances, or this NC was bound before and the tenant-key cache was lost | Apply a [pairing code](Connect-to-Bee-Flow-Cloud-or-self-hosted#bind-to-an-existing-organisation), or set the old key with `BEEFLOW_TENANT_KEY=<key>` via `occ app_api:app:setenv`. |
| `[Bootstrap] saas_unreachable (saas_post): fetch failed` | Egress to the Bee Flow server is blocked | See `saas_unreachable` above. |

The cache file is at `${APP_PERSISTENT_STORAGE}/tenant-key.json`. To drop it and bootstrap again, use **Clear organisation cache** on the [setup page](Connect-to-Bee-Flow-Cloud-or-self-hosted#clear-organisation-cache-and-tenant-key-diagnostic): it re-binds if the organisation still exists and restores the previous key if that fails. Do not simply delete the file on a Nextcloud that is already bound: the connector would then be unable to prove the binding and you need a pairing code to get back in. Capture the `tenantKey` value first (see [Migrate to HaRP](#migrate-to-harp)).

## "Setup in progress" never goes away

Other users see this until the org admin completes the wizard. If you are the admin and still see it:

1. Reload the page (Cmd/Ctrl+Shift+R).
2. Check **Administration → AppAPI** — Bee Flow should show **Enabled**.
3. Check the connector logs: `docker logs nc_app_bee_flow --tail 100`.
4. Hit the Bee Flow server's health endpoint: `curl https://server.beeflow.nl/api/health` (or your self-hosted URL).
5. Check the bootstrap state in the heartbeat (see above). If it is `awaiting_email_verification`, enter the emailed code in the embedded app; if it is `failed`, follow the category.

## `ERR_INVALID_CHUNKED_ENCODING` on SSE responses

This only affects the **`docker-install` / Docker-Socket-Proxy daemons**, where the SSE response passes through Nextcloud's PHP AppAPI proxy. (On [HaRP](#migrate-to-harp) the stream goes straight to the connector, so this can't happen — and the connector skips the workaround there to keep the tunnel connection alive.)

When the browser shows `ERR_INVALID_CHUNKED_ENCODING` and the chat stream dies mid-reply, the issue is Nextcloud's AppAPI proxy stripping the `Transfer-Encoding: chunked` header from the connector's SSE response without rewriting the body. The connector works around this by forcing `useChunkedEncodingByDefault=false` and adding `Connection: close` on every SSE proxy hop, so plain `Content-Length`-less bodies flow through cleanly.

If you still see it:

1. Verify your `nc_app_bee_flow` container is up-to-date: `docker exec nc_app_bee_flow node -p "require('/app/package.json').version"`, and compare with the latest connector release.
2. Confirm no upstream reverse proxy (nginx, traefik) is re-introducing chunked encoding on the NC → browser hop — check `proxy_buffering off;` and `proxy_http_version 1.1;` in the NC vhost.
3. Capture a `curl -N -v https://<nc-host>/index.php/apps/app_api/proxy/bee_flow/api/...` against an SSE endpoint and attach the headers to a bug report — the response should have `Connection: close` and no `Transfer-Encoding`.

## Automations never fire (webhook_listeners)

Automations that react to something in Nextcloud — a file, a calendar change, a form submission, a Tables row, a Deck card — are delivered by Nextcloud's bundled **Webhook Listeners** app. It is not enabled by default. Without it the connector logs:

```
[Webhooks] The webhook_listeners app is not enabled on this Nextcloud — …
```

and retries quietly in the background. Fix:

```bash
sudo -u www-data php occ app:enable webhook_listeners
sudo -u www-data php occ webhook_listeners:list     # one row per event, pointing at the connector
```

The rows appear within a minute. If events still arrive late, Nextcloud's background jobs are not running often enough; see [Enable real-time triggers](Install-on-Nextcloud#4a-enable-real-time-triggers). A line such as `[Webhooks] <n> registered, <n> skipped (optional apps), <n> failed` in the connector log shows what was registered. Events of optional apps (Forms, Tables, Deck) are skipped when that app is not installed.

User and group changes are not delivered by event: Nextcloud's user and group events cannot be webhooked. Users and groups are synced by the Bee Flow server automatically every 6 hours; use **Sync now** in **Settings → Organisation → Nextcloud Sync** for an immediate sync.

## HMAC clock-skew rejections

The Bee Flow server's calls back into Nextcloud (`/nc/*`) are rejected with:

```
401 {"error":"Missing or invalid X-Beeflow-Sig"}
```

when the signature is wrong or its timestamp is more than 5 minutes off the connector's clock, and with `429 Too many invalid signatures` after more than 60 failures in a minute. In practice Files, Calendar or Mail tools fail, and the connector log shows `[ncProxy] N consecutive signature rejections`. `/setup/diagnostics` shows the count under `callbackSignatures`. Under HaRP about ten rejections within 300 seconds can get the Bee Flow server's IP temporarily banned, which then affects all Nextcloud access, so fix this promptly.

Causes: the clocks of the connector host and the Bee Flow server are more than 5 minutes apart, or the tenant key was rotated on one side only (run **Run diagnostic** on the setup page to compare fingerprints). Fix the clock:

```bash
sudo timedatectl set-ntp true
sudo systemctl restart systemd-timesyncd
```

To loosen the window temporarily (not recommended for prod):

```bash
sudo -u www-data php occ app_api:app:setenv bee_flow BEEFLOW_SIG_SKEW_SECONDS 600
```

## JWT TTL expired

For every request from the app the connector mints a short-lived JWT (default 300 s) signed with the tenant key. If the Bee Flow server rejects it, the app gets:

```
401 {"error":"Invalid connector token"}
```

and the server log shows `[ConnectorJWT] Auth failed …: token expired`. Because the token is minted per request, this almost always means the clocks of the connector host and the Bee Flow server disagree (see the section above). Fix the clock. If you need to, raise the TTL temporarily:

```bash
sudo -u www-data php occ app_api:app:setenv bee_flow BEEFLOW_JWT_TTL_SECONDS 600
```

(The short default is intentional — leaked-token containment.)

## Where to look

| Component | How to view logs |
|-----------|------------------|
| Connector container | `docker logs nc_app_bee_flow --tail 200 -f` |
| Nextcloud (AppAPI) | `tail -f data/nextcloud.log \| grep '"app":"app_api"'` |
| Nextcloud (Bee Flow specific) | `tail -f data/nextcloud.log \| grep bee_flow` |
| Bee Flow server (self-hosted) | `docker logs beeflow-server --tail 200 -f` |
| AppAPI deploy state | `occ app_api:app:list` and `occ app_api:app:status bee_flow` |
| Heartbeat | `occ app_api:app:heartbeat bee_flow` |
| Bootstrap state and callback-signature health | `/setup/diagnostics` (Nextcloud admin) |

## Recovery commands cheat sheet

```bash
# Stop, remove, redeploy from clean (without --rm-data the tenant key stays in the app's data volume;
# onto a new daemon, capture the key first: see "Migrate to HaRP")
sudo -u www-data php occ app_api:app:unregister bee_flow
sudo -u www-data php occ app_api:app:register bee_flow \
  --info-xml https://raw.githubusercontent.com/Bee-Flow/connector/main/appinfo/info.xml

# Update to the newest connector release
sudo -u www-data php occ app_api:app:update bee_flow
```

## Where to ask

- Bug reports: [https://github.com/Bee-Flow/connector/issues](https://github.com/Bee-Flow/connector/issues)
- Security disclosure: [info@beeflow.nl](mailto:info@beeflow.nl)
- Commercial: [info@beeflow.nl](mailto:info@beeflow.nl)
