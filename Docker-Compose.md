# Docker Compose

The fastest way to self-host Bee Flow on a single host. Production-ready for small/mid orgs.

## Easy install (recommended)

Pulls prebuilt **public** images from `ghcr.io/bee-flow` — no registry login, no source build.

**Prerequisites:** a Linux/macOS host with Docker and the Docker Compose plugin.

1. Get the three install files (from a release bundle, or copied out of the repo):
   - `selfhost.sh`
   - `docker-compose.from-registry.yml`
   - `.env.selfhost.example`
2. Run the installer:

   ```bash
   ./selfhost.sh
   ```

   It checks Docker, generates fresh secrets into `.env`, pulls the images, starts the **core** stack,
   waits for the server to report healthy, and prints your URL and the generated `admin` password.

   > [!NOTE]
   > **Writing `.env` by hand**
   >
   > `BROWSER_WS_PATH` is required: the compose file refuses every command without it
   > (`openssl rand -hex 24`). `selfhost.sh` adds it to an existing `.env` that lacks it, on install,
   > `--upgrade`, `--stop`, `--down` and `--logs`. `INIT_ADMIN_PASSWORD` must pass the administrator
   > password policy: a short, common or template value (`CHANGE_ME`) stops the server at first boot
   > with a log line, and the first-run setup page stays closed while the variable is set.

3. Open **http://localhost:5176**, sign in as `admin` with the printed password, and change it.

Add optional sidecars by passing profiles. The profiles are `core` (always), `guard` (PII detection),
`classify` (topic classifier), `local-llm` (Ollama) and `analytics` (Umami website analytics). The
profiles you choose are saved as `PROFILES=` in `.env` and reused by every later run:

```bash
PROFILES="core guard" ./selfhost.sh   # adds the PII guard
```

To run models on your own hardware instead of a cloud API, add the `local-llm`
profile — it starts an Ollama container alongside the stack:

```bash
PROFILES="core local-llm" ./selfhost.sh
```

Then set `OLLAMA_URL=http://ollama:11434` in `.env`, restart, and download a model
from **Admin → AI → Providers → Local models**. The Ollama port is published on loopback only, and
the container runs CPU-only unless you uncomment the GPU reservation in the compose file. For a
runtime you already operate, set `VLLM_URL`, `LLAMACPP_URL` or `LOCAL_LLM_URL` (with optional
`LOCAL_LLM_TYPE` and `LOCAL_LLM_API_KEY`) instead; the compose file passes these through, and the
server registers the provider at boot. Full guide: [Local models](Local-models-self-hosted-LLMs).

