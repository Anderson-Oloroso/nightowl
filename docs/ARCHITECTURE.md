# ARCHITECTURE.md — Arquitectura de NightOwl

> Fuente de verdad de servicios, directorios, contratos de comunicación y diagramas. Los nombres canónicos de servicios están definidos en `IA_CONTENT.md` §2 y no deben alterarse.

---

## 1. Estilo arquitectónico

NightOwl es una **arquitectura híbrida de servicios desacoplados en un monorepo**:

- **Núcleo modular (*modular monolith*)** en `nightowl-api`: concentra reglas de negocio, autenticación, persistencia e inteligencia (RAG). Internamente sigue capas `routes → controllers → services → repositories`.
- **Microservicio de ejecución aislado** `nightowl-scanner` (Python + C++): sin estado, sin credenciales de bases de datos, con salida a Internet controlada. Es el único componente que genera tráfico hacia los activos auditados.
- **Orquestador externo** `nightowl-n8n`: programación (cron), distribución de alertas y reportes. No contiene reglas de negocio de seguridad.
- **Persistencia políglota**: PostgreSQL (estado transaccional), MongoDB (reportes crudos y auditoría de IA), Qdrant (conocimiento vectorial).

Justificación en `DECISIONS.md` (ADR-001 a ADR-011).

### 1.1 Principios

| Principio | Aplicación concreta |
|---|---|
| Único escritor | Solo `nightowl-api` escribe en PostgreSQL, MongoDB y Qdrant (ADR-007). |
| Mínimo privilegio de red | `nightowl-scanner` no alcanza la red de datos (`backend_net`). |
| Contratos explícitos | Todo intercambio entre servicios usa JSON validado (`zod` en Node, `pydantic` en Python) y versionado en la ruta (`/v1`). |
| Fallo seguro | Ante duda (DNS ambiguo, timeout, respuesta inválida) el escaneo termina en `failed`/`rejected`, nunca se relajan controles. |
| Idempotencia | Callbacks y eventos llevan `jobId`/`eventId`; repetirlos no duplica datos. |

---

## 2. Componentes y responsabilidades

| Componente | Responsabilidad | No hace |
|---|---|---|
| `nightowl-api` | API REST pública `/api/v1`, endpoint interno `/internal/v1`, auth JWT y tokens de servicio, RBAC, *dispatcher* de escaneos (PostgreSQL como cola), persistencia, módulo `intelligence` (RAG + Gemini), *outbox* de eventos hacia n8n, servir el dashboard estático. | No realiza peticiones HTTP a activos auditados. |
| `nightowl-scanner` | Verificación de propiedad, auditorías HTTP/TLS/fugas, invocación de `owlprobe`, guardas SSRF, construcción del reporte crudo, callback firmado. | No persiste, no conoce usuarios, no llama a Gemini. |
| `owlprobe` (C++) | Escaneo TCP *connect* concurrente (epoll, no bloqueante) y muestreo de latencia TCP. | No resuelve DNS, no habla HTTP, no usa raw sockets. |
| `nightowl-postgres` | Usuarios, activos, reglas, trabajos, hallazgos, outbox, auditoría; triggers y funciones PL/pgSQL. También aloja la base `n8n` del orquestador. | — |
| `nightowl-mongo` | `scan_reports` (crudo, TTL 90 días), `ai_generations` (auditoría de prompts/respuestas). | — |
| `nightowl-qdrant` | Colección `nightowl_kb` (OWASP API Top 10, playbooks, incidentes). | — |
| `nightowl-n8n` | `wf-01` escaneos programados, `wf-02` alertas críticas Telegram, `wf-03` digest diario, `wf-04` registro mensual en Sheets. | No decide severidades ni deduplica. |
| Dashboard (`apps/web`) | HTML5 + Tailwind + JS vanilla (ES Modules). Semáforo, métricas, gráficas SVG nativas. Servido por `nightowl-api` en `/`. | No contiene secretos ni lógica de autorización. |

---

## 3. Topología de red Docker

