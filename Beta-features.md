# Beta features and access

Path: **Admin → Access** (Access & Permissions). Organisation admins manage their own organisation; platform admins get an organisation picker and can manage any organisation.

The page decides which capabilities the people in an organisation actually get. It has two sections: **Grants** and **Ceiling**.

## Ceiling

The ceiling is what the licence or plan allows the organisation at all:

- On Bee Flow Cloud it is the organisation's **Subscription plan**.
- On a self-hosted install it is the **Server licence** plus the global feature switches.

Platform admins can edit the ceiling. For organisation admins it is read-only; it shows what the organisation can use. Anything outside the ceiling appears locked in Grants.

## Grants

Grants are additive: a checked capability is **granted**, there is no per-group "disable". A person has a capability if it is granted to **All members**, or to any group they belong to, and it is inside the ceiling. A group therefore inherits everything granted to All members.

Pick a scope on the left (**All members**, or a group; groups are searchable), then tick capabilities on the right. Changes save by themselves (**Saved**). Capabilities are listed in three categories:

| Category | Contents |
|----------|----------|
| **Features** | Core product capabilities. |
| **Beta features** | Capabilities that are opt-in per organisation (below). |
| **Integrations** | Built-in integrations and MCP servers installed for the organisation. Organisation admins reach these on **Settings → Organisation → Integrations → Access** instead. |

Create groups first under [Users & groups](Users-and-groups#groups-tab).

## Beta features

Current registry of beta and early-access capabilities (names as shown in the panel):

| Name | What it enables |
|------|-----------------|
| Meeting Notes | Audio transcription, meeting summaries and action items. Granted to groups, not automatically to everyone. |
| Advanced Analytics | Extended analytics dashboards and reporting. |
| Custom Themes | Organisation-level branding and themes. |
| Skills | Reusable instruction packs for consistent AI task execution. |
| Flow Model Tier | Multi-stage orchestration chat tier that bootstraps chat-local skills. Needs Skills. |
| Voice Chat (Beta) | Realtime voice conversation with direct chat or agents (Mistral Voxtral). Needs a Mistral API key. |
| Swarm Agents | Multi-agent swarms such as Deep Research. |
| Webpages | AI-built web apps with a per-page database, preview and publishing. |
| Automations | The conversational automation builder. |
| Agent schedules | Recurring tasks that run through a specific agent. |
| Customer Support Inbox (Beta) | Support mailboxes turned into tickets with an AI-drafted reply. |
| MCP Server Marketplace | Browse, install and manage MCP servers. |
| App Studio | Internal apps built from a description. |
| Learning Center | Courses with an AI coach, badges and certificates. |
| Academy Custom Courses (Beta) | Organisation-authored Academy courses. |
| Compliance Hub | The [Compliance Center](Audit-and-compliance). |
| AI Integration Builder | Build custom organisation-scoped integrations (REST or remote MCP) with an AI builder. |

Which licence includes a capability is set by your tier; see the plans at [beeflow.nl](https://beeflow.nl). Installed modules can add further entries.

On Bee Flow Cloud the plan decides which betas an organisation may use, and the per-organisation allow-list cannot be edited by hand (the panel is read-only there). On a self-hosted install a platform admin sets the allow-list per organisation; organisation admins then switch items on within it.

## Stability

- **Stable** features do not break across minor server versions.
- **Beta** features may change between minor versions; read the release notes.

## Reporting issues

When a beta feature misbehaves, reproduce it, capture the server log (`docker logs beeflow-server`) and file an issue at [github.com/Bee-Flow/Bee-Flow/issues](https://github.com/Bee-Flow/Bee-Flow/issues) with the feature name in the title.
