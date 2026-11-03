# Agent designer

The Agent Studio is where you build and edit agents. URL: `/app/agent-designer` (or `/app/agent-designer/<agentId>` to open one agent). You need the permission to manage agents; without it the page shows no editor.

For a guided start from a plain-language description, use the [Agent Wizard](Agent-wizard).

## The overview

The studio opens on a card grid titled **Agents** (**System Agents** in the system-agent view). Each card shows the agent's name, category, version, who can see it and what it is connected to (knowledge bases, skills, tools, apps, automations, schedules, conversations).

- **Search** by name, purpose or category, and filter by category (**All**, a category, or **No category**).
- **New agent** starts a new agent: **Create with AI** (the wizard) or **Create empty agent**.
- Open a card to edit that agent.

## The editor

The header holds **Back to Agents**, the save state (**Saving…**, **Saved**, or **Saved · v{version}**), **Save**, and **Publish** (**Publish new version** once the agent is live). Under it, the **hero** holds the avatar, the name, a role description (up to 300 characters, shown in the agent picker), the category, and chips for the model tier and the language it answers in. Four tabs sit below the hero: **Role**, **Can use**, **Test** and **Used by**.

An agent editor who does not own an unpublished agent sees it **Read-only**. If another person or tab saved the agent in the meantime, a conflict dialog offers **Load latest** (discard your unsaved changes) or **Keep mine** (overwrite).

### Role

The Role tab describes the agent in fields that are written into its instructions:

| Field | Notes |
|-------|-------|
| Who it is | Role and expertise: who the agent stands in for and whom it answers. |
| How it talks | Tone chips (for example **Friendly**, **Businesslike**, **Short**, **Dutch, unless asked otherwise**, **Amounts in €**) plus free text. Up to 12 tone words. |
| Does | Lines saying what the agent should do. It does not grant access: that is **Can use**. Up to 20 lines. |
| Never does | Lines the model is told to follow. They do not block anything technically: what an agent cannot do is what it was never given under **Can use**. |
| If it doesn't know | **Say honestly that it does not know**, **Search the web** (needs the web-search app switched on under **Can use**), or **Hand it to a person** (starts an automation you pick, whose trigger is an agent call). |

Prefer one text? **Open as free instruction** turns the agent into a single free instruction that is what it runs; the fields stay behind as a description until you use **Read the instruction back into fields**.

Next to the fields, a row of buttons sets the **model tier** (the model selector), **Browse apps** (which integrations are on), **Upload files**, **Skills**, **Schedules** (scheduled runs as this agent; shown once the agent is saved) and **Advanced settings**.

### Can use

Everything the agent may draw on:

| Card | What it holds |
|------|---------------|
| Knowledge | Linked knowledge bases and data tables (a data table is read only, either all rows or only the asker's own rows, with the columns you pick; a run uses the first 25). **Include source references** cites sources. |
| Skills | The skills attached to the agent (see [Skills](Skills)). |
| Tools | The apps switched on and, per app, which actions are allowed. For each app you choose whose connection it uses (**As: the person asking**, **As: you**, **As: Bee Flow**) and whether use is **Direct** or **Confirm first**. An app that can send always asks a person to confirm first. **Automations as a tool** lists automations the agent may call (only automations whose trigger is an agent call, linked to this agent). |

### Test

A test set of questions the agent should keep answering well. Turn a chat answer into a test with **This conversation as a test**; each test can require things the answer must get across, things it must never say, and tools it should use. Run the set to see which questions pass; earlier runs are kept under **Earlier runs**. You need edit access to see and run tests, and the agent must be saved.

### Used by

Lists what uses the agent (for example automations, apps, scheduled runs and support inboxes). Deleting an agent that is still in use shows this list first and asks for confirmation (**Delete anyway**).

## Advanced settings

The gear button opens a side drawer with collapsible sections:

| Section | Contents |
|---------|----------|
| Behavior | **Memory** (the agent saves memories to its own private bucket, not your general memory; **Also read from your general memory** lets it read your general facts), **Allow copying**, **Disable integrations & web search** (blocks all integration tools and web search for this agent), **Web embed**. |
| Embed & bubble | The public URL and iframe snippet, bubble colour, position and icon. Turning embed on asks for confirmation: anyone with the URL can chat with the agent without an account and the agent runs with its full configuration. |
| Version History | Earlier versions of the agent, with restore. |
| Compliance | The agent's entry in the Compliance Center (Enterprise). |

## Publishing and sharing

The **Publish** menu (**Publish to…**) has **Personal** (only you), **Entire Organisation**, or **Or specific groups**. **Update** applies a change to an already published agent. Each publish creates a new version.

## Duplicate and delete

The agent list in the legacy form at `/app/agent-designer-advanced` has a **Duplicate** action that copies an agent so you can start from a working one. There is no agent template gallery; the agent gallery in the product lists your own organisation's agents.

## Related pages

- [Agent wizard](Agent-wizard): create an agent by describing it.
- [Skills](Skills): reusable methods you attach to an agent.
- [Features → Chat & agents](Chat-and-agents): how the runtime uses these settings.
