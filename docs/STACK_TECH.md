# STACK_TECH.md — Stack tecnológico de NightOwl

> Detalle de cada herramienta, versión, rol exacto, esquema de datos políglota, variables de entorno y arquitectura de `docker-compose.yml`. Cualquier tecnología no listada en §1 está **prohibida** sin un ADR aprobado en `DECISIONS.md`.

---

## 1. Inventario del stack

| Capa | Tecnología | Versión recomendada | Rol exacto en NightOwl |
|---|---|---|---|
| Backend central | Node.js | 24 LTS | Runtime de `nightowl-api` con ES Modules |
| | Express.js | 5.x | Enrutamiento HTTP, middlewares, servir dashboard estático |
| | TypeScript | 5.x (`strict: true`) | Tipado estricto de dominio, contratos y DTOs |
| Motor de escaneo | Python | 3.13 | `nightowl-scanner`: verificación, auditorías HTTP/TLS/fugas, orquestación de `owlprobe` |
| | C++ | C++20 (GCC 13+), build con CMake 3.28+ | `owlprobe`: TCP *connect* concurrente con `epoll` y muestreo de latencia |
| Persistencia | PostgreSQL + PL/pgSQL | 17 | Estado transaccional, cola de trabajos, triggers de salud, outbox, base del n8n |
| | MongoDB | 8.0 | Reportes crudos (`scan_reports`) y auditoría IA (`ai_generations`) |
| | Qdrant | 1.x (tag exacto fijado en Fase 0, tarea `INF-06`) | Colección vectorial `nightowl_kb` para RAG |
| IA y automatización | n8n | Imagen oficial `n8nio/n8n` (tag exacto fijado en `INF-06`) | Cron de escaneos, alertas, digest y reportes |
| | Google Gemini API | `GEMINI_MODEL` (Flash estable vigente, p. ej. `gemini-2.5-flash`), `GEMINI_EMBEDDING_MODEL=gemini-embedding-001` | Resúmenes ejecutivos, pasos de mitigación, embeddings |
| | Telegram Bot API | API HTTP oficial | Alertas `critical` en tiempo real |
| | Google Sheets API | v4 | Registro histórico mensual |
| Frontend | HTML5 + CSS3 | — | Estructura semántica y estilos base con *custom properties* |
| | Tailwind CSS | 4.x (`@tailwindcss/cli`) | Utilidades, modo claro/oscuro, diseño responsivo |
| | JavaScript | ES2023, ES Modules nativos | Lógica del dashboard, `fetch`, gráficas SVG nativas |
| DevOps | Docker Engine + Docker Compose | Compose v2 (especificación Compose) | Orquestación local y despliegue |
| | Git + GitHub | — | Versionado, PRs, GitHub Actions (CI), Dependabot |
| Testing de API | Bruno | Última estable + `@usebruno/cli` | Colección versionada `bruno/nightowl` ejecutable en CI |
| | Insomnia | Última estable | Exportación equivalente `insomnia/nightowl.json` |

### 1.1 Dependencias por servicio (librerías, no tecnologías nuevas)

| Servicio | Dependencias de producción | Pruebas |
|---|---|---|
| `nightowl-api` | `express`, `zod`, `jsonwebtoken`, `bcrypt`, `helmet`, `cors`, `express-rate-limit`, `cookie-parser`, `pg`, `mongodb`, `@qdrant/js-client-rest`, `@google/genai`, `pino` | `node:test` (runner nativo), `tsx` para ejecución TS en dev |
| `nightowl-scanner` | `fastapi`, `uvicorn`, `pydantic`, `httpx`, `dnspython` (TXT y resolución controlada) | `unittest` (stdlib) |
| `owlprobe` | Solo biblioteca estándar C++20 y POSIX (`sys/epoll.h`, `netinet/in.h`); parser JSON propio mínimo | CTest |
| `apps/web` | Ninguna en runtime; `@tailwindcss/cli` solo en build | Bruno (flujos de API que consume) |

> **No se usan:** ORMs, React, Kubernetes, Redis, brokers de mensajes, librerías de gráficos (las gráficas son SVG generado con JS), Nginx (Express sirve los estáticos).

---

## 2. Rol detallado por herramienta

