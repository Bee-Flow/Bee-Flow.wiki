# Integrations

Bee Flow ships connectors for about 40 external services and built-in capabilities. Each integration exposes one or more **tools** to the agent — a tool is a typed function call the model can issue. All built-in integrations (Nextcloud, Google, Microsoft 365 and the rest of this catalog) are available on every licence, Free and above.

This page is the catalog. Click into each integration for tool lists, OAuth scopes, setup and troubleshooting.

Users connect their own accounts and API keys under **Settings → Connections**. That page also holds **Named connections**: several credentials per integration, which a user can lend to a teammate or to the whole organisation.

## Catalog

### Nextcloud (14)

Available via the [Nextcloud connector](Nextcloud-connector). Each integration maps to a set of `nextcloud_*` tools in the server.

| Integration | What it does |
|-------------|--------------|
| [Files & WebDAV](Nextcloud-Files-and-WebDAV) | List, search, read, upload, share, version and tag files; build Office documents |
| [Mail](Nextcloud-Mail) | Search, read and send mail via Nextcloud Mail |
| [Calendar](Nextcloud-Calendar) | List, search, create, update, delete events |
| [Contacts](Nextcloud-Contacts) | Search, read, create, update, delete contacts |
| [Deck](Nextcloud-Deck) | Boards, stacks, cards, labels, comments |
| [Talk](Nextcloud-Talk) | Rooms, messages, reactions, polls, recordings |
| [Notes](Nextcloud-Notes) | Plain-text / Markdown notes |
| [Tasks](Nextcloud-Tasks) | VTODO via CalDAV |
| [Activity](Nextcloud-Activity) | Read-only feed of recent file changes |
| [Notifications](Nextcloud-Notifications) | List & dismiss notifications |
| [User Status](Nextcloud-User-Status) | Get / set availability + custom message |
| [Tables](Nextcloud-Tables) | Tables, columns and rows; link a table as a datatable |
| Forms | Forms, questions and submissions (see [Files & WebDAV](Nextcloud-Files-and-WebDAV#nextcloud-teams-and-forms)) |
| Teams | Teams and their members (see [Files & WebDAV](Nextcloud-Files-and-WebDAV#nextcloud-teams-and-forms)) |

### Productivity suites

| Integration | What it does |
|-------------|--------------|
| [Google Workspace](Google-Workspace) | Gmail, Calendar, Drive, Docs, Sheets, Slides, Keep, Contacts, Groups, Meet |
| [Microsoft 365](Microsoft-365) | Outlook (RW + RO), MS Calendar, MS Contacts, OneDrive, Teams meetings |
| [Spreadsheet files as datatables](Spreadsheet-files-as-datatables) | Link an Excel, CSV or Google Sheet in Drive, OneDrive or Nextcloud as a live datatable |

### DevOps / collab

| Integration | What it does |
|-------------|--------------|
| [GitHub](GitHub) | Repositories, branches, files |
| [YouTrack](YouTrack) | Issue search, create, update, comment |
| [SignRequest](SignRequest) | E-signatures |
| [Fireflies](Fireflies) | Meeting transcripts |
| [Gamma](Gamma) | AI-generated presentations and documents |

### Business systems

| Integration | What it does |
|-------------|--------------|
| [vPlan](vPlan) | Read planning, capacity, resources, orders & time tracking (read-only) |
| [Firebird database](Firebird-database) | Read a Firebird database such as Syntess Atrium with SELECT queries (read-only) |
| [AFAS Profit](#afas-profit-nmbrs-scaleway-billing-and-withings) | Query AFAS Profit connectors (read-only) |
| [NMBRS](#afas-profit-nmbrs-scaleway-billing-and-withings) | Read NMBRS payroll and HR data (read-only) |
| [Scaleway Billing](#afas-profit-nmbrs-scaleway-billing-and-withings) | Fetch Scaleway invoices as PDF (read-only) |

### Health and social

| Integration | What it does |
|-------------|--------------|
| [Withings](#afas-profit-nmbrs-scaleway-billing-and-withings) | Read weight, blood pressure, sleep and activity from Withings Health Mate |
| [LinkedIn](LinkedIn) | Draft and publish a post on your profile, after your approval |

### Search & content

| Integration | What it does |
|-------------|--------------|
| [Web search](Web-search) | Serper-based (self-hosted or cloud-only) or Azure Bing |
| [Maps](Maps) | Google Maps places and directions |

### AI modules (built-in, no external auth)

| Integration | What it does |
|-------------|--------------|
| [AI modules](AI-modules) | Agent Search, image generation, video generation, music, text-to-speech, sound effects, transcription, Browse Web |

### MCP servers

| Integration | What it does |
|-------------|--------------|
| [MCP library](MCP-library) | Add tools from Model Context Protocol servers (Enterprise) |

## AFAS Profit, NMBRS, Scaleway Billing and Withings

These four have no page of their own. All are bring-your-own: each user connects their own account under **Settings → Connections**, and the credentials cannot be lent.

| Integration | Setup | Tools |
|-------------|-------|-------|
| AFAS Profit | In AFAS Profit create an App connector with only the GetConnectors the AI may read, add a user token, then enter your member number, the environment (Production, Test or Accept) and the token. | `afas_list_connectors`, `afas_describe_connector`, `afas_query` |
| NMBRS | Choose the REST API (Bearer token) or the SOAP API (login email plus API token), then enter the subdomain, environment (Production or Sandbox) and token. | `nmbrs_list_companies`, `nmbrs_list_employees`, `nmbrs_get_employee`, `nmbrs_list_employee_contracts`, `nmbrs_list_employee_salaries`, `nmbrs_list_employee_wage_components`, `nmbrs_list_payslips`, `nmbrs_list_debtors` |
| Scaleway Billing | In the Scaleway console create an IAM application with the `BillingReadOnly` permission set, create an API key, and enter the secret key (the Organization ID is optional). | `scaleway_list_invoices`, `scaleway_download_invoice` |
| Withings | An administrator enters the Withings client ID and secret under **Admin → Integrations → Withings Configuration** (callback URL must be HTTPS). Users then connect their Health Mate account. | `withings_get_measures`, `withings_get_sleep_summary`, `withings_get_activity` |

AFAS Profit, NMBRS and Scaleway Billing only read. Health data is special-category personal data, which is why Withings is a separate group in the connections list.

## Three-layer access control

Integrations are gated at three layers, in order:

```
1. User-level    — has the user connected the OAuth, or supplied an API key?
2. Org-level     — is the integration enabled in the org's enabledIntegrations list?
3. Group-level   — has any of the user's groups disabled it?
```

The rule for level 3 is **enable wins** — a user gets access if **at least one** of their groups still allows it. If every group the user belongs to disables an integration, the integration is denied for that user.

## Auto-enabled apps

These integrations are implicitly available to every user unless explicitly disabled at the org or group level (no opt-in needed):

```
agent-search, browser-fetch, workspace, image-gen, music-gen, video-gen,
elevenlabs, google-maps, linkedin, github, google-contacts, google-keep,
google-groups, outlook, outlook-readonly, ms-calendar, onedrive, ms-contacts,
nextcloud, nextcloud-calendar, nextcloud-contacts, nextcloud-deck,
nextcloud-mail, nextcloud-notifications, nextcloud-talk, nextcloud-tasks,
nextcloud-notes, nextcloud-activity, nextcloud-tables, nextcloud-forms,
nextcloud-teams, nextcloud-status
```

Some of these still require user OAuth (e.g. Google) or an API key — they're "auto-enabled" in the sense that the org/group filter doesn't block them; the per-user authorisation gate is separate.

## How to connect a tool to an agent

Three ways:

1. **All tools** (default for new agents) — agent sees every tool the user has access to.
2. **Per-agent allow-list** — in the agent designer, pick exactly the tools this agent can call.
3. **Per-tool denylist** — block specific tools at the agent level. Useful when you want a customer-support agent that *can't* read Files but *can* read Mail.

## How org admins control access

Under **Settings → Organisation → Integrations**, an admin can:

- Toggle integrations on/off org-wide
- Override per-group (disable specific tools for specific groups)
- Lock per-user override settings (so users can't re-enable disabled tools)

[Read more →](Nextcloud-integrations)
