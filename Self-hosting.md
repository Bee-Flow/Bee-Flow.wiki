# Self-hosting

Bee Flow's server and frontend are fair-code, source-available under the Sustainable Use Licence. You can run the entire stack on your own infrastructure for your own organisation, on the Free tier at no cost.

## Fastest path

```bash
# with selfhost.sh, docker-compose.from-registry.yml and .env.selfhost.example present:
./selfhost.sh
```

This pulls **public** images from `ghcr.io/bee-flow` (no login), generates secrets, starts the core
stack, and prints your URL + admin password. Full walkthrough: [Docker Compose → Easy install](Docker-Compose#easy-install-recommended).
Then [connect your Nextcloud](Docker-Compose#connect-your-nextcloud).

The **Free tier is the default — no licence key is required** (chat, knowledge bases, multiple users
and groups, and the Nextcloud connector all work out of the box). For the higher tiers, [activate a
licence](Docker-Compose#activate-a-licence-unlock-paid-features); keys are available at [beeflow.nl](https://beeflow.nl).

## What you'll run

| Component | Image | Required? |
|-----------|-------|:---------:|
| Bee Flow server | `ghcr.io/bee-flow/server:latest` | ✅ |
| Bee Flow web UI (`agent-hub`) | `ghcr.io/bee-flow/agent-hub:latest` | ✅ |
| PostgreSQL 15+ with pgvector | `pgvector/pgvector:pg15` | ✅ |
| Object storage (S3-compatible) | `rustfs/rustfs:1.0.0` (or any S3) | ✅ |
| Headless browser sidecar | `ghcr.io/bee-flow/pwt-runner:latest` | ✅ (in the `core` profile) |
| Redis 7 | `redis:7.4.11-alpine` (the `guard-redis` container of the `guard` profile) | optional |
| Bee Flow Nextcloud connector | NC App Store (`bee_flow`) | optional |
| Guard service (PII detection) | `ghcr.io/bee-flow/guard:latest` (`guard` profile) | optional |
| Classify service (topic classifier) | `ghcr.io/bee-flow/classify:latest` (`classify` profile) | optional |
| Ollama (local models) | `ollama/ollama:0.40.1` (`local-llm` profile) | optional |
| Umami (website analytics) | `ghcr.io/umami-software/umami:3.4.0` (`analytics` profile) | optional |

The minimum useful deployment is the `core` profile: **server, web UI, Postgres, object storage and
the browser sidecar**. No Redis runs in `core`: sessions are stored in Postgres. Point `REDIS_URL` at a
Redis (with the `guard` profile, `redis://guard-redis:6379/0`) if you want a cache in front of them.

The `ghcr.io/bee-flow/*` images are also mirrored on [Docker Hub](Docker-Hub)
(`docker.io/beeflowapp`) — same digests, different registry.

## Stack diagram

```
                Browser
                   │
                   ▼
       ┌──────────────────────┐
       │  Reverse proxy       │  Caddy / Nginx / Traefik / Cloudflare
       │  ─ TLS termination   │
       │  ─ Path routing      │
       └──────────┬───────────┘
                  │
      ┌───────────┼──────────────────┐
      │           │                  │
      ▼           ▼                  ▼
┌───────────┐ ┌──────────┐     ┌────────────┐
│ agent-hub │ │ server   │ ◀───│ bee_flow   │ (Nextcloud connector,
│ /         │ │ /api/    │     │ ExApp      │  optional, same network)
│ /app      │ │ /auth/   │     └────────────┘
└───────────┘ └────┬─────┘
                   │
      ┌────────────┼───────────────┐
      │            │               │
      ▼            ▼               ▼
┌──────────┐  ┌────────┐  ┌─────────────────┐
│ Postgres │  │ Redis  │  │ guard / classify│
│  15      │  │  7     │  │ services        │
└──────────┘  └────────┘  └─────────────────┘
```

## Minimum and recommended hardware

| | Minimum | Recommended | Heavy use |
|---|---|---|---|
| **CPU** | 2 cores | 4 cores | 8 cores |
| **RAM** | 4 GB | 8 GB | 16+ GB |
| **Disk** | 10 GB | 50 GB | 200+ GB (KB) |
| **Postgres** | 1 GB RAM | 2 GB | 4 GB |
| **Network** | 100 Mbps | 1 Gbps | 1 Gbps + |

The server pods hold no durable state, so they scale horizontally; sessions are in Postgres. Postgres carries all structured state (users, agents, conversations, KB chunks, automation runs, audit log), and object storage carries uploaded documents and meeting recordings.

## Pick your deploy target

| Page | What it covers |
|------|----------------|
| [Docker Compose](Docker-Compose) | Single host, simplest. Production-ready for most small/mid orgs. |
| [Kubernetes](Kubernetes) | Multi-node. No chart or published manifests — a pattern guide for operators. |
| [Environment variables](Environment-variables) | The reference for the operationally important variables. |
| [Upgrades](Upgrades) | Pinning versions, migrations, verifying an upgrade, rollback. |

## Supported deploy targets

| Target | Status | Notes |
|--------|:------:|-------|
| Docker Compose (single host) | ✅ | Recommended for self-hosters — the tested, documented path. |
| Kubernetes | ⚠️ | No chart or published manifests. [The pattern](Kubernetes), for operators who bring their own. |
| Other Docker hosts (Coolify, Kamal, Render, Fly, …) | ⚠️ | The images are plain Docker images, so it can work — but these targets are not tested by Bee Flow; you translate the compose file yourself. |
| Bare-metal (systemd) | ⚠️ | Works but unsupported — you maintain the service files. |

## Required external services

- **At least one model provider** — a cloud provider (for example Anthropic, OpenAI, Google, Mistral or Azure OpenAI) or a [local runtime](Local-models-self-hosted-LLMs) such as Ollama.
- **Postgres 15+ with `pgvector`** — primary store (the stack ships `pgvector/pgvector:pg15`).
- **DNS + TLS** for the hostname your users hit (Let's Encrypt via Caddy is the simplest path).

## What's next

- [Docker Compose recipe](Docker-Compose) — full annotated stack.
- [Environment variables](Environment-variables) — the operationally important variables.
- [Upgrades](Upgrades) — pinning versions, migrations, verification, rollback.
