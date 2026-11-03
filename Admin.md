# Admin

Administration is spread over two places in the SPA:

![The admin monitoring dashboard](images/monitoring.png)

- **Settings → Organisation** (`/app/settings/organisation`): what an organisation admin manages for their own organisation. This section is the reference for those panels.
- **Admin** (`/app/admin`): the admin console, with tabs for AI Config, Security, Integrations, Access, Monitoring, Compliance, Server licence, Modules, Appearance, Languages and more. Which tabs you see depends on your role and permissions.

## Who is an admin

| Level | What they can do |
|-------|------------------|
| **Organisation admin** (role `org_admin`) | Manage their organisation: users, groups and roles, Privacy Shield, encryption, memory, integrations, MCP access, Nextcloud sync, compliance. |
| **Platform admin** (self-hosted: the operator account of the installation) | Everything above in every organisation, plus the install-wide tabs of the admin console: AI Config, SSO, email domains, connector health, Server licence, Modules, Languages, Appearance. |

The organisation roles are Organisation Admin, Data Protection Officer, ISMS Internal Auditor, Agent Admin, Agent Editor and Member; see [Users & groups](Users-and-groups). The first user of a new organisation starts as its organisation admin.

## Pages

| Page | What it covers |
|------|----------------|
| [Users & groups](Users-and-groups) | Members, invitations, groups, roles, sign-in method, signup settings. |
| [Nextcloud integrations](Nextcloud-integrations) | Org-level toggles for the Nextcloud tools plus per-group exceptions ("enable wins"). |
| [Organisation settings](Organisation-settings) | Organisation info, licence, Privacy Shield, encryption, memory, integrations, appearance. |
| [Beta features](Beta-features) | Access & Permissions: which features, beta features and integrations members and groups get. |
| [Audit & compliance](Audit-and-compliance) | The Compliance Center, access log and evidence chain. |
| [Chat signals](Chat-signals) | Optional counts that show whether the Privacy Shield works in chat (off by default). |
| [Limits & Self-host](Limits-and-Self-host) | Tool-call cap per chat turn, knowledge-base provider, CPU reranker. |
| [Local models](Local-models-self-hosted-LLMs) | Connect Ollama, vLLM, llama.cpp and other self-hosted runtimes. |
| [Scaleway models](Scaleway-models-EU-serverless) | EU serverless open-weight models through Scaleway Generative APIs. |

## Quick reference

| Task | Where |
|------|-------|
| Invite a user | [Users & groups](Users-and-groups) |
| Disable Mail integration for the Sales group | [NC integrations](Nextcloud-integrations) |
| Apply a licence key | **Admin → Server licence** (self-hosted), see [Organisation settings](Organisation-settings#license--usage) |
| Give a feature or integration to a group | [Beta features](Beta-features#grants) |
| Export the sign-in and access log | [Audit & compliance](Audit-and-compliance#authentication-events-isoiec-27001-a815-a516) |
| Set up Google or Microsoft sign-in | [Organisation settings](Organisation-settings#single-sign-on) (Starter and up) |
| Connect a local model runtime | [Local models](Local-models-self-hosted-LLMs) |

## Admin audit trail

Changes to users, roles, groups, invitations and organisations, and every sign-in and refused sign-in, are written to the access audit log (`access_audit_log`). Read it under **Compliance → Access log**; see [Audit & compliance](Audit-and-compliance).
