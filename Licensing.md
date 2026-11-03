# Licensing

Bee Flow uses **fair-code** licensing. The server, the frontend, the desktop and mobile clients and the Python sidecars are released under the **Sustainable Use License** (SUL). The Nextcloud connector is **AGPL-3.0-or-later**.

> **In short**: you can self-host Bee Flow for free for your own organisation. You cannot offer Bee Flow as a paid service to third parties without a commercial agreement.

## Component licence matrix

All components live in one repository, [Bee-Flow/Bee-Flow](https://github.com/Bee-Flow/Bee-Flow). See [LICENSE.md](https://github.com/Bee-Flow/Bee-Flow/blob/main/LICENSE.md) for the canonical table.

| Directory | Licence | Why |
|-----------|---------|-----|
| `server/` | Sustainable Use License | Allows free self-hosting; protects against pure SaaS resale. |
| `agent-hub/` (frontend) | Sustainable Use License | Same. |
| `desktop/`, `mobile/` | Sustainable Use License | Clients for the same server. |
| `guard-service/`, `classify-service/` | Sustainable Use License | Optional Python sidecars. |
| `nextcloud-connector/` | AGPL-3.0-or-later | Required by the Nextcloud App Store. |

The documentation is Markdown in `docs/docs/` in the same repository and is published to the [GitHub wiki](https://github.com/Bee-Flow/Bee-Flow/wiki).

## Free and paid licences

Bee Flow has four licences: **Free**, **Starter**, **Pro** and **Enterprise**. Every higher licence has the features of the ones before it. Free needs no licence key. [Tiers](Tiers) lists what each licence includes.

## How feature gating works

```
            ┌───────────────────────────┐
            │ Bee Flow licence-server   │  (PRIVATE — Bee Flow only)
            │ Mints signed JWT licenses │
            │ RS256 private key         │
            └─────────────┬─────────────┘
                          │ signs
                          ▼
        ┌─────────────────────────────────┐
        │ JWT (delivered by mail/dash)    │
        └─────────────────┬───────────────┘
                          │ admin pastes
                          ▼
   ┌───────────────────────────────────────────────────────┐
   │ Bee Flow server (PUBLIC, fair-code)                   │
   │ Verifies the JWT against the licence public key       │
   │ requireLicenseFeature(name) middleware enforces gates │
   └───────────────────────────────────────────────────────┘
```

The verification code is part of the open-source server: read it in [`server/license/`](https://github.com/Bee-Flow/Bee-Flow/tree/main/server/license). The main files:

- `verify.js`: JWT signature verification (RS256) against the public key.
- `tiers.js`: which features each tier unlocks.
- `middleware.js`: the `requireLicenseFeature(name)` Express middleware.

A licence is a JWT with claims like:

```
{
  "iss": "license.beeflow.nl",
  "sub": "org_abc",
  "license_id": "lic_123",
  "tier": "pro",
  "limits": { ... },
  "features": ["..."],
  "exp": 1759276800
}
```

The server validates the signature, the issuer, `license_id` and that `exp` is in the future, then resolves the tier and features for every request.

## What stops at the gate

A route that needs a feature the licence does not include answers **403 Forbidden** with `error: "feature_locked"` (or `tier_required`), the required tier and an upgrade link. The UI hides or locks the matching entries. Data is never deleted on a downgrade or expiry.

## Refresh policy

Licences are **valid offline** for their `exp` window. Revocation checking is **opt-in**: with `LICENSE_REFRESH_URL` unset, the default, the server never contacts the licence server. Set it to enable a periodic check of monthly licences (a tick every hour, a licence is re-checked when its last check is older than 24 hours). If the licence server cannot be reached, a 10-day grace window applies before a monthly licence counts as expired. Yearly licences are not re-checked; their `exp` is authoritative. See [Applying a licence key](Applying-a-licence-key).

## AGPL isolation: connector ↔ server

The Nextcloud connector (`nextcloud-connector/`) is licensed under **AGPL-3.0-or-later**, while the rest of the platform (`server/`, `agent-hub/`, sidecars) is under the Sustainable Use License. The Nextcloud App Store requires AGPL for ExApps, so this split is deliberate.

The split is legally bounded because the connector and the server are two **separate programs** that communicate only over HTTP, authenticated with JWT tokens. There is no static or dynamic linking, no shared address space, no in-process FFI — nothing that would combine them into a single work for copyright purposes.

Concrete evidence in the code:

- The connector's outbound HTTP call site lives in [nextcloud-connector/src/server.js](https://github.com/Bee-Flow/Bee-Flow/blob/main/nextcloud-connector/src/server.js); it sets `X-Beeflow-Source: nextcloud-connector`.
- The server's inbound JWT verification is in [server/auth/connectorJwt.js](https://github.com/Bee-Flow/Bee-Flow/blob/main/server/auth/connectorJwt.js).
- The unauthenticated handshake during first-time pairing is in [server/auth/connectorBootstrap.js](https://github.com/Bee-Flow/Bee-Flow/blob/main/server/auth/connectorBootstrap.js).
- The middleware wiring in [server/index.js](https://github.com/Bee-Flow/Bee-Flow/blob/main/server/index.js).

This matches the FSF's published interpretation of the GPL/AGPL family ("Mere aggregation" and "separate programs in pipes" — see [GPL FAQ](https://www.gnu.org/licenses/gpl-faq.html)). AGPL §13 ("Remote Network Interaction") therefore covers the connector itself but does not propagate to the server.

If you fork the connector and modify it, AGPL §13 obliges you to make your modified connector source available to the connector's users — even if those users only interact with it over a network. That obligation does not extend to the Bee Flow server, which remains under its own license.

The full statement of this argument lives in [NOTICE.md](https://github.com/Bee-Flow/Bee-Flow/blob/main/NOTICE.md) at the repo root.

## Pages

- [Tiers](Tiers): what each licence includes.
- [Applying a licence key](Applying-a-licence-key): paste the JWT you received.
- [Fair-code FAQ](Fair-code-FAQ): what you can and can't do.

## Buying a key

For prices and signup, see [https://beeflow.nl](https://beeflow.nl). For volume, non-profit or education discounts, email [info@beeflow.nl](mailto:info@beeflow.nl).