### 2.1 Node.js + Express + TypeScript (`nightowl-api`)
- Capas por módulo: `*.routes.ts` → `*.controller.ts` → `*.service.ts` → `*.repository.ts`.
- `pg.Pool` (máx. 10 conexiones) con rol `nightowl_app`; las operaciones críticas se hacen vía funciones PL/pgSQL (`SELECT core.fn_enqueue_scan(...)`).
- Procesos en segundo plano dentro del mismo proceso Node: `scans/dispatcher.ts` (5 s), `scans/reaper.ts` (60 s, invoca `fn_expire_stale_scans`), `events/outbox.dispatcher.ts` (10 s), cola en memoria de enriquecimiento IA con concurrencia 2.
- HTTPS nativo (`node:https`) cuando `NODE_ENV=production` usando `TLS_CERT_PATH` y `TLS_KEY_PATH`.

### 2.2 Python (`nightowl-scanner`)
- FastAPI con un único *worker* `uvicorn` y `asyncio.Semaphore(SCAN_MAX_CONCURRENCY)`.
- `httpx.AsyncClient` con transporte que conecta a la **IP validada** y envía `Host`/SNI del dominio (IP *pinning*).
- TLS: `ssl` de la stdlib para handshake, versión negociada, `notAfter`, SAN y prueba de protocolos < 1.2.
- `asyncio.create_subprocess_exec` para `owlprobe` (nunca `shell=True`).

### 2.3 C++ (`owlprobe`)
- Sockets no bloqueantes + `epoll`, `connect()` con timeout por puerto; estado `open` (conecta), `closed` (RST/`ECONNREFUSED`), `filtered` (timeout).
- Latencia: N muestras de tiempo de establecimiento TCP al puerto 443 (o primer puerto abierto), calcula p50/p95.
- `ip_policy.cpp` replica la lista de rangos prohibidos de `SECURITY.md` §5.2 (defensa en profundidad).
- Compilado estático con `-O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 -fPIE -pie -Wl,-z,relro,-z,now`.

### 2.4 PostgreSQL (PL/pgSQL)
Esquema `core`. Fuente de verdad de usuarios, activos, reglas, trabajos y hallazgos. Ver §4.1.

### 2.5 MongoDB
Base `nightowl_raw`. Documentos voluminosos y heterogéneos. Ver §4.2.

### 2.6 Qdrant
Colección `nightowl_kb`. Ver §4.3.

### 2.7 n8n
Persiste en PostgreSQL (base `n8n`, usuario `n8n_user`). Credenciales cifradas con `N8N_ENCRYPTION_KEY`. Flujos:

| ID | Disparador | Acción |
|---|---|---|
| `wf-01-scheduled-scans` | Cron cada 15 min | `GET /api/v1/assets?due=true` → `POST /api/v1/scans` por activo |
| `wf-02-critical-alerts` | Webhook `/webhook/nightowl-events` | Verifica HMAC → filtra `severity=critical` o `finding.escalated` a `critical` o `scan.failed` repetido → Telegram |
| `wf-03-daily-digest` | Cron diario 08:00 (`GENERIC_TIMEZONE`) | Hallazgos `high` abiertos de las últimas 24 h → mensaje Telegram agrupado |
| `wf-04-monthly-sheets` | Cron día 1, 06:00 | `GET /api/v1/reports/monthly` → *append* en hoja `YYYY-MM` de `GOOGLE_SHEETS_ID` |

### 2.8 Gemini
- Embeddings: `gemini-embedding-001`, dimensión 768 (`EMBEDDING_DIM`), `taskType` `RETRIEVAL_DOCUMENT` en ingesta y `RETRIEVAL_QUERY` en consulta.
- Generación: temperatura 0.2, `responseMimeType: application/json`, máx. 1 024 tokens de salida, timeout 20 s.

### 2.9 Frontend
- Páginas: `login.html`, `index.html` (dashboard), `assets.html`, `findings.html`, `scan.html`.
- Recursos de marca (`assets/`): `favicon.ico` (multi-resolución: `16`, `32`, `48`, `64` y `256` px) y 4 lockups PNG (`nightowl-logo-horizontal-day.png`, `nightowl-logo-horizontal-night.png`, `nightowl-logo-vertical-day.png`, `nightowl-logo-vertical-night.png`).
- **Paleta oficial — Obsidian Amethyst** (sin tonos azules ni dorados en la marca para evitar colisión con el estado `degraded`):

