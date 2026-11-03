# Nextcloud — Files & WebDAV

The umbrella Nextcloud integration. Backs all file operations the assistant performs against your Nextcloud.

| | |
|---|---|
| Integration ID | `nextcloud` |
| Auth | NC session through the connector (when embedded) **or** OAuth Bearer (standalone) **or** Basic + app password (fallback) |
| Access scope | Per user: off, only selected folders, or everything (see Scopes & permissions below) |
| Source | `server/integrations/nextcloudTools.js`, `server/integrations/nextcloudFiles/` |

## Tools exposed

| Tool | Purpose |
|------|---------|
| `nextcloud_list_files` | List files and folders in a folder. |
| `nextcloud_search_files` | Search files and folders by name. |
| `nextcloud_search` | Search everything in Nextcloud at once: files, Talk messages, calendar events, contacts, Deck cards, Mail and other apps with a search provider. |
| `nextcloud_folder_tree` | Show the folder tree. |
| `nextcloud_read_file` | Fetch the contents of a file — PDF, DOCX, PPTX (slide text + speaker notes, one section per slide), XLSX/CSV and plain text go through the same extraction pipeline chat uploads use. |
| `nextcloud_upload_file` | Upload a new file or overwrite. Inside an automation, `sourceHandle: {kind: "generated_file", fileId}` pushes the file a `generate_document`, `fill_document` or `presentation` step kept — bind the whole handle from that step's `output.sourceHandle`. |
| `nextcloud_create_spreadsheet` | Build a real `.xlsx` / `.ods` from rows (or append to one) — opens in Nextcloud Office. |
| `nextcloud_create_document` | Build a real `.docx` / `.odt` from text or markdown — opens in Nextcloud Office. |
| `nextcloud_create_presentation` | Build a real `.pptx` in the organisation's house style from structured slides or a markdown outline; answers with the `/f/<fileId>` link that opens it in Nextcloud Office (Impress). |
| `nextcloud_convert_file` | Convert a file to another format (for example DOCX to PDF) with Nextcloud Office. |
| `nextcloud_direct_link` | Make a short-lived direct download URL for a file. |
| `nextcloud_create_folder` | Create a folder. |
| `nextcloud_move` / `nextcloud_copy` | Move or rename, copy (server-side). |
| `nextcloud_delete` | Delete (moves to the trash bin). |
| `nextcloud_create_share` | Create a public share link, optionally with a password and expiry date. |
| `nextcloud_share_with_user` / `nextcloud_share_with_group` / `nextcloud_share_by_email` | Share with a user, a group or by email. `nextcloud_list_groups` finds group ids. |
| `nextcloud_list_shares` / `nextcloud_update_share` / `nextcloud_delete_share` | Review, change and revoke shares. |
| `nextcloud_list_versions` / `nextcloud_restore_version` | Browse the version history and restore a version. |
| `nextcloud_list_trash` / `nextcloud_restore_from_trash` / `nextcloud_permanent_delete_trash` | Browse the trash bin, restore an item, or remove it for good. |
| `nextcloud_list_tags` / `nextcloud_create_tag` / `nextcloud_tag_file` / `nextcloud_untag_file` / `nextcloud_find_files_by_tag` | System tags. |
| `nextcloud_list_file_comments` / `nextcloud_add_file_comment` | Read and add comments on a file. |

All tools take paths relative to the user's root (`/Documents/Foo.pdf`, not `/remote.php/dav/files/<uid>/Documents/Foo.pdf`).

## Nextcloud Teams and Forms

Two more Nextcloud integrations have no page of their own.

- **Teams** (`nextcloud-teams`, needs the Teams/Circles app): `nextcloud_teams_list`, `nextcloud_teams_get`, `nextcloud_teams_create`, `nextcloud_teams_update`, `nextcloud_teams_delete`, `nextcloud_teams_list_members`, `nextcloud_teams_add_members`, `nextcloud_teams_remove_member` and `nextcloud_teams_set_member_level` manage teams and their members. `nextcloud_share_with_team` shares a file or folder with a whole team.
- **Forms** (`nextcloud-forms`, needs the Forms app): `nextcloud_forms_list`, `nextcloud_forms_get`, `nextcloud_forms_create`, `nextcloud_forms_add_question`, `nextcloud_forms_update_settings` (title, expiry, anonymity, open/close) and `nextcloud_forms_delete` manage forms; `nextcloud_forms_get_submissions` returns the responses keyed by question text, so an automation can bind them directly.

Both follow the same access scope rules as the other Nextcloud integrations (Forms can be limited to selected forms).

## Auth details

### Embedded in Nextcloud (preferred)

Through the connector's HMAC `/nc/*` proxy. The Bee Flow service signs the call with the tenant key; the connector forwards it to NC with `EX-APP-USER-ID: <yourUid>`. AppAPI switches the request context server-side. **No password ever leaves Nextcloud**.

### Standalone (no connector)

OAuth 2.0 with Nextcloud. Register the OAuth client in NC at **Administration → Security → OAuth 2.0 clients** with the redirect URI `https://your-host/auth/callback/nextcloud`. Then, in Bee Flow, go to **Admin → Authentication**, open the Nextcloud OAuth 2.0 provider, and enter the **Nextcloud URL** and the OAuth **Client ID** and secret. There are no environment variables for this.

Clients registered before the provider-parameterised routes existed use `https://your-host/auth/callback` (no provider segment). That path still works and is kept for exactly those registrations; use the one above for a new client.

### Basic + app password (fallback)

For users who didn't connect via OAuth. The user enters the Nextcloud URL, the username and an app password under **Settings → Connections → Nextcloud** (generate the app password in Nextcloud under Settings → Security → Devices & sessions). The password is stored encrypted at rest. Users who signed in through OAuth can also use **Auto-create from OAuth session**, which makes a short-lived app password.

## Scopes & permissions

All tools run under the calling user's NC permissions. The assistant cannot access other users' files; sharing tools require the user's existing share permissions.

On top of that, each user decides what Bee Flow may reach, under **Settings → Connections → Nextcloud** ("What Bee Flow may access"). Per integration the choice is **Off**, **Only selected** (folders for Files; the same applies to calendars, address books, boards, conversations, task lists, mail accounts, tables and forms) or **Everything**. The default is everything. The server enforces it for chats, automations and apps alike. **Revoke all Nextcloud access** turns everything off at once.

## Privacy Shield interaction

File contents pulled via `nextcloud_read_file` are tool results and are scanned by the [Privacy Shield](Privacy-shield) before they reach the model. Detecting and blocking personal data is available in every tier; tokenising it is Pro and above.

## Common errors

| Error | Cause | Fix |
|-------|-------|-----|
| `401 Unauthorized` | App password rotated | Re-add it under Settings → Connections → Nextcloud. |
| `403 Forbidden on share` | User lacks share permission | NC admin grants the share role. |
| `404 Not Found` | Path typo | Use absolute paths from user root. |
| `Quota exceeded` | NC quota | Free up space or raise quota in NC. |

## Group-level disable

Org admins can disable `nextcloud` at the org or per-group level. Disabling for a group removes all the file tools from that group's users. See [Admin → NC integrations](Nextcloud-integrations).
