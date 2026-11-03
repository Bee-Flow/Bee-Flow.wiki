# Connect to Bee Flow Cloud or self-hosted

The connector ships with a **setup page** — a small page hosted by the connector itself where a Nextcloud admin chooses whether this Nextcloud talks to **Bee Flow Cloud** (`server.beeflow.nl`) or to a **self-hosted Bee Flow server**. The same page also holds the admin actions for the connection: public Nextcloud URL, pairing code, tenant-key rotation, certificate acceptance, cache clearing and a diagnostic.

This page is what lets you switch targets without ever touching the command line.

## Where to find it

There are two places:

- **Administration settings → Artificial Intelligence → Bee Flow** in Nextcloud. This is a settings form with *Deployment mode* (Bee Flow Cloud or Self-hosted server), *Self-hosted API URL* and *Self-hosted web app URL (optional)*. The connector checks it every 60 seconds and applies a change by itself.
- The setup page, through Nextcloud's AppAPI proxy, as a signed-in Nextcloud admin:

  ```
  https://<your-nextcloud>/index.php/apps/app_api/proxy/bee_flow/setup
  ```

The setup routes are admin-gated through AppAPI, and the connector checks again that the caller is a Nextcloud admin before it changes anything. The container's port is not a way in: every request must carry AppAPI's signature.

## What it looks like

Two cards:

- **Bee Flow Cloud** (marked *Recommended*) — hosted by Bee Flow B.V., connects to `server.beeflow.nl`.
- **Self-hosted server** — a Bee Flow server you run yourself. Enter its **Server URL** (include the scheme, for example `https://beeflow.example.com`) and, optionally, its **Web app URL**: the address of your Bee Flow frontend. The app inside Nextcloud is then loaded from there, so it is always the same version as your server. Leave it empty to use the copy built into the connector. Nothing is loaded from `beeflow.nl` once you are on a self-hosted server.

Buttons: **Test connection** and **Save and connect**. A badge at the top shows what is currently active.

After saving, the connector:

1. Persists the choice to `${APP_PERSISTENT_STORAGE}/setup-config.json` (`mode 0600`, alongside the tenant-key cache).
2. Updates the live `apiBaseUrl` so the next request goes to the new target — no container restart needed.
3. **Discards the existing tenant key** and re-bootstraps against the new target in the background (the old key was issued by a different service). If the switch fails, everything goes back to the previous server, including the saved choice. If the new server asks for an emailed code first, the embedded app shows the code screen.

## Three configuration paths

The effective `apiBaseUrl` is resolved using this priority:

| # | Source | Set how |
|---|--------|---------|
| 1 | `BEEFLOW_API_BASE_URL` env var **naming a server other than Cloud** | `occ app_api:app:setenv bee_flow BEEFLOW_API_BASE_URL <url>` |
| 2 | `setup-config.json` (the setup page or the Administration settings form) | The setup page |
| 3 | `https://server.beeflow.nl` | Default — Bee Flow Cloud |

AppAPI exports the Cloud default for `BEEFLOW_API_BASE_URL` on every install, so that value is not a lock. Only a different value is: the setup page then shows **Locked by AppAPI env** and the picker is disabled. To unlock:

```bash
sudo -u www-data php occ app_api:app:setenv bee_flow BEEFLOW_API_BASE_URL ''
```

Once a tenant key is cached, the connector also stays on the server that issued it, even if the default changes, unless the env var locks it. Only an explicit reset on this page drops that pin.

## "Test connection" before saving

The **Test connection** button probes `<your-url>/api/health` from the connector container's perspective (5 second timeout, redirects are not followed) and reports:

- HTTP status (200, 404, …)
- `version` and `tier` if the server includes them
- The error, if any: a refused URL, a redirect (enter the final URL directly), a network error or a timeout

This is the same hostname/network the connector itself will use, so a green test means the save is going to work.

The connector refuses URLs that use a scheme other than `http` or `https`, carry credentials, or point at link-local or cloud-metadata addresses (such as `169.254.169.254`). Local and private addresses, such as `http://bee-flow-server:3001` on a Docker network, are allowed.

## Switching back

The setup page is reachable any time. Switching from self-hosted back to Cloud is a single click — same flow, no manual cleanup.

When you switch:

- The previous tenant key is dropped.
- A fresh bootstrap runs against the new target.
- Existing chat history / agents / KBs in the SPA are tied to the old tenant; they won't follow you to the new server.

## Public Nextcloud URL