| Token | Modo Noche (`dark`) | Modo Día (`light`) | Uso |
|---|---|---|---|
| `--bg-base` | `#0E0918` (Obsidian Purple) | `#FAF9FC` (Alabaster Violet) | Lienzo principal y fondo del logo |
| `--bg-surface` | `#171126` | `#FFFFFF` | Paneles, tarjetas y modales |
| `--bg-elevated` | `#221938` | `#F3EFFA` | Hover y cabeceras de tabla |
| `--border-subtle` | `#2E224A` | `#E4DFF0` | Divisores y contornos |
| `--text-primary` | `#F8F7FC` | `#1C1030` (Sovereign Plum) | Texto principal, contorno del búho y `"Night"` |
| `--text-muted` | `#A79BBF` | `#5B4E75` | Metadatos y subtítulos |
| `--brand-accent` | `#A855F7` (Luminous Amethyst) | `#7C3AED` (Royal Violet) | Antifaz/pico del búho, `"Owl"`, CTAs y foco |
| `--brand-soft` | `#C084FC` | `#6D28D9` | Hover de marca y enlaces |
| `--status-healthy` | `#10B981` | `#059669` | Estado saludable (`healthy`, WCAG AA+) |
| `--status-degraded` | `#F59E0B` | `#D97706` | Advertencia / degradado (`degraded`) |
| `--status-critical` | `#EF4444` | `#DC2626` | Crítico / alerta (`critical`) |
| `--status-unknown` | `#64748B` | `#475569` | Sin escaneo previo (`unknown`) |

- Semáforo: verde `healthy`, amarillo `degraded`, rojo `critical`, gris `unknown`, siempre con texto además del color (accesibilidad).
- Gráficas: barras por severidad, línea de hallazgos abiertos 30 días, línea de latencia p95 por activo — SVG generado en `js/charts.js`.

---

## 3. Puertos y endpoints de servicio

| Servicio | Puerto interno | Host | Healthcheck |
|---|---|---|---|
| `nightowl-api` | 3000 (público) / 3001 (interno `/internal/v1`) | `127.0.0.1:3000` (3001 nunca se publica) | `GET /api/v1/health` |
| `nightowl-scanner` | 8000 | — | `GET /v1/health` |
| `nightowl-postgres` | 5432 | perfil dev `127.0.0.1:5432` | `pg_isready` |
| `nightowl-mongo` | 27017 | perfil dev `127.0.0.1:27017` | `mongosh --eval "db.adminCommand('ping')"` |
| `nightowl-qdrant` | 6333 | perfil dev `127.0.0.1:6333` | `GET /readyz` |
| `nightowl-n8n` | 5678 | `127.0.0.1:5678` | `GET /healthz` |

---

## 4. Esquema conceptual de la persistencia políglota

```mermaid
flowchart LR
    subgraph PG["PostgreSQL - esquema core"]
        users --> assets
        assets --> scan_jobs
        scan_jobs --> findings
        audit_rules --> findings
        findings --> finding_events
        findings --> event_outbox
    end
    subgraph MG["MongoDB - nightowl_raw"]
        scan_reports
        ai_generations
    end
    subgraph QD["Qdrant"]
        nightowl_kb
    end
    scan_jobs -. "raw_report_id" .-> scan_reports
    findings -. "ai_generation_id" .-> ai_generations
    findings -. "consulta RAG por rule_code" .-> nightowl_kb
```

### 4.1 PostgreSQL — esquema `core`

**Tipos enumerados**

| Tipo | Valores |
|---|---|
| `user_role` | `admin`, `analyst`, `viewer` |
| `verification_status` | `pending`, `verified`, `failed` |
| `asset_health` | `healthy`, `degraded`, `critical`, `unknown` |
| `scan_status` | `queued`, `running`, `completed`, `failed`, `timeout`, `rejected` |
| `scan_trigger` | `manual`, `scheduled` |
| `severity_level` | `info`, `low`, `medium`, `high`, `critical` |
| `finding_status` | `open`, `acknowledged`, `resolved`, `false_positive` |
| `outbox_status` | `pending`, `sent`, `dead` |

**Tablas clave**