| Red | `internal` | Miembros | Propósito |
|---|---|---|---|
| `edge_net` | no | `nightowl-api`, `nightowl-n8n` | Publicación en `127.0.0.1` del host |
| `backend_net` | **sí** | `nightowl-api`, `nightowl-postgres`, `nightowl-mongo`, `nightowl-qdrant`, `nightowl-n8n` | Datos; sin salida a Internet |
| `scan_net` | **sí** | `nightowl-api`, `nightowl-scanner` | Órdenes de escaneo y callbacks |
| `egress_net` | no | `nightowl-scanner`, `nightowl-api`, `nightowl-n8n` | Salida a Internet (activos, Gemini, Telegram, Sheets) |

> `nightowl-scanner` **no** pertenece a `backend_net`: aunque un atacante lograra un bypass SSRF, no hay ruta hacia las bases de datos.

---

## 4. Estructura del monorepo

```text
nightowl/
├── docs/                        # Documentación maestra del proyecto
│   ├── IA_CONTENT.md            # Contexto maestro, glosario y RN-01..RN-11
│   ├── ARCHITECTURE.md          # Topología, estructura y contratos JSON/HTTP
│   ├── STACK_TECH.md            # Stack, esquemas de datos y paleta Obsidian Amethyst
│   ├── SECURITY.md              # Modelo de amenazas y controles obligatorios
│   ├── DECISIONS.md             # ADRs (ADR-001 a ADR-011)
│   ├── TASK.md                  # Backlog atómico con IDs
│   ├── AGENTS.md                # Agentes especializados y reglas de escalamiento
│   ├── SKILLS.md                # Estándares de ingeniería y convenciones Git
│   └── ROADMAP.md               # Plan evolutivo Fase 0 → Fase 5
├── assets/                      # Identidad visual Obsidian Amethyst (5 piezas)
│   ├── favicon.ico              # Multi-resolución (16/32/48/64/256 px)
│   ├── nightowl-logo-horizontal-day.png
│   ├── nightowl-logo-horizontal-night.png
│   ├── nightowl-logo-vertical-day.png
│   └── nightowl-logo-vertical-night.png
├── README.md  LICENSE  .gitignore  .editorconfig
├── .env.example                 # Todas las variables (STACK_TECH.md §5), sin valores secretos
├── docker-compose.yml           # Stack completo (STACK_TECH.md §6)
├── docker-compose.dev.yml       # Perfil dev: publica PG/Mongo/Qdrant en 127.0.0.1
├── .github/workflows/ci.yml     # Lint, typecheck, tests, build de imágenes
├── requirements/requirements.md # Alcance funcional y no funcional
├── diagram/                     # Exportaciones de diagramas Mermaid (.mmd)
├── apps/
│   ├── api/                     # nightowl-api (Express + TypeScript)
│   │   ├── Dockerfile
│   │   ├── package.json  tsconfig.json
│   │   ├── src/
│   │   │   ├── server.ts                # Arranque HTTP y apagado ordenado
│   │   │   ├── app.ts                   # Composición de middlewares y routers
│   │   │   ├── config/env.ts            # Validación zod de variables (fail-fast)
│   │   │   ├── shared/
│   │   │   │   ├── errors/              # AppError, códigos, errorHandler
│   │   │   │   ├── middleware/          # auth, rbac, rateLimit, requestId, validate
│   │   │   │   ├── security/            # hmac.ts, targetPolicy.ts (pre-chequeo SSRF)
│   │   │   │   └── db/                  # pgPool.ts, mongoClient.ts, qdrantClient.ts
│   │   │   ├── modules/
│   │   │   │   ├── auth/                # routes, controller, service, repository, schemas
│   │   │   │   ├── assets/
│   │   │   │   ├── rules/
│   │   │   │   ├── scans/               # incluye dispatcher.ts y scannerClient.ts
│   │   │   │   ├── findings/
│   │   │   │   ├── intelligence/        # rag.service.ts, gemini.client.ts, prompts/
│   │   │   │   ├── events/              # outbox.dispatcher.ts, n8nClient.ts
│   │   │   │   ├── dashboard/
│   │   │   │   └── reports/
│   │   │   └── internal/                # /internal/v1 (callbacks del scanner)
│   │   └── test/                        # node:test (unitarias e integración)
│   └── web/                     # Dashboard
│       ├── package.json                 # Solo @tailwindcss/cli
│       ├── src/
│       │   ├── index.html  login.html  assets.html  findings.html  scan.html
│       │   ├── css/input.css            # @import "tailwindcss"; tokens claro/oscuro
│       │   └── js/                      # api.js, auth.js, charts.js, semaphore.js, views/
│       └── dist/                        # Generado; ignorado por Git
├── services/
│   ├── scanner/                 # nightowl-scanner (Python)
│   │   ├── Dockerfile                   # Multi-stage: compila owlprobe + runtime Python
│   │   ├── pyproject.toml
│   │   ├── app/
│   │   │   ├── main.py                  # FastAPI: /v1/scans, /v1/verifications, /v1/health
│   │   │   ├── config.py
│   │   │   ├── security/                # hmac_auth.py, ssrf_guard.py
│   │   │   ├── checks/                  # headers.py, tls.py, leaks.py, cors.py
│   │   │   ├── probe/                   # owlprobe_client.py (subprocess sin shell)
│   │   │   ├── orchestrator.py          # Semáforo de concurrencia, timeout global
│   │   │   ├── callback.py              # Envío firmado con reintentos
│   │   │   └── models.py                # Contratos pydantic
│   │   └── tests/                       # unittest
│   └── owlprobe/                # Binario C++20
│       ├── CMakeLists.txt
│       ├── include/  src/               # main.cpp, cli.cpp, tcp_scanner.cpp, latency.cpp, ip_policy.cpp
│       └── tests/                       # CTest
├── db/
│   ├── postgres/
│   │   ├── ddl/                         # 001_…sql a 006_…sql (tablas, tipos, índices)
│   │   ├── dml/                         # 010_seed…, 02x_fn_…, 03x_roles_grants
│   │   └── dql/                         # dashboard_summary.sql, monthly_report.sql
│   ├── mongo/init/                      # 01-users-collections.js (validadores, índices, TTL)
│   └── qdrant/
│       ├── setup/                       # create_collection (script Node en apps/api/scripts)
│       └── seed/                        # Manifiesto de documentos a indexar
├── knowledge/
│   ├── owasp-api-top10/                 # API1-2023.md … API10-2023.md (ES)
│   ├── playbooks/                       # HDR-001.md, TLS-001.md, … (uno por rule_code)
│   └── incidents/                       # Exportación de incidentes resueltos (generados)
├── workflows/n8n/                       # wf-01…wf-04 exportados SIN credenciales
├── bruno/nightowl/                      # Colección Bruno (environments, auth, assets, rules, dashboard, scans, findings, internal, intelligence, automation)
├── insomnia/nightowl.json               # Exportación equivalente de Insomnia
└── scripts/
    ├── load/                            # Pruebas de carga con node:test + fetch
    ├── backup/                          # pg_dump / mongodump
    └── host-firewall/                   # Reglas DOCKER-USER anti-SSRF (INF-11)
```

