# Applying a licence key

After purchase, you receive a licence key (a signed JWT) in your inbox. Without a key, an install runs on the Free licence.

## Public key

The server verifies a key against a public key. In production you must provide it, because the server refuses the development key bundled in the repository unless `LICENSE_ALLOW_BUNDLED_KEY=true`. Set one of:

- `LICENSE_PUBLIC_KEY`: the PEM inline (use `\n` for line breaks).
- `LICENSE_PUBLIC_KEY_FILE`: a path to a PEM file, for example `/app/data/license-public-key.pem`.
- `LICENSE_JWKS_URL`: an `https://` key-set URL; the key whose `kid` matches the JWT is used. See [Connecting to the license server](https://github.com/Bee-Flow/Bee-Flow/blob/main/docs/docs/licensing/server-deploy.md).

Restart the server after changing these. The selfhost `.env` template documents them.

## Self-hosted: server-wide licence

On a self-hosted install, a super-admin applies **one** licence that governs **every organisation** on the server.

1. Sign in as a super-admin.
2. Open **Admin → Server licence**.
3. Click **Apply server-wide licence**, paste the licence key (or an admin blob that starts with `beeflow-admin-v1.`) and confirm with **Activate server-wide**.

The server verifies the signature and applies the licence immediately. No restart is needed. While a server-wide licence is active:

- Every organisation resolves to the server-wide licence. Per-organisation licences are ignored.
- Per-organisation activation is disabled, and the organisation shows "Tier is managed server-wide".
- Deactivating the server-wide licence from the same panel restores per-organisation licences on the next request. Per-organisation rows stay in the database.

Restrictions:

- Super-admin only. Others receive `super_admin_required`.
- A Free-level key is rejected (`community_server_license_pointless`): Free is the default for every install.

Applying a server-wide licence overrides every organisation at once, so on a multi-tenant install apply it deliberately.

On Bee Flow Cloud, the plan of an organisation comes from its subscription, shown under **Settings → Organisation → License & Usage**.

### API

```bash
# Apply
curl -X POST https://beeflow.example.com/api/license/activate \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <super_admin_jwt>" \
  -d '{ "token": "eyJhbG...", "scope": "server" }'

# Remove
curl -X DELETE 'https://beeflow.example.com/api/license/deactivate?scope=server' \
  -H "Authorization: Bearer <super_admin_jwt>"
```

`scope` can also be `organization` (organisation admins) or `consumer` (a personal licence for the signed-in user).

## Verifying the active licence

```bash
curl https://beeflow.example.com/api/license/status \
  -H "Authorization: Bearer <admin_jwt>"
```

The response holds the resolved `tier`, its `features` and `limits`, the `source` (`license_key` for a key), the `scope`, and the licence details: `issuer`, `issuedAt`, `expiresAt`, `billingInterval`, `lastRefreshAt` and `refreshStatus`. `serverOverride: true` means the server-wide licence governs.

## JWT structure

The licence is a JWT signed with RS256. Claims:

```json
{
  "iss": "license.beeflow.nl",
  "sub": "org_abc",
  "license_id": "lic_123",
  "tier": "pro",
  "billing_interval": "yearly",
  "features": ["..."],
  "limits": {},
  "max_seats": 25,
  "iat": 1715212800,
  "exp": 1746748800
}
```

`iss`, `license_id` and `exp` are required. A seat cap (`max_seats`) limits how many users an organisation can have. Verification logic lives in [`server/license/verify.js`](https://github.com/Bee-Flow/Bee-Flow/blob/main/server/license/verify.js).

## Rotating

Apply a new key at any time; it replaces the old one. On renewal, replace the key and you are done. On an upgrade, the features of the higher licence become available on the next request.

## Removing

Deactivate the licence from **Admin → Server licence** (or the API above). The install reverts to the Free licence. Premium features become unavailable but **all data is preserved**: definitions and indexed knowledge bases stay, and the audit log keeps its rows. Applying a valid key again restores everything.

## Expiry

A key is valid until its `exp`. After that the server treats it as expired and the install falls back to Free. Renew at [https://beeflow.nl](https://beeflow.nl).

## Troubleshooting

| Error code | Cause | Fix |
|------------|-------|-----|
| `invalid_signature` | The key was altered, or it was issued for a different issuer than the public key you configured. | Check that you pasted the key completely and that the public key matches. |
| `token_expired` | `exp` is in the past. | Renew the key. |
| `token_not_yet_valid` | The key's start time is still in the future. | Check the server clock. |
| `no_public_key_configured` | No usable public key (in production the bundled key is refused). | Set `LICENSE_PUBLIC_KEY` or `LICENSE_PUBLIC_KEY_FILE`. |
| `missing_iss`, `missing_license_id`, `missing_exp` | The JWT lacks a required claim. | Request a new key. |
| `super_admin_required` | Server-wide licences need a super-admin. | Sign in as a super-admin. |

A revoked licence (reported by the refresh check) drops to Free immediately.

## Refresh and air-gapped use

Refresh is opt-in. With `LICENSE_REFRESH_URL` unset the server never contacts the licence server, and the licence is valid offline through `exp`. To rotate, apply a new key.

With `LICENSE_REFRESH_URL` set, monthly licences are re-checked about every 24 hours (the scheduler ticks hourly). A failed check is non-fatal: a 10-day grace window applies. `LICENSE_REFRESH_DISABLED=true` turns the refresh off even if the URL is set. `LICENSE_CRL_URL` optionally polls a revocation list, also for air-gapped installs that can reach only that endpoint.