```mermaid
erDiagram
    users ||--o{ assets : "owner_id"
    users ||--o{ refresh_tokens : "user_id"
    assets ||--o{ scan_jobs : "asset_id"
    scan_jobs ||--o{ findings : "first_scan_id"
    audit_rules ||--o{ findings : "rule_code"
    findings ||--o{ finding_events : "finding_id"
    users {
        uuid id PK
        citext email UK
        text password_hash
        user_role role
        boolean is_active
        int failed_logins
        timestamptz locked_until
        timestamptz created_at
    }
    refresh_tokens {
        uuid id PK
        uuid user_id FK
        text token_hash UK
        uuid family_id
        timestamptz expires_at
        timestamptz revoked_at
    }
    service_tokens {
        uuid id PK
        text name UK
        text token_hash UK
        text scopes
        timestamptz last_used_at
        timestamptz revoked_at
    }
    assets {
        uuid id PK
        uuid owner_id FK
        text name
        text base_url
        citext host
        int_array expected_ports
        int scan_interval_minutes
        verification_status verification_status
        text verification_token_hash
        timestamptz verified_at
        asset_health health_status
        numeric latency_baseline_ms
        timestamptz last_scan_at
        timestamptz deleted_at
    }
    audit_rules {
        text code PK
        text category
        text title
        severity_level default_severity
        boolean is_active
        text owasp_category
    }
    scan_jobs {
        uuid id PK
        uuid asset_id FK
        uuid requested_by
        scan_trigger trigger
        scan_status status
        text raw_report_id
        jsonb metrics
        text error_code
        timestamptz queued_at
        timestamptz dispatched_at
        timestamptz finished_at
    }
    findings {
        uuid id PK
        uuid asset_id FK
        text rule_code FK
        uuid first_scan_id FK
        uuid last_scan_id
        char64 fingerprint
        severity_level severity
        finding_status status
        text title
        jsonb evidence
        text ai_summary
        jsonb remediation_steps
        boolean ai_grounded
        text ai_generation_id
        timestamptz first_seen_at
        timestamptz last_seen_at
        timestamptz last_alerted_at
    }
    finding_events {
        bigint id PK
        uuid finding_id FK
        text from_status
        text to_status
        text from_severity
        text to_severity
        uuid actor_id
        text comment
        timestamptz created_at
    }
    event_outbox {
        uuid id PK
        text event_type
        jsonb payload
        outbox_status status
        int attempts
        timestamptz next_attempt_at
    }
    audit_log {
        bigint id PK
        uuid actor_id
        text action
        text entity
        uuid entity_id
        inet ip
        jsonb meta
        timestamptz created_at
    }
```

**Restricciones e índices relevantes**

| Objeto | Definición |
|---|---|
| `uq_findings_open_fingerprint` | Índice único parcial `(fingerprint) WHERE status IN ('open','acknowledged')` |
| `uq_scan_jobs_active_asset` | Índice único parcial `(asset_id) WHERE status IN ('queued','running')` — refuerza RN-03 |
| `ix_scan_jobs_queue` | `(status, queued_at) WHERE status = 'queued'` |
| `ix_findings_asset_sev` | `(asset_id, severity, status)` |
| `ix_outbox_pending` | `(next_attempt_at) WHERE status = 'pending'` |
| `ck_assets_interval` | `scan_interval_minutes BETWEEN 15 AND 10080` |
| `ck_assets_ports` | Cada elemento de `expected_ports` entre 1 y 65535 y `cardinality(expected_ports) <= 32` |

**Funciones y triggers PL/pgSQL**