---

## 5. Contratos de comunicación

### 5.1 Convenciones generales

- JSON UTF-8, `camelCase` en JSON, `snake_case` en SQL y en Python interno.
- Fechas ISO-8601 UTC (`2026-12-05T20:30:00Z`). IDs `uuid` v4.
- Errores con formato único:

```json
{
  "error": {
    "code": "ASSET_NOT_VERIFIED",
    "message": "El activo debe estar verificado antes de escanearse.",
    "requestId": "b1f0c6e2-6a43-4e2b-9a55-0d7a1d2c9f10",
    "details": []
  }
}
```

### 5.2 API pública `nightowl-api` — `/api/v1`

Autenticación: `Authorization: Bearer <accessToken>` (usuarios) o `X-NightOwl-Service-Token: <token>` (n8n, rol `automation`).

| Método | Ruta | Roles | Descripción |
|---|---|---|---|
| `POST` | `/auth/login` | público | Devuelve `accessToken` (15 min) y fija cookie `nightowl_rt` (HttpOnly, Secure, SameSite=Strict, `Path=/api/v1/auth`) |
| `POST` | `/auth/refresh` | cookie | Rota refresh token |
| `POST` | `/auth/logout` | autenticado | Revoca refresh token |
| `GET` | `/auth/me` | autenticado | Perfil y rol |
| `GET` | `/assets` | viewer+ , automation | Lista; `?due=true` devuelve activos que tocan escaneo según `scan_interval_minutes` |
| `POST` | `/assets` | analyst+ | Registra activo (`pending`) y devuelve token de verificación |
| `GET` `PATCH` `DELETE` | `/assets/:id` | viewer+ / analyst+ / admin | Detalle / edición / baja lógica |
| `POST` | `/assets/:id/verify` | analyst+ | Ejecuta verificación vía scanner |
| `GET` | `/rules` | viewer+ | Catálogo de reglas |
| `PATCH` | `/rules/:code` | admin | Activa/desactiva o ajusta severidad por defecto |
| `POST` | `/scans` | analyst+, automation | Encola escaneo → `202` |
| `GET` | `/scans` `/scans/:id` | viewer+ | Historial y estado |
| `GET` | `/scans/:id/report` | analyst+ | Reporte crudo (Mongo) |
| `GET` | `/findings` | viewer+ | Filtros `assetId`, `severity`, `status`, `ruleCode` |
| `PATCH` | `/findings/:id` | analyst+ | Cambia estado (`acknowledged`, `resolved`, `false_positive`) con comentario |
| `POST` | `/findings/:id/remediation` | analyst+ | Regenera remediación IA (máx. 5/h por usuario) |
| `GET` | `/dashboard/summary` | viewer+ | Semáforo, conteos por severidad, tendencias 30 días |
| `GET` | `/reports/monthly?month=YYYY-MM` | admin, automation | Datos agregados para Sheets |
| `GET` | `/health` `/ready` | público | Liveness / readiness (PG, Mongo, Qdrant) |

