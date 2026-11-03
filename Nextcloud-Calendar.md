# Nextcloud — Calendar

CalDAV-backed access to the user's calendars.

| | |
|---|---|
| Integration ID | `nextcloud-calendar` |
| Auth | NC session via connector |
| Access scope | Per user: off, only selected calendars, or everything |
| Source | `server/integrations/nextcloudCalendarTools.js` |

## Tools

| Tool | Purpose |
|------|---------|
| `nextcloud_calendar_list` | List the user's calendars with colour and read/write status. |
| `nextcloud_calendar_list_events` | List events of a calendar within a date range. |
| `nextcloud_calendar_search_events` | Search events by text (summary, description, location, attendees), optionally within a date range. |
| `nextcloud_calendar_get_event` | Fetch one event by its uid. |
| `nextcloud_calendar_create_event` | Create an event. Times are ISO 8601; UTC is assumed when no time zone is given. |
| `nextcloud_calendar_update_event` | Update fields of an event; omitted fields are kept. |
| `nextcloud_calendar_delete_event` | Delete an event. |

## Recurring events and time zones

Updating an event changes only the fields you pass: everything else in the stored event, including recurrence rules, attendee roles and the original time zone, is kept. When you give a time without a time zone, UTC is assumed. Use IANA names (`Europe/Amsterdam`, not `CET`).

## Privacy

Event bodies (the description / notes field) and attendee details are tool results and are scanned by the [Privacy Shield](Privacy-shield) before they reach the model.

## Common errors

| Error | Cause | Fix |
|-------|-------|-----|
| `403 Forbidden` on shared calendar | User lacks write permission | Owner shares with edit rights. |
| `409 Conflict` on update | Stale ETag (someone else edited concurrently) | Re-fetch and retry. |
| `Invalid TZID` | Bad time zone | Use IANA names (`Europe/Amsterdam`, not `CET`). |
