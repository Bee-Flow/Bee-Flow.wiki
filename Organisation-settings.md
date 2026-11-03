# Organisation settings

Path: **Settings → Organisation** (URL `/app/settings/organisation`). It is visible to organisation admins; a user with only the Compliance permission (for example a Data Protection Officer) sees just **Compliance**.

The sidebar groups its entries like this:

| Group | Entries |
|-------|---------|
| Organisation and plan | Organisation Info, License & Usage, Usage & Monitoring |
| People and access | Users & Groups, Sign-in Method, Academy |
| Privacy and security | Privacy Shield, Encryption, Compliance |
| AI and data | AI & Collaboration, Answer Reuse, Meeting Templates |
| Integrations | Integrations, MCP Library, MCP Access, GitHub Sync, Nextcloud Sync, Azure Configuration |

Some entries appear only when they apply: License & Usage on Bee Flow Cloud, Nextcloud Sync for Nextcloud-bound organisations, GitHub Sync once GitHub is connected under Settings → Connections, Azure Configuration on self-hosted installs, Meeting Templates when the organisation's plan includes meeting notes.

## Organisation Info

Two cards share one **Save changes** bar:

| Card | Fields |
|------|--------|
| **Branding** (logo, name, public-facing details) | Logo (PNG or SVG, max 500x200 px), Company Name, tagline, Description, Email, Phone, Website. |
| **Legal & Invoicing** | Billing address (street, line 2, postal code, city, country), Chamber of Commerce (KVK) number, VAT Number. |

For an organisation provisioned through Nextcloud, the card states that accounts and authentication are managed by Nextcloud and shows the instance and sync state.

Theme, wallpaper and icon packs are a platform setting: **Admin → Appearance** (tabs **Look** and **Icons**), available from Starter.

## License & Usage

Path: **License & Usage**. On Bee Flow Cloud this is the organisation's subscription page: current plan, usage for the billing period, plan change and invoices.

On a self-hosted install licensing is install-wide and lives in **Admin → Server licence** (platform admin): paste the licence key under **Apply server-wide licence**; the page shows issuer and expiry, and **Replace licence** or **Deactivate**. Every organisation on the server then runs at that licence's tier. See [Licensing](Applying-a-licence-key).

## Usage & Monitoring

The usage overview for the organisation (AI consumption by user, agent and model, with date ranges and filters). Platform admins get the fuller **Admin → Monitoring** console. Advanced monitoring is available from Pro.

## Sign-in Method

| Option | Meaning |
|--------|---------|
| Username & Password | Users sign in with a username and password. |
| Sign in with Google | Users sign in with their Google account. |
| Sign in with Microsoft | Users sign in with their Microsoft account. |

The choice is made once and then locked: each user's data is protected with a key tied to how they sign in, so switching later would make existing conversations unreadable. Single sign-on options are available from Starter.

**Allowed Domains** lists the e-mail domains that may join the organisation through SSO; users with a matching domain are linked to it automatically. The panel is hidden for Nextcloud-bound organisations, whose sign-in is handled by Nextcloud.

### Single sign-on

Single sign-on (Google, Microsoft, SAML) is available from Starter. Platform admins configure the providers in **Admin → Security → SSO**: one tab each for Nextcloud, Google and Microsoft, with client ID and secret, the redirect URL to register at the provider, and a test button.

To make single sign-on the only way in, set `ALLOW_PASSWORD_LOGIN=false` on the server. Password login is then refused for everyone except the platform admin account, which stays as the way back in if SSO breaks. The default is `true`.

## Privacy Shield

The organisation's Privacy Shield editor, with a path through five steps (see [Privacy Shield](Privacy-shield)):

| Step | What you set |
|------|--------------|
| **Overview** | How the organisation stands now: what is on, and what to fix. |
| **What we look for** | Which kinds of personal data are detected. |
| **Your own data** | Organisation-specific data types and terms. |
| **When we find something** | What happens to a message with personal data. |
| **Leaving your org** | The last check before a message goes to an AI outside the organisation, EU-only AI, and web search protection. |