**Ejemplo `POST /api/v1/scans`:**

```json
// Request
{ "assetId": "7c1e3f5a-2b9d-4c11-8f00-3d2a6b9e4f21", "trigger": "manual" }

// Response 202
{
  "scanId": "e4a9b2c1-55f0-4d8e-9a3b-1f2c3d4e5f60",
  "status": "queued",
  "assetId": "7c1e3f5a-2b9d-4c11-8f00-3d2a6b9e4f21",
  "queuedAt": "2026-12-05T20:30:00Z"
}
```

`trigger ∈ { "manual", "scheduled" }`. Errores: `404 ASSET_NOT_FOUND`, `409 ASSET_NOT_VERIFIED`, `409 ASSET_VERIFICATION_EXPIRED`, `409 SCAN_ALREADY_ACTIVE`, `429 SCAN_INTERVAL_NOT_ELAPSED`.

### 5.3 `nightowl-api` → `nightowl-scanner` (red `scan_net`)

Autenticación por HMAC (ver §5.6). Base: `SCANNER_URL=http://nightowl-scanner:8000`.

**`POST /v1/scans`** → `202 Accepted` | `429 SCANNER_BUSY` | `400 INVALID_REQUEST`

```json
{
  "jobId": "e4a9b2c1-55f0-4d8e-9a3b-1f2c3d4e5f60",
  "target": {
    "assetId": "7c1e3f5a-2b9d-4c11-8f00-3d2a6b9e4f21",
    "baseUrl": "https://api.ejemplo.com",
    "host": "api.ejemplo.com",
    "expectedPorts": [443]
  },
  "checks": ["HDR-001","HDR-002","HDR-003","HDR-004","HDR-005","HDR-006","CORS-001",
             "TLS-001","TLS-002","TLS-003","TLS-004","LAT-001","PRT-001","LEAK-001","LEAK-002"],
  "ports": [21,22,80,443,3306,5432,6379,8080,8443,27017],
  "latencyBaselineMs": 380,
  "limits": { "jobTimeoutMs": 120000, "httpTimeoutMs": 10000, "maxRedirects": 3, "maxBodyBytes": 1048576 },
  "callbackUrl": "http://nightowl-api:3001/internal/v1/scans/e4a9b2c1-55f0-4d8e-9a3b-1f2c3d4e5f60/result"
}
```

- El scanner **ignora** cualquier `callbackUrl` cuyo host no esté en `SCANNER_CALLBACK_ALLOWED_HOSTS` (`nightowl-api`) o cuyo puerto no sea `INTERNAL_PORT` (3001).
- `ports` siempre es subconjunto de `SCAN_ALLOWED_PORTS`; el scanner lo revalida.

**`POST /v1/verifications`** → `200`

```json
// Request
{ "assetId": "7c1e...", "host": "api.ejemplo.com", "baseUrl": "https://api.ejemplo.com", "token": "nv_4f9c2a7e1b..." }
// Response
{ "assetId": "7c1e...", "verified": true, "method": "dns_txt", "checkedAt": "2026-12-05T20:31:02Z" }
```