The **Public Nextcloud URL (advanced)** section sets the address the Bee Flow server uses to call this Nextcloud back during setup and for user sync. Leave it blank if your Nextcloud is publicly reachable at its main URL. Set it when Nextcloud is behind NAT or only reachable through a tunnel or reverse proxy. The connector checks that the address answers as *this* Nextcloud (it compares the instance id), saves it, moves the webhook subscriptions to it and re-bootstraps. If `BEEFLOW_NC_PUBLIC_URL` is set as an env var, the field is locked; clear it with `occ app_api:app:setenv bee_flow BEEFLOW_NC_PUBLIC_URL ''`.

The callback URL the Bee Flow server receives is `<public Nextcloud URL>/index.php/apps/app_api/proxy/bee_flow`, built from this value (or from `NEXTCLOUD_URL` when it is empty). It is what the server uses to reach the signed `/nc/*` proxy.

## Bind to an existing organisation

By default a Nextcloud that nobody has connected before gets its own new organisation on a server that allows it (Bee Flow Cloud does; a self-hosted server asks for a pairing code). To attach it to an organisation that already exists:

1. In Bee Flow, open **Settings → Organisation → Nextcloud Sync** and use **Pair a new Nextcloud** to generate a one-shot code. It looks like `XXXX-XXXX`, lives for 15 minutes and works once.
2. Enter it under **Bind to existing organisation** on the setup page and press **Apply pairing code**. If the code is invalid or expired, the previous key stays in use.

Or set it before the first start, or when you redeploy:

```bash
sudo -u www-data php occ app_api:app:setenv bee_flow BEEFLOW_PAIRING_CODE XXXX-XXXX
sudo -u www-data php occ app_api:app:redeploy bee_flow
```

A pairing code is also the way back in when this Nextcloud is already bound to an organisation but the connector lost its tenant key.

## Email verification

When a Nextcloud admin's email address belongs to an existing organisation on the Bee Flow server (an exact match, or a matching company domain), the server asks for proof first. The Nextcloud admin who opens Bee Flow sees a code screen, receives a 6-digit code by email and enters it there. Only Nextcloud admins can do this, attempts are rate-limited, and a code can be re-sent. The `/heartbeat` and `/setup/diagnostics` state is `awaiting_email_verification` until it is done.

## Rotate tenant key

**Rotate tenant key** asks the Bee Flow server for a fresh key for the same organisation. The old key stops working at once and the page shows the old and the new fingerprint. Use it when the key may have leaked. If the rotation fails, the current key stays in use.

## Nextcloud certificate

This card only appears when your Nextcloud uses a self-signed certificate that the connector trusts automatically. The connector pinned the first certificate it saw and connects only while Nextcloud presents the same key. After a planned renewal with a new key the connector stops and waits: the card shows the new key, and **Accept the new certificate** confirms it. Alternatively delete `nc-trust/pins.json` in the connector's data folder and restart. For an internal CA, set `BEEFLOW_NC_CA_CERT` instead.

## Clear organisation cache and tenant key diagnostic

- **Clear organisation cache** drops the cached tenant key and re-bootstraps from scratch. Use it when the app loads but every request fails with `401` or shows a sign-in screen because the Bee Flow organisation was deleted or recreated on the server. If the organisation still exists, the connector re-binds to it; otherwise a new one is provisioned (where the server allows it). The previous key is restored if this fails.
- **Run diagnostic** asks the Bee Flow server what it has stored for this Nextcloud instance and compares key fingerprints (not keys). Use it when sign-in fails with *Connector token rejected: no matching tenant key* or `/api/*` keeps answering `502`.

## Programmatic alternative

For automated provisioning (Ansible, Terraform, CI), use the env var; the setup page stays read-only:

```bash
sudo -u www-data php occ app_api:app:setenv bee_flow \
    BEEFLOW_API_BASE_URL https://beeflow.example.com
sudo -u www-data php occ app_api:app:redeploy bee_flow
```

## What about the tenant key?

`BEEFLOW_TENANT_KEY=auto` (default) plays nicely with the setup page — switching targets triggers a re-bootstrap that mints a new key against the new service. If you've explicitly set `BEEFLOW_TENANT_KEY` to a fixed value (e.g. for an enterprise reinstall against an existing tenant), you'll want to update that too via `occ app_api:app:setenv` before / after switching targets. See [Connector → Architecture](Nextcloud-connector-Architecture#bootstrap-flow) for the full key-resolution order.