| Objeto | Firma | Responsabilidad |
|---|---|---|
| `fn_enqueue_scan` | `(p_asset_id uuid, p_requested_by uuid, p_trigger scan_trigger) RETURNS uuid` | Valida RN-01 (incluida caducidad de 30 días), RN-03, RN-04; inserta `scan_jobs` en `queued`; lanza `SQLSTATE` propios (`NO001` no verificado, `NO002` activo en curso, `NO003` intervalo/cuota diaria, `NO004` verificación caducada) que la API mapea a errores HTTP |
| `fn_complete_scan` | `(p_job_id uuid, p_status scan_status, p_raw_report_id text, p_metrics jsonb, p_error_code text) RETURNS void` | Cierra el trabajo, actualiza `assets.last_scan_at` y recalcula `latency_baseline_ms` |
| `fn_register_finding` | `(p_job_id uuid, p_rule_code text, p_severity severity_level, p_title text, p_target_detail text, p_evidence jsonb) RETURNS TABLE(finding_id uuid, outcome text)` | Calcula `fingerprint`; `outcome ∈ {created, updated, escalated}` |
| `fn_resolve_missing_findings` | `(p_job_id uuid, p_passed_rules text[]) RETURNS int` | Marca `resolved` los hallazgos abiertos cuya regla pasó (RN-07) |
| `fn_expire_stale_scans` | `() RETURNS int` | Recolector de huérfanos |
| `fn_assets_due` | `() RETURNS SETOF assets` | Activos verificados cuyo `last_scan_at + interval` ya venció |
| `trg_scan_jobs_state_machine` | `BEFORE UPDATE ON scan_jobs` | Rechaza transiciones inválidas (ver `ARCHITECTURE.md` §6.4) |
| `trg_findings_recompute_health` | `AFTER INSERT OR UPDATE OF status, severity ON findings` | Recalcula `assets.health_status` (`IA_CONTENT.md` §5) |
| `trg_finding_status_history` | `AFTER UPDATE OF status, severity ON findings` | Inserta en `finding_events` |
| `fn_enqueue_event` | `(p_event_type text, p_finding_id uuid, p_payload jsonb) RETURNS uuid` | Inserta en `event_outbox` aplicando RN-08 (no re-alerta el mismo `fingerprint` en 24 h salvo `finding.escalated`; actualiza `findings.last_alerted_at`). La API la invoca tras el enriquecimiento IA o tras usar el playbook de respaldo |
| `trg_assets_owner_quota` | `BEFORE INSERT ON assets` | Rechaza (`NO005`) si el propietario ya tiene 50 activos no eliminados |
| `trg_set_updated_at` | Genérico | Mantiene `updated_at` |

**Roles de base de datos**

| Rol | Permisos |
|---|---|
| `nightowl_owner` | Dueño del esquema; solo usado por migraciones |
| `nightowl_app` | `SELECT/INSERT/UPDATE` en tablas de `core`, `EXECUTE` en funciones; sin `DELETE` en `audit_log` ni `finding_events`; sin DDL |
| `n8n_user` | Solo base `n8n` |

### 4.2 MongoDB — base `nightowl_raw`

| Colección | Documento | Índices |
|---|---|---|
| `scan_reports` | `{ _id, jobId, assetId, schemaVersion, startedAt, finishedAt, resolvedIps, http, tls, ports, latency, leaks, createdAt }` | `{ jobId: 1 }` único; `{ assetId: 1, createdAt: -1 }`; TTL `{ createdAt: 1 }` 90 días |
| `ai_generations` | `{ _id, findingId, promptVersion, model, retrievedPointIds, scores, inputTokens, outputTokens, latencyMs, output, valid, grounded, createdAt }` | `{ findingId: 1, createdAt: -1 }`; TTL 365 días |

Ambas colecciones usan `$jsonSchema` como validador (`validationLevel: strict`). Usuario `nightowl_raw_rw` con `readWrite` solo en `nightowl_raw`.

### 4.3 Qdrant — colección `nightowl_kb`

| Parámetro | Valor |
|---|---|
| Vector | `size: 768`, `distance: Cosine` |
| Índices de payload | `source` (keyword), `rule_codes` (keyword), `owasp_category` (keyword), `severity` (keyword), `lang` (keyword) |
| ID de punto | UUID v5 derivado de `doc_id + chunk_index` (re-ingesta idempotente) |

**Payload de ejemplo**

```json
{
  "doc_id": "owasp-api8-2023",
  "chunk_index": 2,
  "source": "owasp_api_top10",
  "owasp_category": "API8:2023",
  "rule_codes": ["HDR-001", "HDR-002", "CORS-001", "TLS-003"],
  "severity": "high",
  "title": "Security Misconfiguration",
  "lang": "es",
  "text": "Fragmento de 400–800 tokens con descripción, impacto y mitigación…",
  "version": "2023"
}
```

`source ∈ { "owasp_api_top10", "playbook", "incident" }`. Los incidentes se generan a partir de hallazgos `resolved` con comentario de cierre (tarea `AI-07`).

---

## 5. Variables de entorno (`.env.example`)