**`GET /v1/health`** → `{ "status": "ok", "activeJobs": 2, "maxConcurrency": 4, "owlprobe": "ok" }`

### 5.4 `nightowl-scanner` → `nightowl-api` (callback)

**`POST /internal/v1/scans/:jobId/result`** (HMAC, servido únicamente en el listener interno `INTERNAL_PORT=3001`, no publicado; además se valida que la IP de origen sea la de `nightowl-scanner`, ver `SECURITY.md` §6.3).

```json
{
  "jobId": "e4a9b2c1-55f0-4d8e-9a3b-1f2c3d4e5f60",
  "status": "completed",
  "startedAt": "2026-12-05T20:30:05Z",
  "finishedAt": "2026-12-05T20:30:41Z",
  "resolvedIps": ["93.184.216.34"],
  "findings": [
    {
      "ruleCode": "TLS-001",
      "severity": "high",
      "title": "El certificado TLS vence en 11 días",
      "targetDetail": "api.ejemplo.com:443",
      "evidence": { "notAfter": "2026-12-16T23:59:59Z", "daysRemaining": 11, "issuer": "R11" }
    },
    {
      "ruleCode": "PRT-001",
      "severity": "critical",
      "title": "Puerto 27017/tcp abierto y no esperado",
      "targetDetail": "93.184.216.34:27017",
      "evidence": { "state": "open", "rttMs": 41.7 }
    }
  ],
  "passedChecks": ["HDR-001","HDR-003","TLS-002","TLS-003","TLS-004"],
  "metrics": { "latencyP50Ms": 210.4, "latencyP95Ms": 395.2, "openPorts": [443, 27017] },
  "rawReport": { "schemaVersion": "1.0", "http": { }, "tls": { }, "ports": { }, "latency": { }, "leaks": { } },
  "error": null
}
```

- `status ∈ { "completed", "failed", "timeout", "rejected" }`. Con `rejected`, `error.code` indica la causa (`TARGET_RESOLVES_TO_PRIVATE_IP`, `DNS_RESOLUTION_FAILED`…).
- La API responde `200 { "accepted": true }`. Si el `jobId` ya fue procesado, responde `200 { "accepted": true, "duplicate": true }` sin reprocesar.
- `evidence` nunca contiene el cuerpo completo de la respuesta: máximo 512 caracteres, con secretos enmascarados (`sk_live_****9f2a`).

### 5.5 `nightowl-scanner` ↔ `owlprobe` (proceso local)

Invocación con lista de argumentos (sin shell), entrada por `stdin`, salida JSON Lines por `stdout`:

```text
/opt/nightowl/bin/owlprobe --mode ports|latency --timeout-ms 1500 --concurrency 64 --samples 5
```

**stdin:**

```json
{ "targets": [ { "ip": "93.184.216.34", "ports": [22, 80, 443, 27017] } ] }
```

**stdout (una línea por evento):**

```json
{"type":"port","ip":"93.184.216.34","port":22,"state":"filtered","rttMs":null}
{"type":"port","ip":"93.184.216.34","port":443,"state":"open","rttMs":38.2}
{"type":"latency","ip":"93.184.216.34","port":443,"samples":5,"p50Ms":37.9,"p95Ms":44.1,"failures":0}
{"type":"summary","durationMs":3120,"probed":4,"open":2,"errors":0}
```

| Código de salida | Significado |
|---|---|
| `0` | Éxito |
| `2` | Entrada inválida (JSON, puertos fuera de rango, > 32 puertos) |
| `3` | Destino bloqueado por `ip_policy` interna (IP privada/reservada) |
| `4` | Error interno |

Límites duros compilados en el binario: máx. 4 IPs, 32 puertos por IP, 128 sockets concurrentes, 10 muestras de latencia. El scanner aplica además `timeout` de proceso = `jobTimeoutMs / 2`.

### 5.6 Firma HMAC entre servicios

Usada en API→scanner, scanner→API y API→n8n.

```text
X-NightOwl-Timestamp: 1796502600          # epoch segundos
X-NightOwl-Signature: sha256=<hex(HMAC_SHA256(secret, timestamp + "." + rawBody))>
```

- Ventana de validez: ±300 s. Comparación en tiempo constante.
- Secretos: `SCANNER_HMAC_SECRET` (API↔scanner) y `N8N_WEBHOOK_SECRET` (API→n8n). Distintos entre sí.

