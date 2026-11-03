# Studio

Studio is where you **build** the things your organisation then uses: agents, skills,
knowledge bases, automations, tables, apps, webpages, forms, documents and the Solutions that
bundle them — plus the log of everything they did.

URL inside Bee Flow: `/app/studio`, and every section has its own address underneath it
(`/app/studio/<section>`).

## Studio navigation

Studio's navigation is a **rail** that replaces the app sidebar while you are on
`/app/studio*`. It opens with a **Start** row (everything you build, in one place), then
the rows are grouped under four headings, in this order, and each
section declares which group it belongs to:

```
Studio
├── Start            everything you build, in one place
├── Build            what you build, wire together and ship
│   ├── Automations
│   ├── Datatables
│   ├── Webpages
│   ├── Documents
│   ├── Apps
│   └── Forms
├── AI               what the assistant knows and can do
│   ├── Agents
│   ├── Skills
│   ├── Knowledge
│   └── Meeting Notes
├── Bundle           how the pieces ship together
│   ├── Playbooks
│   ├── Solutions
│   └── Runs & log
└── Modules          installed add-ons
    └── (whatever is installed)

Approvals            its own row under the groups, not inside one
```

**Modules is the fourth group and the fallback.** An installed add-on can inject its own
Studio section at runtime; anything that does not name a group lands here, so a module
can never quietly fall out of the navigation while staying routable. A module *may*
declare `build`, `ai` or `bundle` to file itself under a first-party heading instead.

**Approvals** is deliberately not one of the grouped rows. It is a member act rather
than a building block, and the rail carries it as a separate row beneath the groups —
with a badge only while something is actually waiting, so an empty queue says nothing
rather than "0".

## What's in Studio

Fourteen sections, in rail order. A few share a docs page with a neighbour or
have none of their own yet; those link to the closest page.

| Page | What it covers |
|------|----------------|
| [Automations](Automations) | Multi-step automations that run for you — on a schedule, on an event, or when someone asks. |
| [Datatables](Datatables) | Rows your automations keep between runs — shared, typed, and with a "Used by" list. |
| [Webpages](Webpages) | Describe a page in chat, refine it, choose who may see it, publish. |
| [Documents](Documents) | Quotes, invoices, letters and presentations, editable by hand and downloadable as PDF. |
| [App Studio](App-Studio) | Full-stack AI app builder — the AI designs the data model, seeds data, wires components and roles; publish to your org or groups. |
| [Forms](Forms) | Every form published in the organisation: is it live, is anything coming in, which automation is behind it. |
| [Agents](Agent-designer) | Create and manage your agents — name, model, prompt, tools, knowledge, sharing. The [wizard](Agent-wizard) is the guided way in. |
| [Skills](Skills) | Reusable agent skills — drop into any agent for instant capability. |
| [Knowledge](Knowledge-bases-Studio) | Knowledge bases your AI can search: add sources, attach them to agents and chats. |
| [Meeting Notes](Voice-profiles-automatic-speaker-recognition) | Transcripts, speakers and actions. |
| **Playbooks** | Watch the AI build a table, an automation and an app, one phase at a time. |
| [Solutions](Solutions) | Bundle automations, apps and webpages into one installable Blueprint. |
| [Runs & log](Runs-and-log) | Every time an automation fired, and what happened. |
| [Approvals](Approvals) | Requests waiting on a person, and every past decision. Its own row beneath the groups. |

Automations answer to `/app/studio/automations`; the older `/app/studio/ai-tasks` address
still resolves there, and the legacy standalone page at `/app/automations` still opens the
same builder.

### Nearby, but not Studio sections

One page is often thought of as Studio and is not — it has its own top-level
address:

- [Templates](Templates) — your own Word (`.docx`) templates with `{{parameter}}`
  placeholders that the AI fills in, at `/app/templates`. Not agent templates: there is no
  agent recipe gallery in the product.

## What a row looks like when you cannot use it

Three mechanisms decide whether you see a section: the client-side gate on the row, the
middleware on the server route, and your organisation role. The rule between them:

- **A permission gate hides the row.** Someone who may not manage agents should not be
  shown a door that leads nowhere.
- **A licence or capability gate shows the row disabled, with a one-line hint** — either
  *"Not switched on for your organisation — ask an admin"* or *"Available on a higher
  plan"*. An organisation on a lower licence should learn that App Studio exists rather than never
  hear of it.
- **The server stays the authority either way.** The rail's own numbers come from one
  aggregate endpoint that simply *omits* a count you are not entitled to see — it never
  refuses as a whole, because a refusal would itself be an answer about your plan.

Studio also lands on the first section that is **not** locked, so a locked row is a
signpost rather than a door you keep walking into.

## Permissions

There is no separate "Studio policy" screen. What governs Studio is the combination of:

- **Your licence tier**, per feature. Automations, Datatables, Forms, Runs & log,
  Knowledge and Webpages (for personal use) are in Free and up; Skills and Documents start at
  Starter; sharing automations, datatables and webpages, Approvals and Meeting Notes start at
  Pro; App Studio, Playbooks and Solutions are Enterprise. See
  [Licensing → Tiers](Tiers).
- **Your organisation role** and the permissions on it — for example `manage_agents`,
  `manage_skills`, `manage_knowledge`, `use_automations`, `manage_automations`,
  `use_datatables`, `use_webpages`, `use_approvals`, `use_meeting_notes`, `manage_apps`. Roles are configured under **Admin → Users and groups**.
- **Per-object sharing**, which each section owns: a datatable's read/write axes, a
  webpage's audience, an agent's publish state.

## Marketplaces

**Modules → Marketplace** (`/app/admin/modules`, super-admin only) installs add-ons. The
[MCP library](MCP-library) is the separate catalogue of tool servers
for agents. An installed module
may bring its own Studio section, which lands in the **Modules** group of the rail.

Inside Studio, **Solutions → Catalogue** lists the Blueprints you can install into this
organisation; installing one creates a copy you can edit freely.

The **Agents** row in the app sidebar is your organisation's own agent gallery — the
agents people here published — not a public marketplace.

## Where to next

- [Studio → Knowledge bases](Knowledge-bases-Studio) — connecting sources to agents.
- [Features → Automations](Automations) — scheduled and event-driven
  automations.
- [Licensing → Tiers](Tiers) — which sections your plan unlocks.
