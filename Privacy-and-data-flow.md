# Privacy & data flow

When you act on a Nextcloud item, the connector sends the item to the Bee Flow service over TLS. This page is the authoritative description of what's sent, when, and what is **never** sent.

## Always sent

- **At setup** (first start, and again when the connector re-binds): the NC instance ID, version, theming name and base URL (the server re-checks them against your Nextcloud to detect spoofing), and the user ID, email and display name of each Nextcloud admin that has an email address.
- **With every request from the Bee Flow app**: a short-lived token signed with the tenant key that carries your Nextcloud user ID, email, display name and whether you are a Nextcloud admin.
- **At user sync**: the Bee Flow server reads users and group memberships from Nextcloud through the signed `/nc/*` proxy (automatically every 6 hours, or on **Sync now**); the connector does not push them.

## Sent on demand (per user action)

The contents of items you explicitly point the assistant at — and only those items, only at the moment of fetching:

| When you say… | What's sent |
|---------------|-------------|
| "Summarise this file" | The file's contents (not the rest of the folder) |
| "Reply to this email" | The email body + thread headers |
| "Find Q3 reports" | The matching file metadata (paths, sizes, modified dates), not their contents |
| "Create a calendar event for…" | The event description you typed |
| "Search Talk for the discussion about…" | The matching message snippets |

If the assistant chooses to fetch a file's body to answer a search-style query, you'll see a `tool_call` event in the conversation showing the path. Open it to inspect.

## Never sent

- Bulk file/mail/calendar/contacts contents
- Items in folders you didn't reference
- Items belonging to other users
- NC admin secrets, system config, or audit logs
- Browser cookies, session tokens, or device fingerprints

The connector forwards individual requests; nothing is copied, mirrored or indexed by default.

## Detailed by integration

| Integration | What's sent on demand | Endpoints used |
|-------------|------------------------|----------------|
| Files | File contents (binary or text), folder listings, share metadata | WebDAV `PROPFIND` / `GET` / `PUT` |
| Mail | Message body + headers, draft contents you create | `/index.php/apps/mail/api/...` |
| Calendar | Event details (title, time, attendees, body) | CalDAV `REPORT` / `PUT` |
| Contacts | Contact card fields (name, email, phone) | CardDAV |
| Deck | Card title, description, comments, labels | `/index.php/apps/deck/api/v1.0/...` |
| Talk | Message text, room metadata | `/ocs/v2.php/apps/spreed/api/v4/...` |
| Notes | Note body, tags | `/index.php/apps/notes/api/v1/notes` |
| Tasks | VTODO objects (title, due date, completed flag) | CalDAV |
| Activity | Read-only activity feed entries | `/ocs/v2.php/apps/activity/api/v2/activity` |
| Notifications | Notification IDs you reference, dismissed | `/ocs/v2.php/apps/notifications/api/v2/notifications` |
| Tables | Table, column and row data you point at | `/index.php/apps/tables/api/1/...` |
| Forms | Forms and their submissions | `/ocs/v2.php/apps/forms/api/v3/...` |
| Teams | Team names, members, shares | `/ocs/v2.php/apps/circles/circles...` |
| User Status | Your status text + emoji | `/ocs/v2.php/apps/user_status/api/v1/user_status` |

Every request is signed with the tenant-key HMAC and bound to your NC user ID — see [Architecture](Nextcloud-connector-Architecture).

## Inbound webhooks (NC → connector → SaaS)

Automation triggers use Nextcloud's `webhook_listeners` app (see [Architecture](Nextcloud-connector-Architecture#event-subscriptions)). Nextcloud fires an event to the connector, which signs it with the tenant key and forwards it to the Bee Flow server:

| Area | What is forwarded |
|------|-------------------|
| Files and tags | Event type, file ID, path relative to the user, name, extension, the acting user's ID and display name, time. Never the file content |
| Calendar | Event identifiers, calendar ID, calendar owner and who the calendar is shared with (principal and read-only flag, no names). Never the event body |
| Forms | Form ID, title and owner, submission ID, submitter, time. Never the answers |
| Tables | Table and row IDs and the row's values (and the previous values on an update), as the Tables app sends them |
| Deck | Card event type and card fields (title, description, board and stack IDs, due date, done/archived state, label titles, assigned user IDs) |

If `webhook_listeners` is not enabled, none of this is sent. Nextcloud's own user and group events are not forwarded at all.

## Encryption in transit

| Hop | Crypto |
|-----|--------|
| Browser ↔ Nextcloud | Your existing NC TLS configuration |
| Nextcloud ↔ Connector | AppAPI signed proxy (HTTP inside the cluster — relies on cluster network) |
| Connector ↔ Bee Flow service | TLS 1.2+ (HTTPS to `server.beeflow.nl` or your self-hosted server) |
| Bee Flow service ↔ NC (callback) | TLS 1.2+ + HMAC signature |

For self-hosters: you choose your own TLS termination on the Bee Flow service. Caddy / Nginx / Traefik examples in [Self-hosting → Docker Compose](Docker-Compose).

## Privacy Shield

Before a prompt reaches the language model, the **[Privacy Shield](Privacy-shield)** on the Bee Flow server scans it for sensitive data (the connector only forwards; it does not scan). Detection runs in the `guard-service` container of the Bee Flow server, so nothing goes to a third-party detection API. Detecting and blocking personal data is available in every tier (Free and up). With **Tokenize** (Pro and Enterprise) matches are replaced with placeholders, the model only ever sees the placeholders, and the original values are restored in the reply, only on your screen. See the Privacy Shield page for the category list.

## Retention

| Layer | Retention |
|-------|-----------|
| Connector RAM | Per-request only — no on-disk caching of fetched items |
| Connector tenant-key cache | `${APP_PERSISTENT_STORAGE}/tenant-key.json`, mode `0600`. Persists across restarts. Contains: `tenantKey`, `organizationId`, `organizationName`, `ncInstanceId`, `ncVersion`, `boundApiBaseUrl`, `provisionedAt`. |
| Connector state files | Next to it in `${APP_PERSISTENT_STORAGE}`: `setup-config.json` (server choice, public Nextcloud URL), `pending-bootstrap.json` and `bootstrap-last-error.json` while a bootstrap is open or failed, `talk-bot.json` (the Talk bot secret), `studio-app-menus.json` and `nc-trust/pins.json`. No user content |
| Bee Flow service (chat history) | As long as the conversation exists (deletable by the user) |
| Bee Flow service (raw file bodies) | Held only for the duration of the LLM turn unless explicitly indexed into a Knowledge Base |

## How to inspect what's leaving

| Need to verify | Where to look |
|----------------|----------------|
| Per-call NC API access | `tail -f data/nextcloud.log \| grep bee_flow` |
| Per-call connector activity | `docker logs nc_app_bee_flow --tail 200 -f` |
| Per-tool-call provenance in chat | Inline tool-call rows in the conversation — click to expand request/response |
| Per-org audit | **Admin → Audit & compliance** (audit log export and the Compliance Center are Enterprise features) |

## Full policy

See [https://beeflow.nl/privacy](https://beeflow.nl/privacy).