### 5.7 `nightowl-api` → `nightowl-n8n` (webhooks de eventos)

`POST ${N8N_WEBHOOK_URL}` = `http://nightowl-n8n:5678/webhook/nightowl-events`, publicado desde `event_outbox`.

```json
{
  "eventId": "0b7d3c2a-91e4-4f6b-8d1a-77c2e5f9a310",
  "event": "finding.created",
  "occurredAt": "2026-12-05T20:30:43Z",
  "data": {
    "findingId": "a31f...",
    "assetId": "7c1e...",
    "assetName": "API Pagos",
    "ruleCode": "PRT-001",
    "severity": "critical",
    "title": "Puerto 27017/tcp abierto y no esperado",
    "aiSummary": "MongoDB expuesto públicamente permite enumeración y posible acceso no autenticado…",
    "remediationSteps": ["Restringir 27017 con firewall a la red interna", "Habilitar autenticación SCRAM", "Rotar credenciales"],
    "grounded": true,
    "dashboardUrl": "http://localhost:3000/findings.html?id=a31f..."
  }
}
```

Eventos: `finding.created`, `finding.escalated` (sube severidad), `finding.resolved`, `scan.failed`. Reintentos del outbox: backoff exponencial 30 s → 1 min → 2 min → … hasta 10 intentos; luego `status = 'dead'` y visible en el dashboard.

### 5.8 n8n → `nightowl-api`

n8n usa la API pública con `X-NightOwl-Service-Token`:
- `wf-01`: `GET /api/v1/assets?due=true` → `POST /api/v1/scans` por activo (`trigger: "scheduled"`).
- `wf-03`: `GET /api/v1/findings?severity=high&status=open&since=<24h>`.
- `wf-04`: `GET /api/v1/reports/monthly?month=<mes anterior>`.

### 5.9 `nightowl-api` → Gemini / Qdrant

- Embeddings: `GEMINI_EMBEDDING_MODEL` con `outputDimensionality = EMBEDDING_DIM (768)`; el mismo modelo y dimensión en ingesta y consulta.
- Búsqueda Qdrant: `top_k = 5`, `score_threshold = 0.70`, filtro `should` por `rule_codes` y `owasp_category`.
- Generación: `GEMINI_MODEL`, salida JSON validada con `zod` (ver `SKILLS.md` §5).

---

## 6. Diagramas

### 6.1 Arquitectura de contenedores

```mermaid
flowchart LR
    user["Analista - Navegador"]
    subgraph host["Host Docker - publicado solo en 127.0.0.1"]
        subgraph edge["edge_net"]
            api["nightowl-api :3000 publico, :3001 interno"]
            n8n["nightowl-n8n :5678"]
        end
        subgraph scan["scan_net - internal"]
            scanner["nightowl-scanner :8000 - Python FastAPI"]
            probe["owlprobe - binario C++"]
        end
        subgraph data["backend_net - internal"]
            pg[("nightowl-postgres :5432")]
            mongo[("nightowl-mongo :27017")]
            qdrant[("nightowl-qdrant :6333")]
        end
    end
    targets["Activos verificados - APIs publicas"]
    gemini["Google Gemini API"]
    telegram["Telegram Bot API"]
    sheets["Google Sheets API"]

    user -->|"HTTP local o HTTPS nativo de Node en produccion"| api
    api -->|"HMAC POST /v1/scans"| scanner
    scanner -->|"HMAC callback /internal/v1"| api
    scanner -->|"stdin/stdout JSON"| probe
    scanner -->|"HTTP TLS TCP - egress_net"| targets
    probe -->|"TCP connect - egress_net"| targets
    api --> pg
    api --> mongo
    api --> qdrant
    api -->|"embeddings y generacion"| gemini
    api -->|"webhook firmado"| n8n
    n8n -->|"service token"| api
    n8n --> pg
    n8n --> telegram
    n8n --> sheets
```

### 6.2 Flujo de un escaneo

