# Architecture

A 30 000 ft view of the Bee Flow stack.

## System diagram

```
                     Browser / desktop / mobile client
                       │
              TLS (your reverse proxy)
                       │
          ┌────────────┴────────────┐
          ▼                         ▼
    ┌──────────┐               ┌──────────┐
    │Agent Hub │   REST + SSE  │  Server  │
    │ frontend │ ◀───────────▶ │  :3001   │
    │ (React,  │               └────┬─────┘
    │  nginx)  │                    │
    └──────────┘          ┌─────────┼──────────┐
                          ▼         ▼          ▼
                    ┌──────────┐ ┌──────┐ ┌──────────┐
                    │ Postgres │ │RustFS│ │ Redis    │
                    │ 15 +     │ │ (S3) │ │ (optional│
                    │ pgvector │ └──────┘ │  cache)  │
                    └──────────┘          └──────────┘
                              ▲
                              │ HMAC (X-Beeflow-Sig) + JWT
                              │
                  ┌─────────────────────┐
                  │ Connector (NC ExApp)│  (optional, Nextcloud-only)
                  └─────────────────────┘
                              ▲
                              │ AppAPI signed proxy
                              │
                       ┌──────────────┐
                       │  Nextcloud   │
                       │   instance   │
                       └──────────────┘
```

The server also makes outbound calls to the model providers, SMTP, OAuth providers and, only when configured, a licence server.

The default self-host stack (`docker-compose.from-registry.yml`, started by `selfhost.sh`) has these services:

| Service | Profile | Purpose |
|---------|---------|---------|
| `postgres` | `core` | `pgvector/pgvector:pg15`: durable state and vector index. |
| `rustfs` | `core` | RustFS, S3-compatible object storage for files. |
| `server` | `core` | The Node.js API (default port 3001, bound to loopback unless `SERVER_BIND_HOST` is set). |
| `agent-hub` | `core` | The React SPA behind nginx (default host port 8080). |
| `browser` | `core` | Headless Playwright browser (`pwt-runner`) that the server drives for web browsing and page capture. |
| `guard-service`, `guard-redis` | `guard` | Local PII detection and its cache. |
| `classify-service` | `classify` | Zero-shot topic classifier. |
| `ollama` | `local-llm` | Optional local model runtime. |
| `umami` | `analytics` | Optional website analytics for the CMS. |

Optional sidecars (used when configured):

| Sidecar | Image | Purpose |
|---------|-------|---------|
| Guard service | `ghcr.io/bee-flow/guard` | Local CPU PII detection (GLiNER multi-PII), port 8100. Probed at `GUARD_SERVICE_URL`. Requires `SERVICES_API_KEY`. |
| Classify service | `ghcr.io/bee-flow/classify` | Zero-shot topic classifier for the Condition node's "is about" rule (CPU), port 8300. Opt-in via `CLASSIFY_SERVICE_URL`. |

The server itself runs fine with none of these. Each sidecar plugs in at a single env var.

Bee Flow publishes no images for the following; the server can still talk to a service you run yourself.
The default knowledge-base pipeline, web search and reranking all run in-process.

| Service | Env var | Purpose |
|---------|---------|---------|
| Remote search service | `SEARCH_SERVICE_URL` | KB ingestion/search over HTTP. The self-host compose files point it at the server's own `/api/search`. |
| Reranker | `RERANKER_URL` | Optional external cross-encoder for re-ranking KB hits; the in-process CPU reranker covers most deployments. |
| WhisperX | `WHISPERX_URL` | Speech-to-text and diarisation for the voice / meeting-notes pipeline. |

## Data plane

| Layer | Tech |
|-------|------|
| Durable state | Postgres 15+ with pgvector — users, orgs, agents, conversations, KB chunks (or pointers), automation runs, audit log |
| Cache + sessions | Redis 7 (optional): with `REDIS_URL` unset, sessions live in Postgres |
| Message bus | Postgres `LISTEN/NOTIFY` for config invalidation; Redis for cross-replica events |
| Vector index | pgvector (default) or external (via a remote search service). The default embedding model is bge-m3 |
| Object storage | RustFS (S3-compatible), bundled in the self-host stack |
| Audit log | Postgres tables |

## Control plane

