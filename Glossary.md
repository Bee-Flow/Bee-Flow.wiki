# Glossary

| Term | Meaning |
|------|---------|
| **Action item** | A discrete task extracted from a conversation / transcript. |
| **Agent** | A configured AI persona with a name, system prompt, model, tool selection, KB list, and visibility. |
| **App Studio** | The full-stack AI app builder in Studio: tables, screens and actions. Enterprise. |
| **AppAPI** | Nextcloud's app system for ExApps. Handles install, lifecycle, signed proxy. |
| **Audit log** | The persistent record of guardrail events and admin actions, stored in Postgres and queryable in **Admin → Audit**. Export is an Enterprise feature. |
| **Automation** | A trigger-driven workflow that runs steps (AI / tool / code / approval / condition / loop). Also called a routine; the builder is free, sharing is a Pro feature. |
| **Backstop** | The 6-hourly cron that re-syncs NC users / groups in case webhook events were missed. |
| **bge-m3** | The default multilingual embedding model used by Knowledge Bases. 1024-dim. |
| **Blueprint** | A packaged Solution that can be installed into another project or instance. Enterprise. |
| **Bootstrap** | The first-install flow on the connector that provisions a tenant key against the Bee Flow service. |
| **BSN** | Burgerservicenummer — the Dutch national ID number. Built-in PII category. |
| **Citation** | A reference to a KB source in a model's reply, rendered either inline or as a card. |
| **Compliance Center** | The admin area with checks for GDPR, the AI Act, ISO 27001, NIS2, CRA, the Data Act, PLD, EAA, DORA, Machinery and custom frameworks. Enterprise. |
| **Component** | An AI-built sandboxed UI fragment that an agent can emit instead of plain Markdown. |
| **Connector** | The Bee Flow Nextcloud ExApp (`nextcloud-connector/`). Container at `ghcr.io/bee-flow/connector`, AGPL-3.0-or-later. |
| **Conversation** | A chat thread between a user and an agent, persisted in Postgres. |
| **Data table** | A table of rows an automation, form or web page reads and writes. Can serve as a knowledge source (Starter) and carry retention windows (Pro). |
| **DSR** | Data Subject Request — GDPR term for a user requesting access, portability, or erasure of their data. |
| **Embedding** | A high-dimensional vector representation of text used for similarity search. |
| **ExApp** | Nextcloud "External App" — a Docker container that integrates with NC via AppAPI. |
| **Fair-code** | Source-available licensing that permits self-hosting + modification but restricts third-party SaaS resale. SUL is fair-code. |
| **Guard service** | The optional CPU sidecar (`guard-service/`) that detects PII with a GLiNER model for the Privacy Shield. |
| **Guardrail** | A check the server performs on prompts and tool results: PII, custom terms, unicode-smuggling and DLP rules. |
| **HaRP** | Nextcloud's "Hostname/Reverse Proxy" deployment daemon for ExApps. |
| **Hive** | The former name of the frontend. It is now `agent-hub/`, a React + Vite SPA (the Agent Hub). |
| **HMAC** | Keyed hash used to sign requests between connector and Bee Flow service (SHA-256). |
| **Hub module** | An installable extension (`.bfmod`) signed and distributed through the module hub; built with `hub-module-sdk/`. |
| **Integration** | A connector to an external service (Gmail, Outlook, GitHub, …). Each exposes one or more tools. |
| **JWT** | JSON Web Token. Used for sessions, NC handshakes, and licence keys. |
| **Knowledge Base (KB)** | A document collection the agent can search. Built from files, text and web pages; stored in Postgres with pgvector embeddings. |
| **Learning Center** | Built-in lessons and videos on using Bee Flow. Free. Custom courses (Academy) are Enterprise. |
| **Licence key** | A signed JWT (RS256) that unlocks a paid licence. Verified against the licence public key. See [Licensing](Licensing). |
| **Licence tiers** | The four licences: **Free**, **Starter**, **Pro** and **Enterprise**. Every higher licence has the features of the ones before it. See [Tiers](Tiers). |
| **MCP** | Model Context Protocol. Bee Flow talks to MCP servers itself (`server/core/mcpManager.js`) and can expose its own MCP endpoints. |
| **Memory** | Per-user (or per-agent) facts the **Memory Extractor** system agent populates over time. |
| **NC** | Nextcloud. |
| **Notebook** | A per-user research workspace with its own sources. Starter and up. |
| **OCS** | Open Collaboration Services — Nextcloud's REST API style for non-DAV endpoints. |
| **Org / Organisation / Tenant** | A self-contained Bee Flow workspace. Has users, groups, agents, settings and a licence. |
| **PGVector** | Postgres extension providing native vector similarity search. Used for KBs in default deploys. |
| **PII** | Personally Identifiable Information — what the Privacy Shield detects + redacts. |
| **Playbook** | A phased AI build recipe for apps and tables. Enterprise. |
| **Privacy Shield** | The in-tenant PII filter that detects and blocks (Free), or tokenises (Pro), sensitive content before it reaches the model. |
| **Project** | A team workspace with tasks, team chat and members. Pro and up. |
| **Reranker** | A cross-encoder that re-orders top-K KB search results for better quality. Optional. |
| **RRF** | Reciprocal Rank Fusion — combines vector + BM25 search results into a single ranked list. |
| **RustFS** | The S3-compatible object store in the self-host stack, used for files. |
| **Skill** | A reusable bundle (prompt extension + tools + KB) attachable to any agent. Starter and up. |
| **Solution** | The builder's view of a project: the automations, apps and web pages that work together, packaged as a Blueprint. Enterprise. |
| **SSE** | Server-Sent Events. The streaming protocol for chat replies. |
| **SUL** | Sustainable Use Licence — Bee Flow's fair-code licence for the server + frontend. |
| **System agent** | One of 10 built-in agents seeded by the system (Title Generator, Memory Extractor, etc.). |
| **Template** | A pre-built agent recipe (prompt + tools + KB). Cloning produces an editable agent. |
| **Tenant key** | The HMAC secret bound to an org's connector pairing. Stored in connector cache + Bee Flow DB. |
| **Tool** | A typed function the agent's model can call (`gmail_search`, `nextcloud_files_read`, …). |
| **Tool call** | A specific invocation of a tool by the model in a turn. Streamed as `tool_call` SSE events. |
| **VAD** | Voice Activity Detection. Energy-based with hysteresis; tunes when "user is speaking". |
| **Voxtral** | Mistral's speech model, used for voice chat (STT + TTS) and meeting transcription. Multilingual. Needs a configured Mistral API key. |
| **Wizard** | The first-run onboarding flow for the admin. |
| **Zero-knowledge encryption** | Encryption where the vendor and the server operator cannot read content. Enterprise. Encryption with managed keys is Pro. |
