# Google Workspace

Bee Flow connects to Google Workspace via OAuth 2.0. Each Workspace service is a separate integration ID with its own OAuth scopes.

## Setup

1. Create a Google Cloud project at [https://console.cloud.google.com](https://console.cloud.google.com).
2. Enable the APIs you want: Gmail, Calendar, Drive, Docs, Sheets, Slides, Keep, People, Google Meet REST API (for [Meeting Notes](#google-meet-meeting-notes)).
3. **APIs & Services → Credentials → Create OAuth client ID** — type Web Application.
4. Add the redirect URIs you need. They are different for the two flows and both must be registered if you use both:
   - Signing in with Google: `https://your-host/auth/callback/google`
   - Connecting Gmail / Calendar / Drive and the other Workspace services: `https://your-host/api/integrations/google/callback`
5. In Bee Flow, go to **Admin → Authentication**, open the Google OAuth 2.0 provider, and enter the **Client ID** and **Client Secret**. There are no environment variables for this.
6. Users then see a Google Workspace connect tile in **Settings → Connections**.

For org-wide Workspace deployments, register Bee Flow as an internal app in the Google Workspace admin console.

## Integrations & scopes

All Workspace integrations share one Google connection. The user consents once, and the connection carries these scopes: `drive`, `gmail.readonly`, `gmail.compose`, `gmail.send`, `gmail.modify`, `calendar`, `presentations`, `spreadsheets`, `documents`, `contacts`, plus the two Meet scopes used by [Meeting Notes](#google-meet-meeting-notes). Which tools a user gets depends on which integrations are enabled for the organisation and the user's groups.

| Integration ID | Tools |
|----------------|-------|
| `gmail` | `gmail_search`, `gmail_read`, `gmail_read_many`, `gmail_read_attachment`, `gmail_compose`, `gmail_create_draft`, `gmail_list_labels`, `gmail_modify_labels`, `gmail_bulk_modify`, `gmail_mark_read`, `gmail_mark_unread`, `gmail_archive`, `gmail_trash` |
| `google-calendar` | `calendar_list_events`, `calendar_search_events`, `calendar_create_event`, `calendar_update_event`, `calendar_delete_event` |
| `google-drive` | `drive_search`, `drive_list_files`, `drive_list_recent`, `drive_get_file`, `drive_get_content`, `drive_upload_file`, `drive_create_folder`, `drive_move_file` |
| `google-docs` | `docs_create`, `docs_read`, `docs_append`, `docs_replace_text` |
| `google-sheets` | `sheets_list`, `sheets_list_tabs`, `sheets_get_values`, `sheets_append_rows`, `sheets_update_range`, `sheets_create` |
| `google-slides` | `slides_list`, `slides_get`, `slides_create`, `slides_replace_text`, `slides_export_pdf` |
| `google-contacts` | `contacts_search`, `contacts_list`, `contacts_create`, `contacts_update` |
| `google-keep` | `keep_list`, `keep_get`, `keep_create`, `keep_delete` |
| `google-groups` | `groups_list_conversations`, `groups_read_conversation`, `groups_reply` |
| `google-meet` | No agent tools; powers [Meeting Notes](#google-meet-meeting-notes) (`meetings.space.readonly`, `meetings.space.settings`) |

## Per-tool detail

### Gmail

- **Reading** — `gmail_search` accepts the same query syntax as the Gmail UI (`from:alice subject:invoice newer_than:7d`).
- **Composing** — `gmail_compose` writes a new email or a reply and shows a preview with **Send**, **Save as Draft** and **Discard**; nothing is sent until you choose. A reply needs the ID of the message it answers (`replyToMessageId`) and keeps the thread. `gmail_create_draft` saves a draft without sending.
- **Many emails at once** — in an automation, read a whole search result with `gmail_read_many` (up to 100 emails, sent to Gmail as [batches](https://developers.google.com/workspace/gmail/api/guides/batch) of 50) and change them with `gmail_bulk_modify` (labels, read/unread, archive: up to 1,000 emails in one request), instead of one call per email in a *for each*. Every email still counts toward Gmail's per-user quota, but the round trips drop from one per email to one or two per list. Label names are looked up once a minute per run, not once per email.
- **Rate limits** — when Google says a mailbox is over its rate limit (429, or 403 `userRateLimitExceeded` / `rateLimitExceeded`), Bee Flow waits (its `Retry-After` when given, otherwise about 1, 2 and 4 seconds) and tries again. A request that sends an email is never repeated.

### Calendar

- Creating an event shows a draft for your approval first. Set `addGoogleMeet` to add a Google Meet link.
- All-day and timed events are supported, with a time zone.

### Drive

- `drive_get_content` reads text, PDFs and Google-native files: Docs are exported as plain text and Sheets as CSV.
- `drive_upload_file` uploads a file; `drive_list_recent` lists files modified since a date, without their content.
- A spreadsheet in Drive (a native Google Sheet, or an uploaded xlsx/csv) can also become a live **datatable** — see [Spreadsheets as datatables](Spreadsheet-files-as-datatables).

### Docs, Sheets and Slides

- Docs: read (including tabs), create, append text, and replace text.
- Sheets: read a range or a named tab, append rows, overwrite a range, create a spreadsheet.
- Slides: read the text of a deck, create a blank presentation, replace placeholder text (for templates) and export to PDF.

### Keep

- Notes only (not "Reminders" — those are part of Google Tasks). The Keep API is available for Google Workspace accounts only; creating and deleting a note asks for your approval.

### Contacts

- Search and list return name, email and phone; creating or updating a contact shows a preview you approve.

### Groups

- Google Groups conversations are email threads. The tools search your Gmail for messages sent to a group address, read a conversation and reply to the group.

## Google Meet meeting notes

> [!WARNING]
> **Pro tier feature**
>
> Meeting Notes requires a Pro or higher licence key.

Connect your Google account and your **recorded** Google Meet meetings become Meeting Notes automatically — transcript, summary and action items, produced by Bee Flow's own pipeline.

### How it works

No bot joins your calls. Bee Flow combines three Google APIs on your own OAuth connection:

1. **Calendar API** — finds upcoming and recently ended calendar events with a Meet link. They appear in **Meeting Notes → Upcoming** next to your Nextcloud Talk meetings.
2. **Meet REST API v2** — after the meeting ends, resolves the conference record and waits for Google to finish generating the recording (usually minutes; Google gives no SLA).
3. **Drive API** — downloads the recording file from the organizer's Drive.

The audio track is extracted (the video is discarded immediately), transcribed with your **WhisperX** service, speaker-labelled from the Meet participant roster, then summarised. Google's own transcript / Gemini notes are never used — the pipeline is the same one that handles Nextcloud Talk recordings, so language behaviour and summary quality match.

### Requirements

| Requirement | Detail |
|---|---|
| A recording exists | Bee Flow only imports meetings that were **recorded in Meet**. Recording is a Google Meet product feature: it works only when the **organizer has Google Workspace Business Standard or higher**. Free Gmail accounts can never produce recordings — there is nothing to import. |
| Recording was started | Someone must press record in the meeting, or the organizer pre-configures auto-recording (see below). Unrecorded meetings are skipped quietly. |
| Meet scopes granted | The Google connection must include the two Meet scopes (see below). |
| WhisperX reachable | `WHISPERX_URL` (or the URL in Admin → Integrations → Transcription) must point at your WhisperX service — see the self-hosting notes. |
| Bee Flow licence | Pro or higher (`meeting_notes` feature). |

### Organizer vs attendee

The recording file lands in the **organizer's Drive**. All participants can see *that* a recording exists, but usually **only the organizer's connected account can download it**:

- **You organized the meeting** — auto-import works end-to-end from your account. Attendees from your org who also connected Google get the finished note shared with them automatically.
- **You only attended** — the meeting shows **recording held by organizer** (`no_drive_access`). Ask the organizer to connect their Google account to Bee Flow, or have them share the file with you and import it manually.

This is a Google access-control property, not a Bee Flow limitation. For teams that live in Meet, make sure the people who *organize* the meetings connect their accounts.

### OAuth scopes & re-authorizing

Meeting Notes adds two scopes to the Google connection:

| Scope | Purpose |
|---|---|
| `meetings.space.readonly` | Read conference records, recording metadata and the participant roster. Google classifies this scope as *sensitive*. |
| `meetings.space.settings` | Pre-configure auto-recording on meetings you organize (`spaces.patch`). |

**Connections made before this feature shipped don't have these scopes yet.** Affected users see an "Update needed" badge in **Settings → Connections** and a reconnect banner in the Upcoming tab. One click on **Re-authorize** runs an incremental consent — existing Gmail / Calendar / Drive grants are kept, only the Meet scopes are added. Users who sign in *with* Google (SSO) re-consent automatically at their next login.

### Upcoming tab & auto-recording

- Every calendar meeting with a Meet link shows in **Meeting Notes → Upcoming** with a per-meeting **record / skip toggle** — per occurrence, or for the whole series.
- With **auto-record configuration** enabled in settings, toggling a meeting on pre-sets Meet's auto-recording on the conference space — but **only for meetings you organize**: Google restricts this to the host, and it requires a Workspace edition with recording. Meetings organized by someone else show **Record in Meet** instead — someone still has to press record in the call; Bee Flow picks the recording up afterwards.
- Auto-import (off by default), import scope (only meetings you organize vs. any calendar meeting with a Meet link) and default transcription language live in **Settings → Preferences → Meeting notes**; org admins get the same controls org-wide under **Settings → Organisation**.
- Manual import always works: **New transcription → Google Meet** lists your recent recorded meetings.

### Statuses & errors

Stable codes shown in the Upcoming tab and import panel:

| Code | Meaning | Fix |
|---|---|---|
| `not_connected` | No Google connection | Connect in Settings → Connections. |
| `needs_meet_scopes` | Connection predates the Meet scopes | Re-authorize (one click, incremental consent). |
| `needs_reauth` | Refresh token revoked / expired | Reconnect; pending imports resume automatically. |
| `no_recording` | Meeting ended but was never recorded | Expected and quiet — nothing to import. |
| `no_conference` | The event's Meet link was never joined | Nothing to import. |
| `no_drive_access` | Only the organizer's account can download this recording | Ask the organizer to connect, or share the file and import manually. |
| `recording_too_large` | Extracted audio exceeds the 500 MB cap | Import a shorter portion manually. |
| `unsupported_edition` | Auto-record pre-config rejected: the Workspace edition has no recording | Organizer needs Business Standard+. |
| `failed` | Transcription/summary failed after retries | Check server + WhisperX logs; re-import manually. |

### Self-hosting notes

- **Set the OAuth consent screen to *Internal*** (available on Google Workspace). An *External* consent screen left in *Testing* mode expires refresh tokens after **7 days** — every user would have to reconnect weekly, and background imports would park as `needs_reauth`. External + *In production* works but requires Google's app verification because `meetings.space.readonly` is a sensitive scope; for a self-hosted instance used by your own Workspace, Internal is the right choice and needs no verification.
- **Enable the Google Meet REST API** in your Google Cloud project, alongside Calendar and Drive.
- **Point `WHISPERX_URL` at your own WhisperX service** (or set the URL under Admin → Integrations → Transcription). There is deliberately no hosted fallback: if no WhisperX URL is configured, Meet imports fail rather than sending meeting audio anywhere else. See [Environment variables](Environment-variables).

### Privacy

- Meeting transcripts and summaries are stored **server-readable** in Postgres — the same as Nextcloud Talk notes, **not** zero-knowledge encrypted. Anyone with database access can read them; factor this into your retention policy.
- Audio is transcribed by your own WhisperX service; the extracted audio and transcript text never leave your infrastructure except for the LLM summarisation step, which follows your normal model-provider configuration and Privacy Shield settings.
- **Recording consent is handled by Google Meet itself** — Meet announces the recording to all participants and asks for consent in-call. Bee Flow never records anything; it only imports what Meet already produced.

## Auto-refresh

The Google Auth library auto-refreshes access tokens on 401. Refresh tokens are stored encrypted in Postgres, keyed by `MASTER_ENCRYPTION_KEY`.

## Privacy

All bodies retrieved from Gmail / Drive / Docs are tool results and flow through the [Privacy Shield](Privacy-shield). Detecting and blocking personal data is available in every tier; tokenising it (so the model only sees placeholders) is Pro and above.

## Common errors

| Error | Cause | Fix |
|-------|-------|-----|
| `invalid_grant` on refresh | Token revoked / user changed password | User reconnects in Settings → Connections. |
| `403 insufficient scope` | App requested fewer scopes than the tool needs | Add the scope and have the user reconnect. |
| `429 quota exceeded` | Per-day API quota | Raise quota in Google Cloud Console or throttle. |
| `Drive item too large` | Over the server's fixed 20 MB JSON body limit | Not tunable — skip the body and use metadata only, or split the file. |
