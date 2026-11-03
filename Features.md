# Features

Bee Flow ships a layered feature set. Some features are available on every licence, including Free; others need a higher licence (Starter, Pro or Enterprise). Every higher licence includes the features of the ones before it. See [Tiers](Tiers) and [beeflow.nl](https://beeflow.nl) for the full overview.

## By feature

| Page | What it covers |
|------|----------------|
| [Chat & agents](Chat-and-agents) | **Free+** — Conversational UI on top of every integration. Agents are reusable, named personas with their own tool sets. 10 built-in system agents are seeded out of the box. |
| [Knowledge bases](Knowledge-bases) | **Free+** — Drop in files, text or web pages and ask questions across them. Scheduled refresh and data tables as a source need **Starter+**. |
| [Automations](Automations) | **Free+** for personal use, sharing automations needs **Pro+** — Trigger-based workflows. When an email tagged urgent arrives, summarise and post in Talk. Schedule, webhook, app event and manual triggers. Approvals in automations need **Pro+**. |
| [Privacy shield](Privacy-shield) | **Free+** to detect and block — Detects personal data such as emails, phone numbers, IBANs and national ID numbers (21 categories) before prompts reach the model. Tokenising, your own data types and the Web Search Guard need **Pro+**. |
| [Voice](Voice) | **Starter+** — Voice mode in chat: you speak, the assistant answers, and you can interrupt it. |
| [Voice profiles](Voice-profiles-automatic-speaker-recognition) | Recognise who is speaking in Meeting Notes (**Pro+**). |

## By use case

| I want to… | Start here |
|------------|------------|
| Summarise a long email or PDF | [Chat & agents](Chat-and-agents) |
| Ask questions across a folder of docs | [Knowledge bases](Knowledge-bases) |
| Auto-triage my inbox every 10 min | [Automations](Automations) |
| Check an automation change before it goes live | [Testing automations](Testing-automations) |
| Make sure customer data never leaves the tenant | [Privacy shield](Privacy-shield) |
| Log + audit every AI prompt for compliance | [Audit & compliance](Audit-and-compliance) |
| Talk to the assistant by voice | [Voice](Voice) |
| Build a custom agent for support tickets | [Studio → Agent designer](Agent-designer) |
| Embed Bee Flow chat into another product | [API → Authentication](Authentication) |

## How tier gating works

Features that need a higher licence are blocked in two places:

1. **UI** — entries for features your licence does not include are hidden or marked.
2. **API** — the server answers 403 when the feature is not included in the organisation's licence.

If you reach a 403, your licence does not include that feature. Upgrade or contact [info@beeflow.nl](mailto:info@beeflow.nl).