| Variable | Servicio(s) | Ejemplo / valor por defecto |
|---|---|---|
| `NODE_ENV` | api | `development` |
| `API_PORT` | api | `3000` |
| `INTERNAL_PORT` | api, scanner (en `callbackUrl`) | `3001` |
| `PUBLIC_BASE_URL` | api | `http://localhost:3000` |
| `CORS_ORIGIN` | api | `http://localhost:3000` |
| `TLS_CERT_PATH` / `TLS_KEY_PATH` | api | Vacío en dev; obligatorio si `NODE_ENV=production` |
| `JWT_ACCESS_SECRET` / `JWT_REFRESH_SECRET` | api | ≥ 32 bytes aleatorios, distintos |
| `JWT_ACCESS_TTL` / `JWT_REFRESH_TTL` | api | `15m` / `7d` |
| `BCRYPT_COST` | api | `12` |
| `POSTGRES_HOST` / `POSTGRES_PORT` / `POSTGRES_DB` | api, postgres | `nightowl-postgres` / `5432` / `nightowl` |
| `POSTGRES_USER` / `POSTGRES_PASSWORD` | postgres (superusuario de init) | — |
| `POSTGRES_APP_USER` / `POSTGRES_APP_PASSWORD` | api | `nightowl_app` |
| `MONGO_INITDB_ROOT_USERNAME` / `MONGO_INITDB_ROOT_PASSWORD` | mongo | — |
| `MONGO_URI` | api | `mongodb://nightowl_raw_rw:<pwd>@nightowl-mongo:27017/nightowl_raw?authSource=nightowl_raw` |
| `MONGO_DB` | api | `nightowl_raw` |
| `QDRANT_URL` / `QDRANT_API_KEY` / `QDRANT_COLLECTION` | api, qdrant | `http://nightowl-qdrant:6333` / — / `nightowl_kb` |
| `GEMINI_API_KEY` | api | — |
| `GEMINI_MODEL` / `GEMINI_EMBEDDING_MODEL` / `EMBEDDING_DIM` | api | `gemini-2.5-flash` / `gemini-embedding-001` / `768` |
| `RAG_TOP_K` / `RAG_SCORE_THRESHOLD` | api | `5` / `0.70` |
| `SCANNER_URL` / `SCANNER_HMAC_SECRET` | api, scanner | `http://nightowl-scanner:8000` / — |
| `SCANNER_CALLBACK_ALLOWED_HOSTS` | scanner | `nightowl-api` |
| `SCAN_MAX_CONCURRENCY` | api, scanner | `4` |
| `SCAN_DISPATCH_INTERVAL_MS` | api | `5000` |
| `SCAN_JOB_TIMEOUT_MS` / `SCAN_HTTP_TIMEOUT_MS` | api, scanner | `120000` / `10000` |
| `SCAN_MAX_REDIRECTS` / `SCAN_MAX_BODY_BYTES` | scanner | `3` / `1048576` |
| `SCAN_ALLOWED_PORTS` | api, scanner | `21,22,23,25,53,80,110,143,443,445,3306,3389,5432,6379,8080,8443,9200,27017` |
| `OWLPROBE_PATH` / `OWLPROBE_TIMEOUT_MS` / `OWLPROBE_CONCURRENCY` | scanner | `/opt/nightowl/bin/owlprobe` / `1500` / `64` |
| `N8N_WEBHOOK_URL` / `N8N_WEBHOOK_SECRET` | api, n8n | `http://nightowl-n8n:5678/webhook/nightowl-events` / — |
| `N8N_SERVICE_TOKEN` | n8n | Generado con `npm run token:create -- --name n8n` (se guarda hasheado en `service_tokens`) |
| `N8N_ENCRYPTION_KEY` | n8n | ≥ 32 bytes aleatorios |
| `N8N_DB_USER` / `N8N_DB_PASSWORD` | n8n, postgres | `n8n_user` / — |
| `GENERIC_TIMEZONE` | n8n | `America/Mexico_City` |
| `TELEGRAM_BOT_TOKEN` / `TELEGRAM_CHAT_ID` | n8n (credencial) | — |
| `GOOGLE_SHEETS_ID` | n8n | ID de la hoja |
| `GOOGLE_SERVICE_ACCOUNT_JSON_PATH` | n8n | `/run/secrets/google_sa.json` (montado como secret de Compose) |
| `LOG_LEVEL` | api, scanner | `info` |

> Los valores marcados "—" se dejan **vacíos** en `.env.example`. La API valida todas sus variables con `zod` al arrancar y termina con código 1 si falta alguna (fail-fast).

---

## 6. Arquitectura de `docker-compose.yml`

