# Nextcloud — Tasks

[Nextcloud Tasks](https://apps.nextcloud.com/apps/tasks) — VTODO-based to-do lists synced via CalDAV.

| | |
|---|---|
| Integration ID | `nextcloud-tasks` |
| Auth | NC session |
| Required NC app | `tasks` |
| Source | `server/integrations/nextcloudTasksTools.js` |

## Tools

| Tool | Purpose |
|------|---------|
| `nextcloud_tasks_list_lists` | List task lists (CalDAV calendars). Each reports `supportsTasks` and `writable`; create tasks only in lists where both are true. |
| `nextcloud_tasks_list` | List the tasks in a list, filtered by `open` or `completed`. |
| `nextcloud_tasks_search` | Search by summary, description or location. |
| `nextcloud_tasks_get` | Fetch one task by uid. |
| `nextcloud_tasks_create` | Create a task. Priority runs from 1 (highest) to 9 (lowest), 0 for none. |
| `nextcloud_tasks_update` | Edit fields of a task. |
| `nextcloud_tasks_complete` | Mark a task completed, or reopen it. |
| `nextcloud_tasks_delete` | Delete. |

## Endpoints (CalDAV / VTODO)

```
PROPFIND /remote.php/dav/calendars/{uid}/
REPORT   /remote.php/dav/calendars/{uid}/{cal}/   (with VTODO filter)
GET      /remote.php/dav/calendars/{uid}/{cal}/{todo}.ics
PUT      /remote.php/dav/calendars/{uid}/{cal}/{todo}.ics
```

VTODO fields used: `SUMMARY`, `DESCRIPTION`, `DUE`, `PRIORITY`, `STATUS`, `PERCENT-COMPLETE`, `CATEGORIES`, `RELATED-TO` (subtasks).

## Use cases

- "Add a task `Pay invoice` due Friday with priority 5."
- "List my open tasks in the `Work` list."
- (Automation) On a Deck card with `due_date` set, mirror it as a Tasks todo.

## Common errors

| Error | Cause | Fix |
|-------|-------|-----|
| No task list that supports tasks | User hasn't created a task list | Create one in the Tasks app first. |
| `Cannot delete completed task` (some setups) | NC config | Toggle `Show completed tasks` in the app. |