```mermaid
sequenceDiagram
    autonumber
    participant N as nightowl-n8n
    participant A as nightowl-api
    participant P as nightowl-postgres
    participant S as nightowl-scanner
    participant O as owlprobe
    participant T as Activo verificado
    participant M as nightowl-mongo

    N->>A: POST /api/v1/scans (service token)
    A->>P: SELECT fn_enqueue_scan(asset, user, trigger)
    P-->>A: scan_job queued
    A-->>N: 202 scanId
    loop Dispatcher cada 5 s
        A->>P: SELECT ... FOR UPDATE SKIP LOCKED
        A->>S: POST /v1/scans (HMAC)
        S-->>A: 202 Accepted
        A->>P: estado running
    end
    S->>S: ssrf_guard resuelve DNS y valida IPs
    alt IP no publica
        S->>A: callback status rejected
    else IP publica
        S->>T: Peticiones HTTP y handshake TLS con IP fijada
        S->>O: stdin targets y puertos permitidos
        O->>T: TCP connect concurrente y muestras de latencia
        O-->>S: JSON Lines
        S->>S: Evaluar reglas y armar rawReport
        S->>A: POST /internal/v1/scans/id/result (HMAC)
    end
    A->>M: insertOne scan_reports
    A->>P: BEGIN fn_complete_scan + fn_register_finding x N COMMIT
    P->>P: trg_findings_recompute_health
    A-->>S: 200 accepted
```

> El estado `running` lo registra la API al recibir `202` del scanner (columna `dispatched_at`). Si el scanner responde `429 SCANNER_BUSY`, el trabajo permanece en `queued` y se reintenta en el siguiente ciclo del dispatcher.

### 6.3 Flujo de alertas con RAG

```mermaid
flowchart TD
    f["Hallazgo nuevo o escalado - high o critical"] --> emb["Embedding Gemini del hallazgo"]
    emb --> q["Busqueda en Qdrant nightowl_kb - top 5, filtro rule_codes"]
    q --> th{"score mayor o igual a 0.70"}
    th -->|"si"| pr["Prompt versionado con contexto recuperado"]
    th -->|"no"| gen["Prompt generico - grounded false"]
    pr --> gm["Gemini - salida JSON"]
    gen --> gm
    gm --> val{"Valida esquema zod"}
    val -->|"no, 1 reintento"| gm
    val -->|"falla"| fb["Remediacion del playbook estatico"]
    val -->|"ok"| save["UPDATE findings ai_summary y remediation"]
    fb --> save
    save --> audit["Mongo ai_generations"]
    save --> outbox["INSERT event_outbox"]
    outbox --> wh["Webhook firmado a nightowl-n8n"]
    wh --> sev{"Severidad"}
    sev -->|"critical"| tg["wf-02 Telegram inmediato"]
    sev -->|"high"| dg["wf-03 Digest diario"]
    tg --> sh["wf-04 Google Sheets mensual"]
    dg --> sh
```

### 6.4 Máquina de estados de `scan_jobs`

```mermaid
stateDiagram-v2
    [*] --> queued
    queued --> running: scanner responde 202
    queued --> queued: scanner 429, reintento
    queued --> rejected: validacion previa falla
    running --> completed
    running --> failed
    running --> timeout: fn_expire_stale_scans o timeout del scanner
    running --> rejected: SSRF guard
    completed --> [*]
    failed --> [*]
    timeout --> [*]
    rejected --> [*]
```

El trigger `trg_scan_jobs_state_machine` rechaza cualquier transición no listada.

---

## 7. Concurrencia y resiliencia

| Mecanismo | Valor |
|---|---|
| Dispatcher de la API | Cada `SCAN_DISPATCH_INTERVAL_MS` (5000 ms), toma hasta `SCAN_MAX_CONCURRENCY` (4) trabajos con `FOR UPDATE SKIP LOCKED` |
| Concurrencia del scanner | Semáforo de 4 trabajos; el quinto recibe `429 SCANNER_BUSY` |
| Timeout global de trabajo | `SCAN_JOB_TIMEOUT_MS` = 120 000 ms |
| Recolector de huérfanos | `fn_expire_stale_scans()` cada 60 s marca `timeout` los trabajos `running` con `dispatched_at` anterior a 2× `SCAN_JOB_TIMEOUT_MS`, y `failed` los `queued` con más de 30 min sin despacharse |
| Callback del scanner | 5 reintentos con backoff 2 s → 32 s; si fallan, el recolector cierra el trabajo |
| Outbox de eventos | Ver §5.7 |
| Apagado ordenado | `SIGTERM`: la API deja de despachar, espera 10 s a peticiones en curso y cierra pools |