Esquema de referencia (estructura, no archivo final):

```yaml
name: nightowl

x-hardening: &hardening
  read_only: true
  security_opt: ["no-new-privileges:true"]
  cap_drop: ["ALL"]
  tmpfs: ["/tmp:size=64m,noexec,nosuid"]
  restart: unless-stopped

services:
  nightowl-postgres:
    image: postgres:17-alpine
    env_file: .env
    volumes:
      - pg_data:/var/lib/postgresql/data
      - ./db/postgres:/docker-entrypoint-initdb.d/nightowl:ro
    networks: [backend_net]
    healthcheck: { test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER}"], interval: 10s, retries: 5 }

  nightowl-mongo:
    image: mongo:8.0
    volumes: [mongo_data:/data/db, ./db/mongo/init:/docker-entrypoint-initdb.d:ro]
    networks: [backend_net]

  nightowl-qdrant:
    image: qdrant/qdrant:<tag fijado en INF-06>
    environment: [QDRANT__SERVICE__API_KEY=${QDRANT_API_KEY}]
    volumes: [qdrant_data:/qdrant/storage]
    networks: [backend_net]

  nightowl-scanner:
    <<: *hardening
    build: ./services/scanner
    user: "10001:10001"
    networks: [scan_net, egress_net]
    deploy: { resources: { limits: { cpus: "1.0", memory: 512M, pids: 128 } } }

  nightowl-api:
    <<: *hardening
    build: ./apps/api
    user: "10000:10000"
    ports: ["127.0.0.1:3000:3000"]
    depends_on:
      nightowl-postgres: { condition: service_healthy }
      nightowl-mongo: { condition: service_healthy }
      nightowl-qdrant: { condition: service_healthy }
    networks: [edge_net, backend_net, scan_net, egress_net]
    deploy: { resources: { limits: { cpus: "1.0", memory: 768M, pids: 256 } } }

  nightowl-n8n:
    image: n8nio/n8n:<tag fijado en INF-06>
    ports: ["127.0.0.1:5678:5678"]
    environment:
      - DB_TYPE=postgresdb
      - DB_POSTGRESDB_HOST=nightowl-postgres
      - DB_POSTGRESDB_DATABASE=n8n
      - N8N_ENCRYPTION_KEY=${N8N_ENCRYPTION_KEY}
    secrets: [google_sa]
    volumes: [n8n_data:/home/node/.n8n]
    networks: [edge_net, backend_net, egress_net]

networks:
  edge_net: {}
  backend_net: { internal: true }
  scan_net: { internal: true }
  egress_net: {}

volumes: { pg_data: {}, mongo_data: {}, qdrant_data: {}, n8n_data: {} }

secrets:
  google_sa: { file: ./secrets/google_sa.json }   # ./secrets/ está en .gitignore
```

> `<tag fijado en INF-06>` no es un pendiente de diseño: la tarea `INF-06` (Fase 0) exige consultar el registro oficial y escribir el tag exacto antes del primer `docker compose up`. Está prohibido usar `latest`.

### 6.1 Dockerfiles (resumen)

| Imagen | Etapas |
|---|---|
| `apps/api/Dockerfile` | `deps` (npm ci) → `build` (tsc + Tailwind CLI genera `apps/web/dist`) → `runtime` (`node:24-alpine`, usuario 10000, solo `dist/` y `node_modules` de producción) |
| `services/scanner/Dockerfile` | `owlprobe-build` (`gcc` + CMake, compila estático y ejecuta CTest) → `runtime` (`python:3.13-slim`, usuario 10001, copia `/opt/nightowl/bin/owlprobe` con permisos `0555`) |

### 6.2 Comandos estándar

| Acción | Comando |
|---|---|
| Levantar todo | `docker compose up -d --build` |
| Perfil dev (puertos de datos en localhost) | `docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d` |
| Migraciones/seed PG | Automático en primer arranque vía `docker-entrypoint-initdb.d`; posteriores con `npm run db:migrate` |
| Crear colección Qdrant | `docker compose exec nightowl-api npm run setup:qdrant` |
| Indexar corpus | `docker compose exec nightowl-api npm run ingest:kb` |
| Crear admin inicial | `docker compose exec nightowl-api npm run user:create -- --role admin` |
| Pruebas de API | `npx @usebruno/cli run bruno/nightowl --env local` |
