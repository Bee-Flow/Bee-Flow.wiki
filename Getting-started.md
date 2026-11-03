# Getting started

There are three common ways to run Bee Flow:

1. **As a Nextcloud app** — install from the Nextcloud App Store. The connector runs as an ExApp container next to your Nextcloud and the SPA is embedded at the top bar. **Recommended for most teams.**
2. **Self-hosted, standalone** — run the Bee Flow server + frontend yourself, without Nextcloud. Useful for evaluating outside an existing Nextcloud, or for non-Nextcloud teams.
3. **Hosted SaaS** — sign in at [beeflow.nl/app](https://beeflow.nl/app). Same code as this repo, run by Bee Flow B.V.

## Pick your path

| Page | What it covers |
|------|----------------|
| [I have a Nextcloud](Install-on-Nextcloud) | Install Bee Flow from the App Store and sign in with your Nextcloud account. No second password. |
| [I want to self-host standalone](Docker-Compose) | Run the whole stack in Docker with `./selfhost.sh`. The Free tier needs no licence key. |
| [I just want to try it](https://beeflow.nl/app) | Sign up for the hosted SaaS and start on the Free tier. |

### Once your server is running

The workspace runs in any browser. There are also two clients that connect to it:

- **[Desktop](Desktop-app)** — Linux, macOS and Windows. Lives in the tray, adds a global quick-ask
  shortcut and real notifications, and bridges to the Nextcloud desktop app so files you attach are
  referenced rather than copied.
- **[Android](Android-app)** — a genuinely native app, not the web UI in a wrapper.

## Before you start

### System requirements

| | Minimum | Recommended |
|---|---|---|
| **CPU** | 2 cores | 4 cores |
| **RAM** | 2 GB (server) + 1 GB (Postgres) | 4 GB + 2 GB |
| **Disk** | 5 GB | 20 GB + KB storage |
| **OS** | Linux x86_64 / arm64 | Ubuntu 22.04 / Debian 12 |
| **Postgres** | 15+ with pgvector | 15 (the Compose stack ships `pgvector/pgvector:pg15`) |
| **Redis** | optional | 7+ for >1 server replica (the Compose stack ships Redis 7.4) |

The server is stateless when Redis is configured — scale by running more replicas behind a load balancer. Without Redis, sessions are server-local.

### Supported Nextcloud versions

The connector supports Nextcloud **32 to 35**. Nextcloud 31 and older are not supported.

### Supported model providers

You need at least one configured. Provider keys are entered in the app, under **Admin → AI Config** (not through environment variables), and the same agent can use any of them.

| Provider | Notes |
|----------|-------|
| Anthropic | Claude models. |
| OpenAI | |
| Google | Gemini, directly or through Vertex AI. |
| Mistral | |
| Azure OpenAI | EU-region deployments. |
| Scaleway | Generative APIs, hosted in the EU. |
| EU GPT | |
| Self-hosted runtimes | Ollama, vLLM, llama.cpp, LM Studio, SGLang and other OpenAI-compatible endpoints; for fully offline use. |

### Network egress

The server reaches out to:

- the model providers above (HTTPS 443)
- `api.github.com` and `ghcr.io` (only at install + update time)
- OAuth providers you enable (Google, Microsoft, GitHub, …)
- Optional: a licence refresh endpoint, only if you set `LICENSE_REFRESH_URL`; without it the signed licence key is checked offline

There are no inbound webhooks required from the public internet — the server can sit behind a reverse proxy on a private network.

### What you'll need

- **For Nextcloud install**: admin permissions on the NC instance, AppAPI enabled, a deployment daemon (HaRP or `docker-install`), outbound access to `ghcr.io`.
- **For self-hosting**: Docker + Docker Compose (or Kubernetes), a public hostname for OAuth callbacks, at least one model-provider key.
- **For evaluating**: just a browser at [https://beeflow.nl/app](https://beeflow.nl/app).

## What's next

- [First-run wizard](First-run-wizard) — what the org admin sees on first launch.
- [Free vs paid features](Free-vs-paid-features) — what each licence tier includes.
- [Licensing](Licensing) — how feature gating works under the hood.