| Layer | Tech |
|-------|------|
| Auth | Server-side sessions; OAuth 2.0; SAML 2.0; OPAQUE for passwords; licence keys are RS256 JWTs; connector requests are signed with HMAC-SHA256 |
| Migrations | Applied at server startup (`server/boot/bootMigrations.js`, recorded in `schema_migrations`); `cd server && npm run db:migrate` runs them by hand |
| Background jobs | In-process schedulers (`server/jobs/`) |
| Health checks | `GET /api/health`, `GET /api/guard/health` |
| Telemetry | JSON logs (`server/telemetry/log.js`); optional admin metrics endpoint and OpenTelemetry export, off by default. See [Telemetry](Telemetry). |

## Trust boundaries

```
┌──────────────────────────────────────────────────────────┐
│  Public internet                                         │
│   ─ users' browsers                                      │
│   ─ OAuth providers, model providers, licence-server     │
└────────┬─────────────────────────────────────────────────┘
         │  HTTPS, OAuth, signed JWTs
         ▼
┌──────────────────────────────────────────────────────────┐
│  Edge (your reverse proxy)                               │
│   ─ TLS termination                                      │
│   ─ Rate limit                                           │
│   ─ Request log                                          │
└────────┬─────────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────┐
│  Bee Flow tenant boundary                                │
│   ─ Server, Postgres, Redis, sidecars                    │
│   ─ Privacy Shield runs here                             │
│   ─ Audit log lives here                                 │
└────────┬─────────────────────────────────────────────────┘
         │  Tenant-key HMAC
         ▼
┌──────────────────────────────────────────────────────────┐
│  Nextcloud tenant boundary                               │
│   ─ Connector + Nextcloud server                         │
│   ─ User auth via NC session                             │
└──────────────────────────────────────────────────────────┘
```

## Repository layout

Everything lives in one repository, [Bee-Flow/Bee-Flow](https://github.com/Bee-Flow/Bee-Flow).

| Directory | Contents | Licence |
|-----------|----------|---------|
| `server/` | API (Node.js 22, Express 5) | SUL |
| `agent-hub/` | Frontend SPA (React 19, Vite) | SUL |
| `desktop/` | Electron desktop client; loads the SPA from the server | SUL |
| `mobile/` | Native Android client (Expo / React Native) | SUL |
| `nextcloud-connector/` | Nextcloud ExApp | AGPL-3.0-or-later |
| `guard-service/` | PII detection sidecar (Python, FastAPI) | SUL |
| `classify-service/` | Topic classification sidecar (Python, FastAPI) | SUL |
| `hub-module-sdk/` | Build, pack and sign Bee Flow Hub modules | see the repository `LICENSE.md` |
| `docs/` | Documentation source, published to the GitHub wiki | |

The licence server (it mints licence keys and hosts the module hub) is a separate, private service run by Bee Flow B.V.

## Key request flow — a chat turn

```
1. Client POST /agents/:id/chat/stream with { message, conversationId }
   │
   ▼
2. Server: checks the session → resolves user, org, agent, tier
   │
   ▼
3. Server: runs Privacy Shield scan on the prompt
   │
   ▼
4. Server: resolves agent's tool list (3-layer access)
   │
   ▼
5. Server: streams to model provider (Anthropic / OpenAI / ...)
   │
   ▼
6. Model emits tool calls → server dispatches to the integrations (`server/integrations/`, `server/core/integrations/`)
   │  (each tool call may go through the connector or an OAuth provider)
   │
   ▼
7. Tool results streamed back → model continues
   │
   ▼
8. Final reply tokens → SSE → browser, with citations
   │
   ▼
9. Server records: usage, tool calls, audit events
```

## Key request flow — NC connector lifecycle

```
1. Admin clicks Install in NC App Store
   │
   ▼
2. AppAPI pulls ghcr.io/bee-flow/connector → starts the container on the port it assigns (APP_PORT)
   │
   ▼
3. AppAPI POST /init → connector returns 200 immediately
   │
   ▼
4. setImmediate(): bootstrap (provision tenant key) → register UI → register events
   │
   ▼
5. Progress reported to AppAPI via PUT /ocs/v2.php/apps/app_api/ex-app/status
   │
   ▼
6. AppAPI marks app as enabled → bee icon appears
   │
   ▼
7. User clicks bee → SPA loads → /auth/nc-handshake → JWT minted → chat opens
```

## Where to next

- [Glossary](Glossary) — what every term means.
- [Connector → Architecture](Nextcloud-connector-Architecture) — the connector's request flow in detail.
- [Self-hosting → Index](Self-hosting) — the deployment options.
