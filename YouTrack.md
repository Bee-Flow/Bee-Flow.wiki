# YouTrack

JetBrains' issue tracker. Bee Flow can search and read issues, create and update them, comment, assign, link, tag and log work.

## Setup

1. Generate a permanent token in YouTrack: **Profile → Account Security → Tokens → New token**, scope `YouTrack`.
2. In Bee Flow, go to **Settings → Connections → YouTrack**, enter your YouTrack URL (for example `https://your-org.youtrack.cloud`) and the permanent token, and save.

Both values are stored per user and encrypted at rest. Each user connects their own YouTrack account, or uses a connection that someone lent to them.

## Tools

| Tool | Purpose |
|------|---------|
| `youtrack_list_projects` | List the projects visible to the token, with short names and IDs. Call it first. |
| `youtrack_search_issues` | Search with YouTrack's query language. |
| `youtrack_get_issue` | Read one issue: description, state, assignee, reporter, comments, tags and custom fields. |
| `youtrack_get_issue_comments` | Read the comments of an issue. |
| `youtrack_create_issue` | Create an issue. The assistant searches for an existing one first to avoid duplicates. |
| `youtrack_update_issue` | Change state, priority, type or other fields by running a YouTrack command. |
| `youtrack_add_comment` | Add a comment to an issue. |
| `youtrack_find_user` | Find users by name, login or email. |
| `youtrack_change_assignee` | Assign an issue to a login, or `Unassigned`. |
| `youtrack_link_issues` | Link two issues (`relates to`, `duplicates`, `subtask of`). |
| `youtrack_log_work` | Log spent time on an issue. The project must have time tracking enabled. |
| `youtrack_manage_tags` | Add or remove a tag on an issue. |

## Query syntax

YouTrack's query language is the same as in its own UI:

```
project: BEE state: Open priority: Critical assignee: me
```

Bee Flow forwards the query string as-is.

## Use cases

- "Find all `Critical` issues open in the BEE project, assigned to me."
- "Add a comment to issue BEE-123 summarising this conversation."
- (Automation) When a chat message starts with `/bug`, open a YouTrack issue.

## Permissions

The token's permissions decide what each tool can do. A token without the Create Issue permission fails on the create and update tools, so pick the right permissions when generating it.

## Common errors

| Error | Cause | Fix |
|-------|-------|-----|
| `401 Unauthorized` | Token expired or revoked | Create a new token and save it again. |
| `404` on a project | Wrong project name | Use the project short name (for example `BEE`) from `youtrack_list_projects`. |
| `403 Forbidden` on create | Token lacks the Create Issue permission | Create a token for an account that has it. |