This runs in `DEPLOYMENT_MODE=self-hosted`: no billing, and paid features unlock when you activate a
server-wide licence key (see [Activate a licence](#activate-a-licence-unlock-paid-features)).

The stack publishes the server on `127.0.0.1:3001` only (`SERVER_BIND_HOST`), the web UI on
`CLIENT_PORT` (default `5176`), and the optional sidecars on loopback: guard `8100`, classify `8300`,
Ollama `OLLAMA_PORT` (default `11434`) and Umami `UMAMI_PORT` (default `3000`). Self-hosted
`ALLOW_SIGNUPS` defaults to `false`.

### What the core profile starts

| Service | Image | Address |
|---|---|---|
| Bee Flow server (API) | `ghcr.io/bee-flow/server` | `localhost:3001` |
| Web UI (`agent-hub`) | `ghcr.io/bee-flow/agent-hub` | `localhost:5176` |
| PostgreSQL + pgvector | `pgvector/pgvector:pg15` | internal |
| Object storage (RustFS) | `rustfs/rustfs:1.0.0` | internal |
| Headless browser sidecar | `ghcr.io/bee-flow/pwt-runner` | internal (private network shared with the server) |

Health check once it's up:

```bash
curl http://127.0.0.1:3001/api/health   # {"status":"ok",...}
```

## Three databases, not one

The stack uses **three** Postgres databases on the same instance:

| Database | What it stores | Env var |
|---|---|---|
| `beeflow_core` | Users, agents, conversations, KBs, audit log, settings — the bulk of state | `CORE_DATABASE_URL` |
| `beeflow_tasks` | Project / reminder / aiTasks rows for the productivity layer | `DATABASE_URL` |
| `monitoring_db` | Long-tail metrics | `MONITORING_DATABASE_URL` |

`docker/init-db.sh` (bind-mounted into the Postgres container, and materialised by `selfhost.sh` if
missing) creates the two auxiliary databases (plus an `umami` database for the `analytics` profile)
and enables the `pgvector` extension in `beeflow_core` and `beeflow_tasks` on first start. It runs
only when the Postgres volume is new.

## Activate a licence (unlock paid features)

Self-hosted installs run on the **Free** tier by default — **no licence key is required**, and
Free is a fully usable floor (chat, knowledge bases, multiple users and groups, the Nextcloud
connector, automations for personal use). A licence unlocks the higher tiers (Starter, Pro and
Enterprise), each of which includes everything in the tiers before it.

To unlock a higher tier for the whole install, sign in as a super-admin → **Admin → Server licence** →
paste your **server-wide** licence key (a JWT issued by Bee Flow, or an admin blob that starts with `beeflow-admin-v1.`). Keys are available at
[beeflow.nl](https://beeflow.nl); see [Applying a licence key](Applying-a-licence-key). To
verify production keys, set `LICENSE_PUBLIC_KEY` (or `LICENSE_PUBLIC_KEY_FILE`) in `.env`;
`LICENSE_JWKS_URL` is an alternative that fetches the keys from an endpoint.

## Connect your Nextcloud

You do **not** need to set any Nextcloud env vars on the server. Instead, point the Bee Flow connector
(the Nextcloud ExApp) at your self-hosted server from the Nextcloud admin UI:

1. Install the Bee Flow connector on your Nextcloud (App Store, or `occ app_api:app:register bee_flow …`
   — see [Getting started → Nextcloud](Install-on-Nextcloud)).
2. In Nextcloud, go to **Settings → Administration → AI → Bee Flow**.
3. Set **Deployment mode** to **Self-hosted server** and enter your server's base URL
   (e.g. `https://bee-flow.your-domain.com`, or `http://<host>:5176` on a LAN).

   > [!CAUTION]
   > **The API port is loopback-only by default**
   >
   > The connector runs on your **Nextcloud** host, so it reaches Bee Flow across the network. Since
   > the API container publishes port `3001` on `127.0.0.1` only, `http://<host>:3001` is not
   > reachable from another machine. Use the frontend URL (`http://<host>:5176`, or whatever you put
   > in front of it) — nginx proxies `/auth` and `/api` to the backend. If you specifically need the
   > API port exposed, set `SERVER_BIND_HOST=0.0.0.0` in `.env` and restart the stack.
   > [!CAUTION]
   > **Embedded sign-in needs HTTPS on Nextcloud**
   >
   > Signing in to Bee Flow from inside Nextcloud uses the browser's Web Crypto API, which browsers
   > only offer on secure (HTTPS) pages. On a Nextcloud served over plain HTTP the embedded sign-in
   > fails; put Nextcloud behind TLS.
4. Within ~60 s the connector re-bootstraps against your server (it provisions an organisation and a
   tenant key automatically). Nextcloud users can now open Bee Flow and sign in.

The connector keeps working against Bee Flow Cloud by default — switching to *Self-hosted server* is
opt-in per Nextcloud and is reversible (a bad URL rolls back to the previous target).

## Manual / advanced installs

- **Build from source:** clone the repo and use `docker-compose.yml` (it builds the server, web UI,
  guard, classify and browser images from your checkout) instead of the registry compose file.
- **Docker socket (off by default):** the server does not get the host's Docker socket, because
  whoever holds it controls the host. Features that need it are the guard installer in the admin UI,
  the browser-runner fallback, Docker-backed Hub modules and the full-tier webpage runtime. Opt in
  once with `DOCKER_SOCKET=1 ./selfhost.sh`; it layers `docker-compose.docker-socket.override.yml`
  onto the stack and is saved in `.env`.

## Reverse proxy + TLS

To expose the install on a public hostname, terminate TLS in a reverse proxy and send **everything**
to the `agent-hub` container (`localhost:5176`). Its nginx serves the SPA and proxies the API paths
(`/api`, `/auth`, `/agents`, `/ai`, `/share`, `/mcp`, and the others the app uses) to the server
internally, so you need no per-path rules and should not route paths to the server yourself.
Also set `COOKIE_SECURE=true`, `CLIENT_PROTOCOL=https` and `SERVER_PROTOCOL=https` in `.env`, with
`CLIENT_PUBLIC_HOST` and `SERVER_PUBLIC_HOST` set to your hostname.

### Caddy (simplest)

```caddyfile
bee-flow.example.com {
    reverse_proxy 127.0.0.1:5176
}
```

### Nginx

```nginx
server {
    listen 443 ssl;
    http2 on;
    server_name bee-flow.example.com;
    ssl_certificate /path/to/fullchain.pem;
    ssl_certificate_key /path/to/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:5176;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_buffering off;          # SSE
        proxy_read_timeout 600s;
    }
}
```

The `proxy_buffering off` + `proxy_read_timeout` lines are required for chat streaming to work.
`TRUST_PROXY_HOPS` (default `1`) is the number of proxies in front of the server. The `agent-hub`
nginx is the first hop, so your own reverse proxy in front of it makes two: set `TRUST_PROXY_HOPS=2`
(the compose file does not pass it through from `.env`; add it to the `server` environment in an
override file), or every visitor shares one rate-limit bucket.

### Traefik (Docker Compose labels)

```yaml
services:
  agent-hub:
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.beeflow.rule=Host(`bee-flow.example.com`)"
      - "traefik.http.routers.beeflow.tls.certresolver=letsencrypt"
      - "traefik.http.services.beeflow.loadbalancer.server.port=80"
```

## Licence and Nextcloud

- **Unlock paid features:** see [Activate a licence](#activate-a-licence-unlock-paid-features) above.
- **Connect a Nextcloud:** see [Connect your Nextcloud](#connect-your-nextcloud) above — done from the
  Nextcloud admin UI, no server env vars required.

## Backups

Structured data lives in Postgres, in the [three databases](#three-databases-not-one); uploaded
documents and meeting recordings live in object storage (the `rustfs-data` volume). Back up the
databases daily with `pg_dump`, and the volume with your usual volume backup:

```bash
# back up each database (beeflow_core holds the bulk of state)
for db in beeflow_core beeflow_tasks monitoring_db; do
  docker exec -t beeflow-postgres \
    pg_dump -U beeflow -d "$db" -Fc > "/backups/${db}-$(date +%F).dump"
done
```

Restore each database from the same backup run:

```bash
cat beeflow_core-YYYY-MM-DD.dump | docker exec -i beeflow-postgres \
  pg_restore -U beeflow -d beeflow_core --clean --if-exists
```

The `beeflow-data` volume (`/app/data` in the server container) holds files the server keeps locally,
such as profile pictures, organisation logos, downloaded Learning Center videos and a licence public
key file if you placed one there. Include it in your backups if you use any of these.

## Encryption at rest

What the application seals itself, and what it leaves to the storage layer:

- **Chat content.** Messages are encrypted per user with a data key that only that
  user's password, PIN or recovery key can unwrap (AES-256-GCM, Argon2id). The
  server keeps no key material that can read them, so a database dump on its own
  cannot either.
- **Secrets the server uses itself.** OAuth tokens, stored API keys and organisation
  vault entries are encrypted with `MASTER_ENCRYPTION_KEY`.
- **Files are stored as received.** Uploads (audio recordings, knowledge-base and
  notebook sources, attachments) go to the object-storage bucket (`S3_BUCKET`), or to
  the local storage directory when no bucket is configured, without an application
  layer of encryption. Give that layer its own: server-side encryption on the bucket,
  or an encrypted volume under the local directory.
- **Backups** carry the same split: sealed rows stay sealed in a `pg_dump`, a copy of
  the files is plain. Encrypt the backup location.

## Swap Postgres for managed

Bee Flow needs Postgres 15+ with `pgvector` (the bundled image is `pgvector/pgvector:pg15`) if you
want vector KBs. Tested managed providers:

| Provider | Notes |
|----------|-------|
| Neon | ✅ — pgvector built-in. |
| Supabase | ✅ — pgvector built-in. |
| AWS RDS | ✅ — install `pgvector` extension (RDS supports it). |
| Google Cloud SQL | ✅ — install `pgvector` extension. |
| Heroku Postgres | ⚠️ — works for non-vector KBs only (no pgvector). |

The server itself is configured with three connection URLs (`CORE_DATABASE_URL`, `DATABASE_URL`,
`MONITORING_DATABASE_URL`), which the compose file builds from `DB_USER` / `DB_PASSWORD` /
`DB_NAME` and points at the bundled `postgres` service. To use a managed instance: create the
[three databases](#three-databases-not-one) there (with `pgvector` enabled), edit those three URLs
in the compose file (or an override file) to point at it, and remove the `postgres` service.

## Restart and update

```bash
# Restart the server only (the compose service is named `server`;
# the container it runs is `beeflow-server`)
docker compose -f docker-compose.from-registry.yml --profile core restart server

# View server logs (same as ./selfhost.sh --logs)
docker compose -f docker-compose.from-registry.yml logs -f server
```

`selfhost.sh` also has `--status` (running containers), `--logs`, `--stop` (stops, keeps everything),
`--down` (removes the containers, keeps the data volumes) and `--uninstall` (removes the containers
**and** the data volumes; it asks you to type the product name on the terminal).

To move to a new release, don't pull a single service — the stack is released and upgraded as one
unit (set `TAG`, then `./selfhost.sh --upgrade`, or pull, `up -d` and verify by hand). The full
procedure, including backups and rollback: [Upgrades](Upgrades).

## Memory sizing

Bee Flow sets no memory limit on the server or on PostgreSQL, so a bigger machine simply uses what it has. If you run on a small host, or share it with other workloads, these are the typical figures per service:

| Service | Typical | Peak |
|---|---|---|
| Server | 1 to 2 GB | grows with large uploads and long documents |
| PostgreSQL | 0.3 to 1 GB | grows with cache and concurrent queries |
| Browser sidecar | up to 1 GB | 1 GB (its limit, `BROWSER_MEMORY_LIMIT`) |
| PII guard (`guard` profile) | about 2.5 GB | up to 4 GB on very large documents |
| Classifier (`classify` profile) | 1.7 to 2.2 GB | 3 GB (its limit, `CLASSIFY_MEM`) |

### Recommended setup for a 16 GB host

Put the limits in a `docker-compose.override.yml` next to the compose file:

```yaml
services:
  server:
    mem_limit: 4g
    environment:
      NODE_OPTIONS: --max-old-space-size=2560
  postgres:
    mem_limit: 1536m
  guard-service:
    environment:
      GUARD_PII_HARD_MAX_CHARS: "300000"
```

and in `.env`:

```bash
GUARD_MEM=5g          # memory limit of the PII guard
MALLOC_ARENA_MAX=2    # fewer glibc memory arenas: less fragmentation in the server, guard and classifier
```

`SERVER_NODE_OPTIONS` in `.env` is an alternative to the `NODE_OPTIONS` line above. Leaving `SERVER_NODE_OPTIONS` or `MALLOC_ARENA_MAX` empty keeps the default behaviour. **On a bigger server you can leave all of this out.**

### Settings for memory use

Each of these has a generous default, and `0` means unlimited (or off).

| Variable | Default | Purpose |
|---|---|---|
| `DLP_TOKENMAP_IDLE_MS` | `7200000` (2 h) | A conversation's Privacy Shield token map is dropped from memory after this long idle. It is reloaded from the database on next use, nothing is lost. `0` = never drop. |
| `DLP_TOKENMAP_MAX_CONVERSATIONS` | `2000` | Most conversations whose token map is held in memory; the least recently used go first. `0` = unlimited. |
| `MEMORY_TELEMETRY_INTERVAL_MS` | `300000` (5 min) | How often the server logs its memory use (rss, heap, external, array buffers, in MB). `0` = off. |
| `TOOL_FILE_MAX_BYTES` | `104857600` (100 MB) | Largest file a tool reads into memory. `0` = unlimited. |
| `KB_WEB_PAGE_MAX_BYTES` | `10485760` (10 MB) | Largest web page a knowledge-base source reads. `0` = unlimited. |
| `KB_SITEMAP_MAX_BYTES` | `52428800` (50 MB) | Largest sitemap a crawl reads. `0` = unlimited. |

The download limits are also listed under [Environment variables](Environment-variables#download-size-limits).

## Production hardening checklist

- [ ] `SESSION_SECRET` and `MASTER_ENCRYPTION_KEY` set to fresh random values (`selfhost.sh` does this)
- [ ] First admin password (`INIT_ADMIN_PASSWORD`) changed after first login
- [ ] `BROWSER_WS_PATH` set to a random value (`selfhost.sh` does this)
- [ ] Nextcloud served over HTTPS, so the embedded sign-in works
- [ ] `DB_PASSWORD` / `RUSTFS_SECRET_KEY` set; Postgres and object storage not exposed publicly
- [ ] HTTPS in front of the stack (`COOKIE_SECURE=true` once behind TLS)
- [ ] `LICENSE_PUBLIC_KEY` set if you activate production licence keys
- [ ] Daily `pg_dump` of all three databases running, `rustfs-data` backed up, and a restore tested at least once
- [ ] `TAG` pinned to a release tag, not `latest`
- [ ] At least one model provider key set (in-app, Admin → AI settings)
- [ ] Rate limit at the reverse proxy (e.g. Caddy `request_body max_size 10MB`, Nginx `limit_req_zone`)
- [ ] Audit log shipped off-host (Loki / ELK / Splunk) — see [Reference → Telemetry](Telemetry)
