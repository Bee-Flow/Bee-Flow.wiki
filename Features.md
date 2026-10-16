# Features

Bee Flow ships a layered feature set. Some are free at the Community tier; others are gated behind a licence key. See [Tiers](Free-vs-paid-features) for the full matrix.

## By feature

| Page | What it covers |
|------|----------------|
| [Chat & agents](Chat-and-agents) | **Community+** — Conversational UI on top of every integration. Agents are reusable, named personas with their own tool sets. 10 system starter agents seeded out of the box. |
| [Knowledge bases](Knowledge-bases) | **Community+** local · **Pro+** vector — Drop documents in, ask questions across them. Local KB at Community; vector / hybrid / reranked KBs at Pro. |
| [Automations](Automations) | **Pro+** — Trigger-based workflows. When an email tagged urgent arrives, summarise and post in Talk. Cron / webhook / NC event / manual triggers. |
| [Privacy shield](Privacy-shield) | **Community+** — Detect and redact emails, phone numbers, IBANs, BSNs, credit-card numbers and 14 other categories before prompts reach the model. |
| [Voice](Voice) | **Pro+** — Full-duplex voice calls with the assistant. Voxtral STT/TTS, energy-VAD, barge-in. |

## By use case

| I want to… | Start here |
|------------|------------|
| Summarise a long email or PDF | [Chat & agents](Chat-and-agents) |
| Ask questions across a folder of docs | [Knowledge bases](Knowledge-bases) |
| Auto-triage my inbox every 10 min | [Automations](Automations) |
| Make sure customer data never leaves the tenant | [Privacy shield](Privacy-shield) |
| Log + audit every AI prompt for compliance | [Audit & compliance](Audit-and-compliance) |
| Talk to the assistant by voice | [Voice](Voice) |
| Build a custom agent for support tickets | [Studio → Agent designer](Agent-designer) |
| Embed Bee Flow chat into another product | [API → Authentication](Authentication) |

## How tier gating works

Premium features are blocked at two layers:

1. **UI** — gated nav entries are hidden at lower tiers (`<RequireTier>` wrapper).
2. **API** — the `requireLicenseFeature()` middleware on the server returns 403 if the feature isn't allowed for the org's tier.

If you reach a 403, your tier doesn't include that feature. Upgrade or contact [info@beeflow.nl](mailto:info@beeflow.nl). Source of truth: [`server/license/tiers.js`](https://github.com/Bee-Flow/Bee-Flow/blob/main/server/license/tiers.js).