A **What happened** tab shows the Shield's activity. Detecting and blocking personal data is available on every licence. Tokenising (placeholders), your own data types, Web Search Guard and privacy steps in automations are available from Pro.

## Encryption

**Encryption level**: **Off** (no content encryption), **Managed** (encrypted at rest; administrators can reset a password without the user losing data) or **Zero-knowledge** (encrypted with each user's own secret; nobody can recover data if the user loses password and recovery key). Managed keys are available from Pro, zero-knowledge on Enterprise.

## Compliance

The Compliance Center for this organisation; see [Audit & compliance](Audit-and-compliance). Available on Enterprise.

## AI & Collaboration

| Card | What it does |
|------|--------------|
| **Conversation memory** | **Keep the full conversation** (recommended) or **Summarise older messages**. With summarising on, a **Safety limit** sets the share of the model's context window at which older messages are folded (default 75%, between 25% and 95%). |
| **Memory** | See below. |
| **AI that joins by itself** | Projects only. Whether the AI may take part in team chats and comment threads on its own, how readily, and limits (quiet time after an answer, answers per chat per hour, answers per project per day). |
| **Edit together in real time** | Projects only. Whether project members can edit the same notebook or page at once. |

### Memory

| Field | Notes |
|-------|-------|
| Memory enabled for this organisation | Master switch, on by default. When off, nobody in the organisation gets memories read into chats or automations and nothing new is saved. It beats each person's own memory switch. |
| Allow members to opt in to sensitive topics | Off by default. When on, members may choose in their own settings to let memory keep things such as health or beliefs. Turning it off asks for confirmation and deletes the sensitive memories. |
| Memories per person | Default 1000, between 50 and 10000. When someone reaches it, the least useful memories are retired first. |

The card shows how many active memories exist and for how many people (counts only). **Delete all memories in this organisation** (danger zone) removes every memory of every member after you type the confirmation word; it cannot be undone. Memory retention is part of the compliance settings.

## Answer Reuse

Whether automation steps reuse earlier answers between runs: **Ask every run** (recommended) or **Keep answers for a short while**. When on, choose what may be kept (answers from connected apps, from web service calls, from AI steps) and for how long (minutes). The card shows what is stored now and can delete it.

## Meeting Templates

Organisation and group summary templates, plus the organisation-level Google Meet and Microsoft Teams meeting-notes settings. Meeting notes are available from Pro.

## Integrations

Two tabs:

- **Access**: give an integration to the whole organisation or to a specific group ([Beta features and access](Beta-features#grants)).
- **Settings**: configure the integrations themselves: Nextcloud ([Nextcloud integrations](Nextcloud-integrations)), n8n and Google Maps keys where enabled.

All built-in integrations are available on every licence.

## MCP Library and MCP Access

**MCP Library** lists the organisation's remote MCP servers and who uses the server-wide ones. The MCP server marketplace is an Enterprise feature.

**MCP Access** holds the organisation-wide rules every MCP request passes: **Allow MCP access**, **Allowed networks** (CIDR ranges; empty allows any address), **Who may use MCP** (everyone, specific roles, specific members) and **Refuse legacy tokens**. Named tokens are created by members under their own Settings → Security.

## GitHub Sync and Nextcloud Sync

**GitHub Sync** version-controls your AI agent configurations in a GitHub repository (connect GitHub under Settings → Connections first). **Nextcloud Sync** shows the user and group sync with Nextcloud, the pairing of a further Nextcloud and the meeting-notes panel; see [Users & groups](Users-and-groups#nextcloud-sync).

## Voice

Voice chat (push-to-talk and voice call) is available from Starter. The speech providers are connected by a platform admin with API keys under **Admin → AI Config → API Keys** (for example Mistral for Voxtral, ElevenLabs).
