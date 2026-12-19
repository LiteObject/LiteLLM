# LiteLLM

Local LiteLLM proxy acting as an LLM gateway (Admin UI, virtual keys, spend tracking) backed by PostgreSQL, run with Docker Compose on Windows/Docker Desktop.

## Quick start

1. Copy `.env.example` to `.env` and fill in real values:
   - `POSTGRES_PASSWORD` — avoid `@ : / # ?` (breaks `DATABASE_URL` interpolation)
   - `LITELLM_MASTER_KEY` — master key for API/UI admin auth
   - `META_API_KEY` — provider key, if used
   - `UI_ADMIN_EMAIL` / `UI_ADMIN_PASSWORD` — named proxy-admin UI account
2. Ensure `litellm_config.yaml` exists as a **file** (not a directory) — Docker creates a directory for a missing bind-mount source, which crash-loops LiteLLM with `IsADirectoryError: '/app/config.yaml'`.
3. Start the stack:

   ```powershell
   docker compose up -d
   docker compose ps
   ```

4. Open the Admin UI at <http://localhost:4000/ui> and sign in with the named admin account (`UI_ADMIN_EMAIL` / `UI_ADMIN_PASSWORD` from `.env`). The first sign-in forces a password change (`password_reset_required`).

## Layout

| Path | Purpose |
| --- | --- |
| `docker-compose.yaml` | `litellm` + `db` (Postgres 16) services |
| `litellm_config.yaml` | Proxy config, mounted read-only at `/app/config.yaml` |
| `.env` | Secrets (gitignored) |
| `.env.example` | Secret template — keep keys in sync with `.env` |
| `data/postgres/` | Postgres data directory (bind mount, gitignored) |

## Routing architecture

All LLM calls from agents and apps go through this LiteLLM proxy, which acts as an LLM gateway — clients never call providers directly. Each client authenticates with its own virtual key; LiteLLM resolves the model, applies budgets/rate limits, tracks spend in Postgres, and forwards to the provider with the real provider key (kept server-side in `.env`).

```mermaid
flowchart LR
    subgraph Clients["Clients (localhost:4000, virtual key per client)"]
        A1["AI agents"]
        A2["Apps / services"]
        A3["Scripts & tools"]
    end

    subgraph Proxy["LiteLLM proxy (docker compose)"]
        L["LiteLLM :4000<br/>OpenAI-compatible API<br/>auth · routing · fallbacks · rate limits"]
        DB[("Postgres<br/>virtual keys · spend · config<br/>./data/postgres")]
        L <--> DB
    end

    subgraph Providers["LLM providers (real keys server-side only)"]
        P1["OpenAI"]
        P2["Anthropic"]
        P3["Meta / Llama"]
        P4["Other providers"]
    end

    A1 -->|"POST /v1/chat/completions<br/>Authorization: Bearer sk-..."| L
    A2 --> L
    A3 --> L
    L --> P1
    L --> P2
    L --> P3
    L --> P4
```

Client setup: point the base URL at `http://localhost:4000` (OpenAI-compatible) and use a per-client virtual key instead of any provider key.

### Pros and cons

**Pros**

- Single OpenAI-compatible entry point — switch providers/models centrally without changing client code.
- Centralized auth: per-client virtual keys can be issued, scoped, rotated, or revoked without touching provider keys; real provider keys stay server-side in `.env`.
- Spend tracking, budgets, and rate limits per key/user/team, persisted in Postgres.
- Routing features in one place: fallbacks, load balancing across deployments, and retries.
- One place for logging, guardrails, and observability across all agents and apps.
- Admin UI for managing keys and models (`STORE_MODEL_IN_DB`).

**Cons**

- Single point of failure and bottleneck: if the proxy (or its Postgres) is down, all LLM calls through it fail; adds a latency hop to every request.
- Operational burden: the proxy itself needs upgrades, monitoring, and DB backups.
- Provider features may lag: new provider capabilities are only available once LiteLLM exposes them, and abstraction can mask provider-specific quirks (streaming, tool calling).
- Debugging is harder: a failure can originate in the client, the proxy, or the provider, requiring correlated logs.
- Concentrated risk: compromise of the master key, `.env`, or database exposes access to all providers (mitigated by the localhost-only bind and named admin account).
- Spend data grows in Postgres and is only as accurate as the configured provider pricing.

## Design choices

### Named volume vs bind mount

Named volume vs bind mount — agree technically. On Windows/Docker Desktop (WSL2), a bind mount from `C:\...` to Postgres's data directory risks permission-mapping and slow `fsync` issues; a named volume lives in the Linux VM and is more reliable. The bind mount was kept per the earlier root-dir preference. Compromise: named volume for data + `pg_dump` backups to `./data/`.

Current state: Postgres data persists to `./data/postgres` in the project root via bind mount (`./data/postgres:/var/lib/postgresql/data`), so state survives restarts and `docker compose down` (only `down -v` or deleting `./data` wipes it). If permission or I/O problems appear on Windows, switch to a named volume (`postgres_data:/var/lib/postgresql/data` plus a top-level `volumes:` block) and take `pg_dump` backups into `./data/`.

### Other choices

- **Localhost-only port:** `127.0.0.1:4000:4000` — reachable from the host, not exposed to the LAN.
- **Health-gated startup:** `litellm` waits for `db` via `condition: service_healthy` + `pg_isready`, avoiding the startup race where LiteLLM crashes before Postgres is ready.
- **Models in DB:** `STORE_MODEL_IN_DB: "True"` allows managing models in the Admin UI instead of only editing `litellm_config.yaml` — pick one source of truth to avoid confusion.
- **No `--detailed_debug`:** dropped after bring-up; it is noisy and logs full payloads.
- **Named admin account:** env-credential login is disabled (`general_settings.disable_env_credential_login: true`); sign in with the `proxy_admin` account, not the shared master key. The master key still authenticates API calls.

## Operations

```powershell
docker compose ps                 # status
docker compose logs -f litellm    # logs
docker compose down               # stop (data in ./data/postgres survives)
docker compose down -v            # stop and wipe volumes (bind-mounted data still survives)
```

Health check: <http://localhost:4000/health/liveliness> returns `"I'm alive!"` when serving.

## Secret protection

`.gitignore` stops accidental commits, but `git add -f .env` overrides it.
Three layers prevent that:

1. **Local pre-commit hook** (`.githooks/pre-commit`) — blocks staged secret
   files (`.env*`, `litellm_config.yaml`, `data/`, `*.db*`, `*.sql`, `*.dump`)
   and real key material in the diff, even if force-added. Install once per
   clone:

   ```powershell
   git config core.hooksPath .githooks
   ```

   Deliberate bypass only: `git commit --no-verify` (auditable in history).

2. **CI secret scan** (`.github/workflows/secret-scan.yml`) — fails push/PR
   checks if a secret file or real key ever lands on a branch, even if the
   local hook was bypassed. Make it required under
   **Settings → Branches → Require status checks → `secret-scan`** so it
   cannot be merged around.

3. **GitHub secret scanning + push protection** (enable in repo settings) —
   blocks pushes containing recognized provider keys server-side. If a secret
   ever lands, **rotate it immediately** (master key, provider keys, Postgres
   password) — deleting the file does not remove it from history.
