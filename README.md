# bi/studio

**AI writes the dashboard. bi/studio makes sure the next person can own it.**

A self-hosted BI workspace: an AI provider can draft a dashboard in minutes — and the result stays
editable, inspectable and transferable after the builder has left.

![bi/studio — SQL-authored sample with neutral Highlights](screenshots/light-dashboard.png)

*Screenshots use the Studio light theme.*

> **One public image — single-image mode (0.2.1)**
>
> `ghcr.io/suryandi-wijaya/bi-studio` — Studio **with the dashboard runtime embedded** —
> `linux/amd64` + `linux/arm64`, tags `latest-<arch>` and `v0.2.1-<arch>`, provenance + SBOM,
> credential-audited before and after publish.
>
> **No `bi-studio-runtime` image. No Docker socket. No `--profile runtime`.** Application source is
> private. Digests and release evidence: [Release 0.2.1](#release-021).

## Highlights

- **One image, five simple steps.** Pull one `bi-studio` image, start Studio + Postgres, open Studio
  on port 3000 and explore the ten samples — no second image, no Docker socket, no host build.
- **AI drafts; humans own it.** Every dashboard keeps two editable layers: a **design layer** for
  layout/wording and a **query layer** for named read-only SQL.
- **10 ready samples, zero AI keys.** Finance, Operations, Merchandising, CRM, Customer Success,
  Revenue Operations + four original views; pure code + SQL with deterministic Highlights.
- **Handover is built in.** A documented handover test, a successor runbook, per-dataset semantic
  context, human **Verified** checklists, role-based access and volume backup/restore.
- **Definitions stay reviewable.** Instructions, metrics, glossary and verified question→SQL
  examples are injected into builds and recorded; changing context clears Verified automatically.
- **From data to delivery.** Connectors and snapshot refresh, export/print/CSV, email/Slack digests
  and KPI alerts, expiring share links and origin-allowlisted embeds.
- **Light and dark, accessible UI.** Material 3 design, responsive drawer, keyboard shortcuts and
  in-app Help.
- **Honest tradeoff.** Single-image runtimes are child processes inside the Studio container — no
  per-runtime container isolation or resource caps. Env secrets are allowlisted, SQL is guardrailed,
  and only loopback ports are published. Details in [Security & runtime isolation](#security-and-runtime-isolation).

## Run the image in 5 steps

**You need:** Docker Engine/Desktop with Compose v2 · ~4 GB free disk · a browser · `openssl`.
Works on macOS (Apple Silicon or Intel), Linux, and **Windows** (PowerShell steps below). Use a
new folder outside this repo, e.g. `~/bi-studio`. No AI key is needed for the samples, editing, SQL
or live runtimes.

### Step 1 — Create the folder and `.env`

```bash
mkdir -p ~/bi-studio && cd ~/bi-studio
umask 077
cat > .env <<ENV
BISTUDIO_IMAGE_TAG=latest-arm64
BISTUDIO_ADMIN_PASSWORD=$(openssl rand -hex 24)
BISTUDIO_SESSION_SECRET=$(openssl rand -hex 32)
BISTUDIO_SECRET_KEY=$(openssl rand -base64 32)
BISTUDIO_POSTGRES_PASSWORD=$(openssl rand -hex 24)
ENV
chmod 600 .env
```

- On Intel/AMD64, replace `latest-arm64` with **`latest-amd64`**. To pin a release, use
  `v0.2.1-arm64` / `v0.2.1-amd64` (or a digest from [Release 0.2.1](#release-021)).
- The command generates random values straight into `.env` (mode 600) without printing them.
  There are **no default credentials** — never commit or share `.env`.
- `BISTUDIO_ADMIN_PASSWORD` only bootstraps `admin` while no users exist. Keep `BISTUDIO_SECRET_KEY`
  separate from data backups.

### Step 2 — Create `docker-compose.yml`

```yaml
name: bi-studio

services:
  studio:
    image: ghcr.io/suryandi-wijaya/bi-studio:${BISTUDIO_IMAGE_TAG:-latest-amd64}
    restart: unless-stopped
    ports:
      - "127.0.0.1:${BISTUDIO_STUDIO_PORT:-3000}:3000"
      # Local runtime child processes inside this container (20-port pool).
      - "127.0.0.1:4310-4329:4310-4329"
    env_file: [.env]
    environment:
      BISTUDIO_ENV: dev
      BISTUDIO_ADMIN_PASSWORD: ${BISTUDIO_ADMIN_PASSWORD:?set BISTUDIO_ADMIN_PASSWORD in .env}
      BISTUDIO_SESSION_SECRET: ${BISTUDIO_SESSION_SECRET:?set BISTUDIO_SESSION_SECRET in .env}
      BISTUDIO_SECRET_KEY: ${BISTUDIO_SECRET_KEY:?set BISTUDIO_SECRET_KEY in .env}
      BISTUDIO_DATABASE_URL: postgresql://bistudio:${BISTUDIO_POSTGRES_PASSWORD:?set BISTUDIO_POSTGRES_PASSWORD in .env}@postgres:5432/bistudio
      BISTUDIO_DATA_DIR: /data
      BISTUDIO_RUNTIME_DATA_DIR: /runtime-data
      BISTUDIO_RUNTIME_DRIVER: local
      BISTUDIO_RUNTIME_BIND_HOST: 0.0.0.0
      BISTUDIO_RUNTIME_PORT_START: "4310"
      BISTUDIO_RUNTIME_PORT_COUNT: "20"
      BISTUDIO_PUBLIC_HOST: ${BISTUDIO_PUBLIC_HOST:-localhost}
      BISTUDIO_PUBLIC_URL: ${BISTUDIO_PUBLIC_URL:-http://localhost:3000}
      BISTUDIO_TIMEZONE: ${BISTUDIO_TIMEZONE:-Asia/Jakarta}
      BISTUDIO_SCHEDULER_ENABLED: ${BISTUDIO_SCHEDULER_ENABLED:-true}
    volumes:
      - bistudio-data:/data
      - bistudio-runtime-data:/runtime-data
    depends_on:
      postgres:
        condition: service_healthy
    healthcheck:
      test: ["CMD-SHELL", "curl -fsS http://127.0.0.1:3000/api/health > /dev/null || exit 1"]
      interval: 15s
      timeout: 8s
      retries: 6
      start_period: 35s
    networks: [bistudio-net]

  postgres:
    image: postgres:16-alpine
    restart: unless-stopped
    environment:
      POSTGRES_USER: bistudio
      POSTGRES_PASSWORD: ${BISTUDIO_POSTGRES_PASSWORD:?set BISTUDIO_POSTGRES_PASSWORD in .env}
      POSTGRES_DB: bistudio
      POSTGRES_INITDB_ARGS: "--auth-host=scram-sha-256"
    volumes:
      - bistudio-pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U bistudio -d bistudio"]
      interval: 5s
      timeout: 5s
      retries: 12
      start_period: 10s
    networks: [bistudio-net]

volumes:
  bistudio-data: {name: bistudio-data}
  bistudio-runtime-data: {name: bistudio-runtime-data}
  bistudio-pgdata: {name: bistudio-pgdata}
networks:
  bistudio-net: {name: bistudio-net}
```

- **Only Studio + Postgres.** No `runtime-image` service, no `--profile runtime`, no Docker socket
  mount, no extra env file to fetch.
- **Runtime pool:** host loopback `4310-4329` → 20 concurrent live runtimes by default. For more,
  widen **both** the published range here and `BISTUDIO_RUNTIME_PORT_COUNT` (max 300).
- **Loopback only.** Never publish `3000` or `4310-4329` on a public interface.

### Step 3 — Pull and start

```bash
docker compose pull          # one bi-studio image + postgres
docker compose up -d         # Studio starts runtimes on demand inside the same container
curl -fsS http://127.0.0.1:3000/api/health   # {"ok":true}
```

- First boot takes ~20–40 s: it creates the databases and seeds **2 datasets + 10 sample dashboards**.
- `docker compose ps` should show `studio` and `postgres` healthy. No runtime container is created.
- Running the source-repo dev stack on the same machine? Stop it first — both use the `bi-studio`
  project and ports `3000` / `4310-4329`.
- Optional extras (append to `.env`): `BISTUDIO_STUDIO_PORT`, `BISTUDIO_PUBLIC_URL`,
  `BISTUDIO_TIMEZONE`, `BISTUDIO_SCHEDULER_ENABLED`; for AI only: `AI_PROVIDER`, `AI_MODEL`,
  `AI_API_KEY` (or provider-specific variants). Delivery (`BISTUDIO_SMTP_*`,
  `BISTUDIO_SLACK_WEBHOOK_URL`) and `BISTUDIO_EMBED_ALLOWED_ORIGINS` are env-only too.

### Step 4 — Get the admin password

Read the generated password locally:

```bash
grep '^BISTUDIO_ADMIN_PASSWORD=' ~/bi-studio/.env
```

The built-in user is **`admin`**; there are no default credentials. Never paste the password into
tickets or chat. First boot seeds **2 datasets + 10 sample dashboards**; opening a sample, editing
its layout, running its SQL and viewing it need **no AI provider**.

### Step 5 — Open Studio on port 3000

Open **http://localhost:3000** and sign in as **`admin`** with the password from Step 4.

- First boot lands on the workspace with ten samples ready; no AI key is needed for the samples,
  editing, SQL or viewer.
- **Done.** To stop: `docker compose down` (keeps data) or `docker compose down -v` (deletes the
  `bistudio-*` volumes — back up first).

**Optional — launch a live dashboard:** open **Finance · Margin review** → **Launch runtime** →
**Open live** (`http://localhost:4310`), then check:

```bash
curl -fsS http://127.0.0.1:4310/healthz
```

Runtimes are local child processes **inside the same `bi-studio` container**; the next live
dashboard takes `4311`, up to `4329`. Start, stop, restart or read logs in **Server health →
Runtimes**. No separate runtime container is created, and no Docker socket is mounted.

### Windows (PowerShell) — the same 5 steps

Use **Windows 10/11** with **Docker Desktop** running in **Linux containers** mode (WSL 2 backend —
the Docker Desktop default). Open **PowerShell** (normal user; no admin needed) and paste each block.
No bash, `openssl` or Node is required. The same single image and Compose block are used.

**1. Create the folder and `.env`**

```powershell
$dir = Join-Path $HOME 'bi-studio'
New-Item -ItemType Directory -Force -Path $dir | Out-Null
Set-Location $dir
$rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
function New-RandomHex([int]$n) {
  $b = New-Object byte[] $n
  $rng.GetBytes($b)
  -join ($b | ForEach-Object { $_.ToString('x2') })
}
function New-RandomBase64([int]$n) {
  $b = New-Object byte[] $n
  $rng.GetBytes($b)
  [Convert]::ToBase64String($b)
}
$lines = @(
  'BISTUDIO_IMAGE_TAG=latest-amd64'
  "BISTUDIO_ADMIN_PASSWORD=$(New-RandomHex 24)"
  "BISTUDIO_SESSION_SECRET=$(New-RandomHex 32)"
  "BISTUDIO_SECRET_KEY=$(New-RandomBase64 32)"
  "BISTUDIO_POSTGRES_PASSWORD=$(New-RandomHex 24)"
)
[System.IO.File]::WriteAllText((Join-Path $dir '.env'), (($lines -join "`n") + "`n"))
$rng.Dispose()
```

This writes random secrets straight into `%USERPROFILE%\bi-studio\.env` without printing them.
`latest-amd64` is right for Intel/AMD64 Windows; on **Windows on ARM** change it to `latest-arm64`.
Keep `.env` private — never commit or share it.

**2. Create `docker-compose.yml`**

```powershell
$dir = Join-Path $HOME 'bi-studio'
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
$res = Invoke-WebRequest -UseBasicParsing -UserAgent 'bi-studio-quickstart' -Headers @{ Accept = 'application/vnd.github.raw+json' } -Uri 'https://api.github.com/repos/suryandi-wijaya/bi-studio-docs/readme'
$readme = if ($res.Content -is [byte[]]) { [System.Text.Encoding]::UTF8.GetString($res.Content) } else { [string]$res.Content }
$yaml = [regex]::Match($readme, '(?s)```yaml\r?\n(.*?)\r?\n```').Groups[1].Value
if (-not $yaml) { throw 'Could not find the compose block in the README. Copy it from Step 2 above instead.' }
[System.IO.File]::WriteAllText((Join-Path $dir 'docker-compose.yml'), ($yaml -replace "`r`n", "`n") + "`n")
```

This fetches the canonical Compose block from this README (via GitHub's public readme API) and saves
it as `docker-compose.yml` — no editing needed. If the API is unavailable or rate-limited:
`notepad "$dir\docker-compose.yml"`, paste the YAML from **Step 2** above, save.

**3. Pull and start**

```powershell
Set-Location (Join-Path $HOME 'bi-studio')
docker compose pull
docker compose up -d
curl.exe -fsS http://127.0.0.1:3000/api/health
```

Expect `{"ok":true}` after ~20–40 s. Docker Desktop then shows the Studio + Postgres containers
only — no runtime container and no Docker socket mount.

**4. Get the admin password**

Read the generated password locally (built-in user: **`admin`**):

```powershell
$envFile = Join-Path (Join-Path $HOME 'bi-studio') '.env'
(Select-String -Path $envFile -Pattern '^BISTUDIO_ADMIN_PASSWORD=').Line -replace '^BISTUDIO_ADMIN_PASSWORD=',''
```

**5. Open Studio on port 3000**

Open **http://localhost:3000** and sign in as **`admin`** with the password from Step 4. First boot
lands on the workspace with ten samples ready; no AI key is needed.

**Optional — launch a live dashboard:** open **Finance · Margin review** → **Launch runtime** →
**Open live** (`http://localhost:4310`):

```powershell
curl.exe -fsS http://127.0.0.1:4310/healthz
```

- Runtimes are local child processes inside the Studio container; the next one uses `4311`, up to
  `4329`. Start/stop/read logs in **Server health → Runtimes**. Runtime ports stay loopback
  `4310-4329`; never publish them on a public interface.
- **Docker Desktop must be in Linux containers mode.** If it is not, right-click the Docker tray
  icon → **Switch to Linux containers**. If port 3000 is busy (or the source-repo dev stack is
  running — both use project `bi-studio`), stop it first or append `BISTUDIO_STUDIO_PORT=3001` and
  `BISTUDIO_PUBLIC_URL=http://localhost:3001` to `.env` and open `http://localhost:3001`.
- **Stop:** `Set-Location (Join-Path $HOME 'bi-studio'); docker compose down` (keeps data) or
  `docker compose down -v` (deletes the `bistudio-*` volumes — back up first).

**No AI?** Everything in the ten samples, viewer, design/query editing, SQL, runtimes, refresh,
export, share and delivery management works without a provider. **Build with AI**, **AI refine** and
**AI evaluation** need a real provider (Settings → Default AI in dev, or env).

**First ten minutes:** **Finance · Margin review** → **Edit layout** → select a KPI → **Queries** →
run its SQL → **Data → Northstar Commerce → Semantic context** → add a successor under **Users &
roles** → run the handover test below.

## Why a handover problem?

Building a dashboard with AI is easy in 2026. The hard part is the Monday after the person who built
it resigns. A prompt is not a handover:

- The successor must **change a metric, filter or chart** without the builder's laptop.
- They must **read the SQL** and know which definition is authoritative.
- They must **get access**, refresh data, restart a runtime and prove a human reviewed it.
- They must **recover** a bad change or a lost host from backups + image tag/digest + `.env`.

bi/studio keeps the AI result as a normal, editable BI artifact — a **design layer** and a **query
layer** over a data snapshot, with a managed runtime on top. AI accelerates the first draft; it is
not the only place the dashboard exists.

## Two editable layers

![Design layer — canvas, blocks, inspector](screenshots/light-design-layer.png)

**Design layer — look and wording**

- **Edit layout** opens a 12-column canvas; pick blocks (KPI, line, area, bar, donut, funnel, table).
- Drag/resize, then edit title, subtitle, query binding, format and options in the **Inspector**.
- **Layers** manages blocks; **Preview** and autosave keep changes safe; **90 s single-editor lock**
  prevents two people overwriting each other.
- Optional **AI refine** can be reviewed and undone. Editing never needs an AI key.

![Query layer — named read-only SQL with live results](screenshots/light-query-layer.png)

**Query layer — where the numbers come from**

- Each dashboard owns named, **read-only SQL modules**; every block is bound to one of them.
- **Queries / Query Studio** shows the description, blocks using it, the SQL, a read-only
  single-statement guard, a row cap and a live result preview.
- Edit/run a query, inspect the schema, add one or rebind a block's field.
- *“How is this calculated?”* is answered by plain SQL — not a chat transcript.

| Successor needs to… | Go to |
|---|---|
| Change a title, chart, format, layout or add a block | **Edit layout** → canvas / Layers / Inspector |
| Change a definition/filter or read the exact SQL | **Queries / Query Studio** → run + preview |
| Understand a business definition or verified example | **Data → dataset → Semantic context** |
| Know whether a human reviewed it | Viewer **Verify** → **Verified** badge |
| Refresh data or inspect refresh history | **Data → Source & refresh**; viewer **Refresh** |
| Get access without the builder's account | **Users & roles**: roles, report/dataset grants, folder-scoped connections |
| Run, restart or watch a dashboard | **Server health → Runtimes**; **Open live**; logs |
| Deliver or embed | **Export** (PNG/print/CSV), **Deliver** (digests/KPI alerts), **Share** |
| Recover a bad change or lost host | Volume backups + image tag/digest + `.env` secrets |

AI-built and code+SQL dashboards keep the same layers. The ten seeded samples are a safe place to
practise a handover without any AI key.

## The handover test

A handover is complete when a **second named admin** can do all of this without the departing
builder, their laptop, chat history or AI key:

1. **Sign in with their own account** (an Admin created it under **Users & roles**).
2. **Unset the AI key** — samples, dashboards, runtimes, exports and shares still work; Build with
   AI / AI refine / AI evaluation are disabled (expected).
3. **Edit layout** → change title/format/block → Preview → save; the viewer reflects it.
4. **Queries → Query Studio** → read SQL, run, change a filter, run again; bound blocks update.
5. **Data → Semantic context** → read/edit instructions, metrics, verified examples; Verified clears.
6. **Re-evaluate and Verify** (evaluation needs a provider; the checklist records who/when/spec
   hash/context version).
7. **Refresh data, start the runtime, Export, create a Share link**; back up volumes + `.env`, restore
   on a clean host, disable the builder's account.

If any step needs the builder, the handover is not finished.

## Feature highlights

- **Ten SQL-authored samples across departments** — Finance, Operations, Merchandising, CRM, Customer
  Success, Revenue Operations + four original views; deterministic Highlights, no AI needed.
  ![Library with ten samples](screenshots/light-library.png)
- **Optional Build with AI** — OpenAI, DeepSeek, Anthropic, Gemini, Ollama or any OpenAI-compatible
  endpoint; no demo AI. Inspectable build trace with generated SQL, validation/repair and context/
  model metadata; AI refine with undo.
- **Design + query layers** — canvas, Inspector, Layers, autosave, 90 s single-editor lock, named
  read-only SQL modules, Query Studio, schema browser, SQL playground, row caps.
- **Semantic context & Verified** — per dataset: instructions, metrics/dimensions with validated
  expressions, glossary, verified question→SQL examples; bounded injection into builds; evaluation
  runs; human Verify checklist (who/when/spec hash/context version/model/eval run). Changes clear
  Verified.
  ![Semantic context](screenshots/light-semantic-context.png)
  ![Verified view](screenshots/light-verified-view.png)
- **Freshness & connectors** — snapshots from PostgreSQL, MySQL/MariaDB, SQL Server, Google BigQuery,
  SQLite, Snowflake, Databricks and Amazon Redshift; **Refresh now** or daily/weekly schedule,
  history, atomic snapshot swap + rollback, stale status.
- **Delivery** — PNG, chrome-less print/PDF, server-generated CSV from table blocks (read-only
  re-run, row cap, RFC 4180 + BOM, formula neutralisation); email/Slack digests and KPI threshold
  alerts with preview/send-now/pause/run history (dev, env-only transports, internal recipients).
- **Share & embed** — expiring/revocable read-only links; hashed tokens; `/s/<token>` cookie-free
  view; `/embed/<token>` origin-allowlisted via `BISTUDIO_EMBED_ALLOWED_ORIGINS`; noindex/no-store/
  no-referrer; audit events.
- **People & access** — Admin (locked full access), Developer (dev authoring), Test (read-only),
  Operations (health + dev runtimes); custom roles with menus and report/dataset grants; role cannot
  exceed base; folder-scoped connections; AI-per-folder routing; scrypt passwords; signed 12 h
  sessions; session-version revocation; rate limits.
  ![Users and roles](screenshots/light-users-roles.png)
- **Runtimes & health** — one local runtime per dashboard inside the Studio container on loopback
  `4310-4329`; Server health → Runtimes shows driver, pid, port, uptime, restarts, logs and
  start/stop/restart. Optional Docker driver for host development adds per-runtime containers
  (`bistudio.managed=true`, CapDrop ALL, no-new-privileges, 512 MB / 1.5 CPU / 256 pids,
  snapshot-only read-only mount). Server health `/health` checks, observability charts
  (15m/1h/6h/24h), Material 3 dark/light UI, accents, mobile drawer, in-app Help.
  ![Marketing report](screenshots/light-marketing-report.png)

## Operations

Commands assume `~/bi-studio` (where the Compose file + `.env` live). **Never paste secrets into
tickets, chat or git.**

- **Upgrade/rollback** — set `BISTUDIO_IMAGE_TAG` to a new/previous `v<version>-<arch>` (or digest),
  `docker compose pull`, `docker compose up -d`. One image contains Studio + runtime; no separate
  runtime pull. Local runtimes stop with the recreated Studio container — restart from **Server
  health → Runtimes** or **Launch runtime**. Data volumes survive. Take a backup first. 0.2.1 is the
  current single-image release; 0.2.0 was the first, but its registry manifests are unavailable
  (see Release 0.2.1), so only `v0.2.1-<arch>` is a working rollback target. 0.1.0 was a legacy
  two-image release and has been removed from GHCR.
- **Volumes** — `bistudio-data` (SQLite control DB, dataset snapshots, uploads, refresh
  metadata); `bistudio-runtime-data` (runtime specs/snapshots + logs); `bistudio-pgdata`
  (Postgres website settings, AI form + encrypted key records). Keep `.env`/`BISTUDIO_SECRET_KEY`
  **separate from backups**.
- **Back up** (stop Studio for a quiet copy):

  ```bash
  mkdir -p backups && chmod 700 backups
  docker compose stop studio
  docker run --rm -v bistudio-data:/src:ro -v "$PWD/backups":/out alpine tar czf /out/bistudio-data-$(date +%F).tgz -C /src .
  docker run --rm -v bistudio-runtime-data:/src:ro -v "$PWD/backups":/out alpine tar czf /out/bistudio-runtime-data-$(date +%F).tgz -C /src .
  docker compose exec -T postgres pg_dump -U bistudio bistudio > "backups/bistudio-pg-$(date +%F).sql"
  docker compose start studio
  ```

- **Restore** — on a clean host with the **same image tag** and backed-up `.env`: create the fresh
  stack, `docker compose up -d postgres`, stop Studio, restore both volume archives + the Postgres
  dump (`psql -U bistudio -d bistudio < backups/...sql`), then `docker compose up -d`. Test the
  restore before you need it.
- **Troubleshooting** — check `docker compose ps`, `docker compose logs --tail=200 studio`, and
  **Server health → Runtimes → Logs**. Missing `.env` → recreate it. Runtime won't start → check
  `4310-4329` are free/published and that `BISTUDIO_RUNTIME_PORT_START`/`BISTUDIO_RUNTIME_PORT_COUNT`
  match the published range. Pool full → stop an old runtime or widen **both** range and count (max
  300). Port 3000 busy → set `BISTUDIO_STUDIO_PORT` + `BISTUDIO_PUBLIC_URL`. No admin left → restore
  a backup or reset the data volumes (destroys control data; no env backdoor).
- **Read-only portal** — same image with `BISTUDIO_ENV=prd` (or `test`): authenticated read-only
  reports/data; authoring, settings, runtime/upload/AI APIs return 403/redirects; runtime ports are
  not published and runtimes are not started. Use **own volumes/database and no AI env**; never
  reuse dev volumes. No automated dev→prd content promotion in 0.2.1.
- **Uninstall/reset** — `docker compose down` keeps volumes; `docker compose down -v` deletes the
  `bistudio-*` volumes (all data — back up first). Local runtime processes stop with the Studio
  container; there are no managed runtime containers to remove.
- **Limits** — role-level single workspace; snapshots + full refresh only; guardrailed read-only SQL
  without a hard execution-time cap; single-image runtimes have no per-runtime container or
  memory/CPU/PID limit; 20 concurrent live runtimes by default; in-flight builds are not a durable
  queue; stateless 12 h sessions; delivery recipients internal only; no scheduled refresh in test/prd.

## Security and runtime isolation

- **No default or demo credentials.** `admin` is bootstrapped only while the users table is empty,
  from `BISTUDIO_ADMIN_PASSWORD` in your private `.env` (generated above). Nothing in this page or
  the image is a usable credential.
- **Published image is credential-audited.** Release candidates and the pulled public image are
  scanned for env/key/DB files, token patterns, local secret values and secret env/labels/history; a
  finding blocks the push. Evidence: [Release 0.2.1](#release-021).
- **AI keys are optional, encrypted and write-only** — AES-256-GCM at rest, bound to provider + base
  URL, never returned (not even last-4), never sent to runtimes; removing the key disables only AI
  features. `BISTUDIO_SECRET_KEY` is the master key; DB backup + key together can decrypt saved keys.
- **Other secrets you protect** — `BISTUDIO_ADMIN_PASSWORD` (first-run only),
  `BISTUDIO_SESSION_SECRET` (signs 12 h cookies; rotate to revoke all sessions),
  `BISTUDIO_POSTGRES_PASSWORD` (internal Postgres, no host port). DB connection credentials are
  encrypted at rest and never sent to runtimes; SMTP/Slack secrets are env-only, never in the DB.
- **This repo is credential-free** — one README, 8 light screenshots and a `.gitignore`; no env
  files, scripts or app config; screenshots are curated (no settings/credential screens); docs are
  scanned against local `.env` values and token/private-key patterns before publishing.
- **Runtime isolation — read this before exposing anything** —
  - Default single-image stack: **no Docker socket**; only loopback ports published.
  - Local runtime child processes get an explicit **non-secret env allowlist** (no AI keys, admin
    password, session/master key, DB URL or Postgres password).
  - But they share Studio's **container/process namespace and filesystem under the same UID**, with
    **no per-runtime container, capability drop or memory/CPU/PID cap**. Treat the runtime SQL/spec
    path as guardrailed, not a hard sandbox.
  - Never expose the dev stack publicly; put TLS + a reverse proxy in front for remote access, and
    set `BISTUDIO_COOKIE_SECURE=1` for HTTPS.
  - Stronger isolation: optional **Docker driver** on a dev host — runtime container mounts only its
    snapshot read-only, CapDrop ALL, no-new-privileges, 512 MB / 1.5 CPU / 256 pids, no socket/
    control DB/AI key/DB URL. It uses the host Docker socket, so dev-only; not needed for this
    single-image quick start.
  - `prd`/`test` are read-only authenticated portals with their own data and no AI keys; do not
    publish runtime ports for them. Postgres is internal-only (not TLS on the Compose network).
- **Limits of the model** — no SSO/MFA, per-user grants, self-service reset or per-user audit log;
  stateless sessions; in-memory rate limits; guardrailed SQL without a hard direct-SQL execution-time
  cap (grant datasets to roles you trust); single-image local runtimes are not a sandbox;
  vendor-maintained source; no independent third-party audit claimed. Report vulnerabilities via a
  GitHub issue on `suryandi-wijaya/bi-studio-docs` **without** secrets or personal data.

## Release 0.2.1

Published 2026-12-29 from private source commit
`040aae844818f924d20990b88032417f1463d993` via the manual **Publish GHCR (manual)** workflow:
[run 52556834150](https://github.com/suryandi-wijaya/bi-studio/actions/runs/52556834150) — **success**.

**Maintenance rebuild of 0.2.0.** No feature, behaviour, data or configuration changes; the app now
reports **0.2.1** (Server health / engine and root package metadata). Single-image mode is unchanged:
one `bi-studio` image contains Studio + the embedded runtime; no runtime image, no Docker socket.

> **0.2.0 is unavailable — do not roll back to it.** Its child manifests were removed from GHCR on
> 27 December 2026 during registry cleanup; the `v0.2.0-*` tags still resolve to an index, but pulls
> fail with `MANIFEST_UNKNOWN`. Per owner decision 0.2.0 was **not restored**. Use **0.2.1** and
> newer. The legacy 0.1.0 two-image images were also removed from GHCR.

Per-architecture tags only (no multi-arch `latest`/`v0.2.1`). `latest-<arch>` moves; `v0.2.1-<arch>`
is immutable — pin a tag/digest for rollback.

| Image | Arch | Immutable tag | Moving tag | Digest |
|---|---|---|---|---|
| `ghcr.io/suryandi-wijaya/bi-studio` | amd64 | `v0.2.1-amd64` | `latest-amd64` | `sha256:68a58845706fed64c6b62901a65932be6af00131cc4a82dc7ebab9dd0279e613` |
| `ghcr.io/suryandi-wijaya/bi-studio` | arm64 | `v0.2.1-arm64` | `latest-arm64` | `sha256:786958fdc2ee11af4dbe53f4fa2078c3fa1251ce0d3e38d63e9788d08e40e769` |

**What the image includes:** Studio, the runtime production build (`/app/apps/runtime`), and the
seeded sample data; provenance + SBOM attestations. Studio starts runtimes with
`BISTUDIO_RUNTIME_DRIVER=local` on the published loopback pool — no runtime image, no
`--profile runtime`, no Docker socket.

**Gates & evidence**

- **Verify:** repo credential audit · `npm audit --omit=dev` · spec-check **27/170/184** · typecheck ·
  unit **119/119** · production build runtime+Studio · version **0.2.1** (APP_VERSION = package.json).
- **Build & audit:** 2 jobs (Studio amd64 + arm64) → candidate with embedded runtime → credential
  audit **before push** → push with provenance + SBOM → `audit-image-secrets` OK for both candidates
  and the pulled amd64 image.
- **Publish smoke (amd64, ephemeral random credentials):** `/api/health` `{"ok":true}` · embedded
  runtime build present · **no Docker socket mounted** · admin login HTTP 200 · Finance runtime
  started **inside the Studio container** · `/healthz` on loopback `14310`
  `{"ok":true,"id":"dsh_finance_margin","queries":6,"widgets":9}` · Finance viewer HTTP 200 · stop
  HTTP 200.
- **Public & anonymous:** package **public** · anonymous GHCR manifests/children 200 for all 2.1
  tags · anonymous `docker pull ghcr.io/suryandi-wijaya/bi-studio:v0.2.1-arm64` with an empty Docker
  config succeeded.
- **Quick start verified** (arm64, fresh volumes, image pulled from GHCR; alternate loopback ports so
  a local dev stack was untouched): `/api/health` `{"ok":true}`; login 200; **10 dashboards**;
  Finance runtime → driver `local`, port `4410`; `/healthz`
  `{"ok":true,"id":"dsh_finance_margin","queries":6,"widgets":9}`; viewer 200; Open live `/` 200;
  stop 200; stack + volumes removed.
- **Docs audit:** one README, 8 light screenshots and a `.gitignore`; no env files, scripts or app
  config. Scan against actual local `.env`: 4 values compared, none present; 1 text + 8 images clean;
  link/anchor checks clean.
- **Accepted gaps:** publish smoke runs on amd64; arm64 is built/audited and verified locally with
  the anonymous-pulled image. Full Chrome E2E was not rerun (no application code changed since
  0.2.0). The image audit's filename rules do not yet name `.p8`/`.ppk`/`key.properties` (PEM key
  content is still scanned) — a later audit hardening, not a 0.2.1 change. No automated GHCR cleanup
  guard was added; **never delete untagged image/attestation children while an index references
  them**.

**Verify a pull:** `docker buildx imagetools inspect ghcr.io/suryandi-wijaya/bi-studio:v0.2.1-arm64`;
`docker image inspect … --format '{{json .Config.Env}}'` should show only runtime basics.

**Upgrade / rollback:** pin `v0.2.1-<arch>` (or its digest) before upgrading. Studio is recreated by
`docker compose up -d`; local runtimes stop with it and can be restarted from Server health →
Runtimes. Never cross-pull architectures (`v0.2.1-arm64` ≠ `v0.2.1-amd64`). **0.2.0 is not a
rollback target** (unavailable, above); a bad 0.2.1 release should be replaced by a new patch, with
`latest-*` moved deliberately.

**0.2.1 includes** the same features as 0.2.0: single-image mode (embedded runtime, local runtime
child processes, bounded loopback port pool, no runtime image / no Docker socket); ten SQL-authored
samples across departments; optional Build with AI (no demo AI, inspectable traces); design layer;
query layer; semantic context + Verified; freshness + connectors; export/digests/KPI alerts;
share/embed; roles/custom roles/folder-scoped access; Server health + runtimes; Material 3
light/dark UI; credential-audited GHCR release and this handover guide.

### Previous release — 0.2.0 (unavailable)

Published 2026-12-26 from source `57b785cc86c1704f05daa038a7e8f9f1000a4059` via
[run 51958668486](https://github.com/suryandi-wijaya/bi-studio/actions/runs/51958668486); first
single-image release. Its amd64 digest was
`sha256:017b9c76d95a30717a44672f02a55aaa517f6e9b8c0ef792e53e4924f852814f` and arm64
`sha256:b94432e75890b510c67c0b77d4d7768cd2ebb1133ee3122513c55eab5cd32fbb` — those children are
deleted; pulls fail. It is kept as history only, not as a rollback target. The earlier 0.1.0
two-image release (`bi-studio` + `bi-studio-runtime`) has been removed from GHCR.
