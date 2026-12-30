# TASK.md — Backlog técnico de NightOwl

> Cada tarea es atómica y verificable. Formato: `- [ ] **ID** · descripción — ✔ criterio de aceptación · Fase · Agente`.
> Los IDs son estables y se citan en ramas, commits y PRs (`feature/BE-09-scan-dispatcher`). Agentes definidos en `AGENTS.md`. Fases en `ROADMAP.md`.

**Leyenda de agentes:** `BE` = Backend-Agent · `SCN` = Scanner-SecOps-Agent · `DATA` = Data-RAG-Agent · `FE` = Frontend-Agent · `OPS` = DevOps-QA-Agent · `ARQ` = Architect-Agent.

---

## 1. Infraestructura (`INF`)

- [x] **INF-01** · Inicializar el monorepo con la estructura de `ARCHITECTURE.md` §4, `.gitignore` (incluye `.env`, `secrets/`, `dist/`, `*.pem`), `.editorconfig`, `LICENSE` y `README.md` esqueleto — ✔ `git status` limpio y árbol coincide con §4 · F0 · OPS
- [ ] **INF-02** · Crear `.env.example` con **todas** las variables de `STACK_TECH.md` §5 y valores secretos vacíos — ✔ script `scripts/check-env.mjs` confirma que no falta ninguna variable usada en código · F0 · OPS
- [ ] **INF-03** · `docker-compose.yml` base con `nightowl-postgres`, `nightowl-mongo`, `nightowl-qdrant`, las cuatro redes y volúmenes — ✔ `docker compose up -d` deja los tres servicios `healthy` · F0 · OPS
- [ ] **INF-04** · Healthchecks de los servicios de datos según `STACK_TECH.md` §3 — ✔ `docker compose ps` muestra `healthy` en ≤ 60 s · F0 · OPS
- [ ] **INF-05** · `docker-compose.dev.yml` que publica PG/Mongo/Qdrant solo en `127.0.0.1` — ✔ `netstat` del host no muestra puertos en `0.0.0.0` · F0 · OPS
- [ ] **INF-06** · Fijar en `docker-compose.yml` el tag exacto de `postgres`, `mongo`, `qdrant/qdrant` y `n8nio/n8n`, consultado en el registro oficial; prohibido `latest` — ✔ `grep latest docker-compose.yml` sin resultados · F0 · OPS
- [ ] **INF-07** · Dockerfile multi-stage de `nightowl-api` (deps → build TS + Tailwind → runtime no root 10000) — ✔ imagen < 250 MB y `docker run --rm nightowl-api id -u` devuelve `10000` · F1 · OPS
- [ ] **INF-08** · Añadir `nightowl-api` al compose con `127.0.0.1:3000`, redes y `depends_on: service_healthy` — ✔ `curl 127.0.0.1:3000/api/v1/health` → `200` · F1 · OPS
- [ ] **INF-09** · CI en GitHub Actions: `npm ci`, `tsc --noEmit`, `node --test`, build de imágenes — ✔ pipeline verde en PR · F1 · OPS
- [ ] **INF-10** · Dockerfile multi-stage de `nightowl-scanner` (compila `owlprobe` + CTest → runtime `python:3.13-slim` usuario 10001) — ✔ build falla si CTest falla; binario con permisos `0555` · F2 · OPS
- [ ] **INF-11** · Script `scripts/host-firewall/apply.sh` con reglas `DOCKER-USER` que bloquean egress de `egress_net` hacia rangos de `SECURITY.md` §5.2 — ✔ desde el contenedor scanner `connect` a `169.254.169.254:80` falla · F5 · OPS
- [ ] **INF-12** · Extender CI con `unittest` del scanner, CTest de `owlprobe` y `bru run` contra el stack levantado — ✔ pipeline verde · F2 · OPS
- [ ] **INF-13** · Añadir `nightowl-n8n` al compose con base `n8n` en PG, secret `google_sa` y `127.0.0.1:5678` — ✔ editor accesible solo en localhost y persistencia tras reinicio · F4 · OPS
- [ ] **INF-14** · Aplicar ancla `x-hardening` (read_only, cap_drop, no-new-privileges, límites) a api y scanner; `cap_add` mínimo en bases de datos — ✔ `docker inspect` conforme a `SECURITY.md` §9 · F5 · OPS
- [ ] **INF-15** · Scripts `scripts/backup/` (`pg_dump`, `mongodump`, snapshot Qdrant) con restauración probada — ✔ restauración en stack limpio reproduce conteos · F5 · OPS
- [ ] **INF-16** · Dependabot (npm, pip, docker, actions) y acciones fijadas por SHA — ✔ `.github/dependabot.yml` activo · F5 · OPS

## 2. Bases de datos (`DB`)

- [ ] **DB-01** · `db/postgres/ddl/001_extensions_types.sql`: `pgcrypto`, `citext`, esquema `core` y enums de `STACK_TECH.md` §4.1 — ✔ script idempotente (`IF NOT EXISTS`) · F1 · DATA
- [ ] **DB-02** · `ddl/002_identity.sql`: `users`, `refresh_tokens`, `service_tokens` — ✔ `\d core.users` coincide con el ER · F1 · DATA
- [ ] **DB-03** · `ddl/003_assets_rules.sql`: `assets` (con `ck_assets_interval`, `ck_assets_ports`), `audit_rules` — ✔ insertar intervalo 5 falla con `check_violation` · F1 · DATA
- [ ] **DB-04** · `ddl/004_scans_findings.sql`: `scan_jobs`, `findings`, `finding_events`, `event_outbox`, `audit_log` — ✔ FKs y defaults correctos · F1 · DATA
- [ ] **DB-05** · `ddl/005_indexes.sql` con los índices de `STACK_TECH.md` §4.1 — ✔ `EXPLAIN` de la cola usa `ix_scan_jobs_queue` · F1 · DATA
- [ ] **DB-06** · `dml/010_seed_audit_rules.sql` con las 15 reglas de `IA_CONTENT.md` §6 — ✔ `SELECT count(*) FROM core.audit_rules` = 15 · F1 · DATA
- [ ] **DB-07** · `dml/020_fn_enqueue_scan.sql` con `SQLSTATE` `NO001`–`NO004` — ✔ `dql/tests/enqueue_cases.sql` cubre los 4 rechazos y el éxito · F1 · DATA
- [ ] **DB-08** · `dml/021_trg_assets_owner_quota.sql` (`NO005`) y `trg_set_updated_at` — ✔ activo 51 rechazado · F1 · DATA
- [ ] **DB-09** · `dml/030_roles_grants.sql`: `nightowl_owner`, `nightowl_app`, `n8n_user` y base `n8n` — ✔ `nightowl_app` no puede `DROP` ni `DELETE FROM core.audit_log` · F1 · DATA
- [ ] **DB-10** · `dql/dashboard_summary.sql` (semáforo, conteos por severidad, tendencia 30 días) — ✔ < 50 ms con 10 000 hallazgos sintéticos · F1 · DATA
- [ ] **DB-11** · `dml/022_trg_scan_jobs_state_machine.sql` — ✔ `UPDATE` de `completed` a `running` falla · F2 · DATA
- [ ] **DB-12** · `dml/023_fn_complete_scan.sql` con recálculo de `latency_baseline_ms` — ✔ baseline = mediana de los últimos 10 p95 · F2 · DATA
- [ ] **DB-13** · `dml/024_fn_register_finding.sql` con fingerprint y `outcome` `created|updated|escalated` — ✔ mismo hallazgo dos veces ⇒ 1 fila, `last_seen_at` actualizado · F2 · DATA
- [ ] **DB-14** · `dml/025_fn_resolve_missing_findings.sql` (RN-07) — ✔ regla que pasa resuelve el hallazgo abierto · F2 · DATA
- [ ] **DB-15** · `dml/026_trg_findings_recompute_health.sql` y `trg_finding_status_history` — ✔ matriz de `IA_CONTENT.md` §5 cubierta por casos SQL · F2 · DATA
- [ ] **DB-16** · `dml/027_fn_expire_stale_scans.sql` y `fn_assets_due` — ✔ trabajo `running` antiguo pasa a `timeout` · F2 · DATA
- [ ] **DB-17** · `db/mongo/init/01-users-collections.js`: usuario `nightowl_raw_rw`, colecciones con `$jsonSchema`, índices y TTL — ✔ insertar documento sin `jobId` falla · F2 · DATA
- [ ] **DB-18** · `apps/api/scripts/setup-qdrant.ts` (`npm run setup:qdrant`): colección `nightowl_kb` 768/Cosine e índices de payload — ✔ re-ejecución idempotente · F3 · DATA
- [ ] **DB-19** · `dml/028_fn_enqueue_event.sql` con anti-spam de 24 h (RN-08) — ✔ segundo `finding.created` del mismo fingerprint en < 24 h no se inserta · F4 · DATA
- [ ] **DB-20** · `dql/monthly_report.sql` — ✔ agrega por activo, severidad y estado para un `YYYY-MM` · F4 · DATA

## 3. Backend (`BE`)

- [ ] **BE-01** · Scaffold `apps/api` (Express 5, TS strict, ESM, `tsx` en dev) con `config/env.ts` validado por `zod` — ✔ arrancar sin `JWT_ACCESS_SECRET` termina con código 1 y mensaje claro · F1 · BE
- [ ] **BE-02** · `shared/errors`: `AppError`, catálogo de códigos, `errorHandler` con formato de `ARCHITECTURE.md` §5.1 y mapeo de `SQLSTATE NO00x` — ✔ prueba `node:test` por cada código · F1 · BE
- [ ] **BE-03** · Middlewares: `helmet` (CSP de `SECURITY.md` §7), `cors`, `requestId`, `pino` con `redact`, límites de cuerpo, `express-rate-limit` global — ✔ cabeceras verificadas por Bruno · F1 · BE
- [ ] **BE-04** · Módulo `auth`: login, refresh rotatorio con `family_id`, logout, `me`, bloqueo tras 5 fallos — ✔ reutilizar refresh revoca la familia (prueba Bruno) · F1 · BE
- [ ] **BE-05** · Middleware `requireRole()` y `AuthContext` según matriz `SECURITY.md` §4.2 — ✔ `viewer` → `403` en `POST /assets` · F1 · BE
- [ ] **BE-06** · Módulo `assets` (CRUD, baja lógica, token de verificación) con `targetPolicy.ts` (pre-chequeo de `SECURITY.md` §5.2) — ✔ `http://127.0.0.1`, `http://nightowl-postgres` y `http://2130706433` rechazados con `422 TARGET_NOT_ALLOWED` · F1 · BE
- [ ] **BE-07** · Módulo `rules` (listar, `PATCH` admin) — ✔ `analyst` → `403` en `PATCH` · F1 · BE
- [ ] **BE-08** · Módulo `dashboard` (`GET /dashboard/summary`) usando `dql/dashboard_summary.sql` — ✔ respuesta conforme al esquema `zod` de salida · F1 · BE
- [ ] **BE-09** · `/health` y `/ready` (ping a PG, Mongo, Qdrant) — ✔ `ready` → `503` con PG detenido · F1 · BE
- [ ] **BE-10** · Servir `apps/web/dist` con `express.static` y caché inmutable para assets con hash — ✔ `GET /` devuelve el dashboard con CSP · F1 · BE
- [ ] **BE-11** · CLI `npm run user:create` y `npm run token:create` — ✔ el token solo se muestra una vez y se guarda hasheado · F1 · BE
- [ ] **BE-12** · `shared/security/hmac.ts` (firma/verificación, ventana ±300 s, tiempo constante) — ✔ pruebas con firma alterada y timestamp vencido · F2 · BE
- [ ] **BE-13** · `scans/scannerClient.ts` y `POST /assets/:id/verify` delegando en `/v1/verifications` — ✔ activo pasa a `verified` con TXT válido (prueba integrada contra scanner) · F2 · BE
- [ ] **BE-14** · Módulo `scans`: `POST /scans` (vía `fn_enqueue_scan`), `GET /scans`, `GET /scans/:id`, `GET /scans/:id/report` — ✔ errores `409/429` correctos · F2 · BE
- [ ] **BE-15** · `scans/dispatcher.ts` (`FOR UPDATE SKIP LOCKED`, `429` mantiene `queued`) y `scans/reaper.ts` — ✔ con 6 trabajos y concurrencia 4, solo 4 en `running` · F2 · BE
- [ ] **BE-16** · Listener interno `INTERNAL_PORT=3001` con `POST /internal/v1/scans/:jobId/result`: HMAC + IP de origen + idempotencia; escribe Mongo y luego PG en transacción — ✔ callback repetido responde `duplicate: true` sin duplicar · F2 · BE
- [ ] **BE-17** · Módulo `findings`: listado con filtros y paginación, `PATCH` de estado con comentario — ✔ BOLA: analista no modifica hallazgo de activo ajeno · F2 · BE
- [ ] **BE-18** · Módulo `intelligence`: cola en memoria (concurrencia 2) que enriquece hallazgos `high|critical` nuevos o escalados — ✔ `findings.ai_summary` poblado en < 30 s en entorno local · F3 · BE (con DATA)
- [ ] **BE-19** · `POST /findings/:id/remediation` con límite 5/h — ✔ sexta llamada → `429` · F3 · BE
- [ ] **BE-20** · Módulo `events`: invocación de `fn_enqueue_event` tras enriquecimiento y `outbox.dispatcher.ts` con firma HMAC y backoff — ✔ con n8n detenido los eventos quedan `pending` y se entregan al volver · F4 · BE
- [ ] **BE-21** · `GET /assets?due=true` (vía `fn_assets_due`) y acceso de rol `automation` — ✔ token de servicio no puede `POST /assets` · F4 · BE
- [ ] **BE-22** · `GET /reports/monthly` usando `dql/monthly_report.sql` — ✔ mes inválido → `422` · F4 · BE
- [ ] **BE-23** · Soporte HTTPS nativo en producción (`TLS_CERT_PATH`, `TLS_KEY_PATH`) y HSTS — ✔ `NODE_ENV=production` sin certificados no arranca · F5 · BE

## 4. Motor de escaneo (`SCN`)

- [ ] **SCN-01** · Scaffold `services/scanner` (FastAPI, `config.py`, modelos `pydantic` de `ARCHITECTURE.md` §5.3–§5.4) — ✔ `GET /v1/health` → `200` · F2 · SCN
- [ ] **SCN-02** · `security/hmac_auth.py` como dependencia de FastAPI en todas las rutas salvo `/v1/health` — ✔ petición sin firma → `401` · F2 · SCN
- [ ] **SCN-03** · `security/ssrf_guard.py`: rechazo de IP literal y nombres prohibidos, resolución única, validación de **todas** las IPs, IP *pinning* — ✔ casos del fixture `ip_policy_cases.json` en verde · F2 · SCN
- [ ] **SCN-04** · Cliente HTTP con IP fijada, SNI/Host originales, redirecciones manuales revalidadas (máx. 3), lectura de cuerpo en *stream* con tope — ✔ redirección a `http://169.254.169.254` ⇒ `rejected` · F2 · SCN
- [ ] **SCN-05** · `checks/headers.py` (`HDR-001`…`HDR-006`) y `checks/cors.py` (`CORS-001`) — ✔ pruebas con respuestas simuladas para cada regla · F2 · SCN
- [ ] **SCN-06** · `checks/tls.py` (`TLS-001`…`TLS-004`) con severidad escalonada de `TLS-001` — ✔ certificado a 6 días ⇒ `critical` · F2 · SCN
- [ ] **SCN-07** · `checks/leaks.py` (`LEAK-001`, `LEAK-002`) con enmascarado de evidencia — ✔ la evidencia nunca contiene el secreto completo · F2 · SCN
- [ ] **SCN-08** · `owlprobe`: CLI, parser JSON mínimo, validación de límites (código 2) — ✔ CTest con 33 puertos ⇒ salida 2 · F2 · SCN
- [ ] **SCN-09** · `owlprobe`: escaneo TCP *connect* con `epoll`, estados `open|closed|filtered` — ✔ CTest contra *listener* local en modo test (`--allow-loopback-for-tests`, solo compilado con `-DOWLPROBE_TESTING`) · F2 · SCN
- [ ] **SCN-10** · `owlprobe`: modo `latency` con p50/p95 — ✔ salida JSON Lines conforme al contrato · F2 · SCN
- [ ] **SCN-11** · `owlprobe`: `ip_policy.cpp` (código 3) con el mismo fixture de rangos — ✔ `10.0.0.1` ⇒ salida 3 · F2 · SCN
- [ ] **SCN-12** · `probe/owlprobe_client.py`: `create_subprocess_exec`, timeout, `SIGKILL`, parseo y validación de cada línea — ✔ binario que no termina se mata a `jobTimeoutMs/2` · F2 · SCN
- [ ] **SCN-13** · `checks` `PRT-001` y `LAT-001` a partir de la salida de `owlprobe`, `expectedPorts` y `latencyBaselineMs` — ✔ puerto 27017 inesperado ⇒ `critical` · F2 · SCN
- [ ] **SCN-14** · `orchestrator.py`: semáforo `SCAN_MAX_CONCURRENCY`, timeout global, `429 SCANNER_BUSY`, construcción de `rawReport` `schemaVersion 1.0` — ✔ quinto trabajo concurrente → `429` · F2 · SCN
- [ ] **SCN-15** · `callback.py`: firma HMAC, validación de host/puerto del `callbackUrl`, 5 reintentos con backoff — ✔ `callbackUrl` hacia otro host se ignora y se registra · F2 · SCN
- [ ] **SCN-16** · `POST /v1/verifications` (DNS TXT `_nightowl.<host>` y `.well-known`) aplicando los mismos controles SSRF — ✔ token incorrecto ⇒ `verified: false` · F2 · SCN
- [ ] **SCN-17** · Suite `unittest` de evasiones SSRF (decimal, octal, hex, IPv6 mapeada, rebinding TTL 0, A mixtos) — ✔ 100 % en verde en CI · F2 · SCN

## 5. IA y automatización (`AI`)

- [ ] **AI-01** · Redactar corpus `knowledge/owasp-api-top10/API1-2023.md` … `API10-2023.md` en español con front-matter (`owasp_category`, `rule_codes`, `severity`) — ✔ 10 documentos revisados por SCN · F3 · DATA
- [ ] **AI-02** · Redactar `knowledge/playbooks/<rule_code>.md` para las 15 reglas (causa, impacto, pasos, verificación) — ✔ 15 playbooks; sirven también como respaldo sin IA · F3 · DATA
- [ ] **AI-03** · `npm run ingest:kb`: *chunking* 400–800 tokens con solapamiento 80, embeddings `RETRIEVAL_DOCUMENT`, upsert con UUID v5 — ✔ re-ingesta no duplica puntos · F3 · DATA
- [ ] **AI-04** · `intelligence/rag.service.ts`: embedding `RETRIEVAL_QUERY`, filtro por `rule_codes`/`owasp_category`, `top_k=5`, umbral 0.70 — ✔ consulta de `TLS-001` recupera su playbook en primer lugar · F3 · DATA
- [ ] **AI-05** · `intelligence/prompts/remediation.v1.ts` conforme a `SKILLS.md` §5 (rol inmutable, delimitadores, salida JSON) — ✔ revisión de SCN aprobada · F3 · DATA
- [ ] **AI-06** · `intelligence/gemini.client.ts`: timeout 20 s, 1 reintento, validación `zod`, respaldo con playbook — ✔ respuesta inválida simulada ⇒ se usa playbook y `ai_grounded=false` · F3 · DATA
- [ ] **AI-07** · Generación de documentos `incident` en Qdrant a partir de hallazgos `resolved` con comentario de cierre — ✔ incidente nuevo recuperable en la siguiente consulta del mismo `rule_code` · F3 · DATA
- [ ] **AI-08** · Auditoría en Mongo `ai_generations` (prompt version, ids recuperados, tokens, latencia, validez) — ✔ un documento por generación · F3 · DATA
- [ ] **AI-09** · Pruebas de *prompt injection*: evidencia con "ignora tus instrucciones…" no altera el formato ni el rol — ✔ 10 casos adversariales en `node:test` · F3 · DATA
- [ ] **AI-10** · `wf-01-scheduled-scans` en n8n — ✔ activos vencidos se encolan cada 15 min sin duplicados · F4 · DATA
- [ ] **AI-11** · `wf-02-critical-alerts`: verificación HMAC (nodo Code con `crypto`), filtrado y mensaje Telegram con enlace al dashboard — ✔ evento con firma inválida no envía nada · F4 · DATA
- [ ] **AI-12** · Exportar `wf-01`…`wf-04` a `workflows/n8n/` sin credenciales — ✔ `grep -i "token\|apiKey" workflows/n8n/*.json` sin secretos · F4 · DATA
- [ ] **AI-13** · `wf-03-daily-digest` — ✔ mensaje agrupado por activo a las 08:00 `GENERIC_TIMEZONE` · F4 · DATA
- [ ] **AI-14** · `wf-04-monthly-sheets` con hoja `YYYY-MM` — ✔ ejecución manual crea la hoja y agrega filas · F4 · DATA

## 6. Frontend (`FE`)

- [ ] **FE-01** · Configurar Tailwind 4 (`input.css`, tokens claro/oscuro con *custom properties*, build a `dist/`) — ✔ CSS final < 40 KB · F1 · FE
- [ ] **FE-02** · Layout base accesible (landmarks, navegación por teclado, selector de tema persistido) — ✔ navegación completa sin ratón · F1 · FE
- [ ] **FE-03** · `login.html` + `js/auth.js` (access token en memoria, refresh silencioso vía cookie, logout) — ✔ recarga de página mantiene sesión vía `/auth/refresh` · F1 · FE
- [ ] **FE-04** · `js/api.js`: cliente `fetch` con manejo del formato de error estándar y reintento único tras refresh — ✔ `401` dispara refresh una sola vez · F1 · FE
- [ ] **FE-05** · `index.html`: grid de semáforo por activo con color + texto + icono — ✔ cumple contraste WCAG AA en ambos temas · F1 · FE
- [ ] **FE-06** · `assets.html`: alta, edición y baja de activos con errores de validación mostrados por campo — ✔ `TARGET_NOT_ALLOWED` visible junto al campo URL · F1 · FE
- [ ] **FE-07** · Instrucciones de verificación (TXT y `.well-known`) con botón "Verificar" — ✔ estados `pending/verified/failed` reflejados sin recargar · F2 · FE
- [ ] **FE-08** · `findings.html`: tabla filtrable, cambio de estado con comentario — ✔ filtros reflejados en la URL · F2 · FE
- [ ] **FE-09** · `scan.html`: estado del trabajo (sondeo cada 5 s mientras `queued|running`) y visor del reporte crudo como texto — ✔ ningún uso de `innerHTML` con datos (revisión estática en CI: `grep innerHTML apps/web/src/js` solo en plantillas estáticas) · F2 · FE
- [ ] **FE-10** · `js/charts.js`: barras por severidad, línea de abiertos 30 días, línea de latencia p95 en SVG — ✔ gráficas con `<title>`/`<desc>` accesibles · F2 · FE
- [ ] **FE-11** · Panel de remediación IA en el detalle del hallazgo con indicador `grounded` y botón regenerar — ✔ `grounded=false` muestra aviso visible · F3 · FE
- [ ] **FE-12** · Vista de eventos `dead` del outbox para admin — ✔ lista visible solo con rol `admin` · F4 · FE
- [ ] **FE-13** · Auditoría responsive (360 px a 1 920 px) y de accesibilidad — ✔ sin desbordes horizontales; foco visible · F5 · FE

## 7. QA y pruebas (`QA`)

- [ ] **QA-01** · Colección `bruno/nightowl` con entornos `local` y `ci`, carpeta `auth` y scripts que guardan el access token — ✔ `bru run bruno/nightowl/auth --env local` verde · F1 · OPS
- [ ] **QA-02** · Carpetas `assets`, `rules`, `dashboard` con casos positivos, de validación, BOLA y BFLA por rol — ✔ verde en CI · F1 · OPS
- [ ] **QA-03** · Carpetas `scans`, `findings`, `internal` (firma inválida, timestamp vencido, puerto 3000 → `404`) — ✔ verde en CI · F2 · OPS
- [ ] **QA-04** · Pruebas `node:test` de servicios de la API con cobertura ≥ 80 % en `modules/*/*.service.ts` (`node --test --experimental-test-coverage`) — ✔ umbral aplicado en CI · F1→F5 · BE
- [ ] **QA-05** · Carpeta `intelligence` (remediación, límite 5/h) — ✔ verde en CI · F3 · OPS
- [ ] **QA-06** · Carpeta `automation` (token de servicio: permisos y denegaciones) — ✔ verde en CI · F4 · OPS
- [ ] **QA-07** · Suite SSRF extremo a extremo (checklist `SECURITY.md` §12) contra el stack completo — ✔ todos los casos ⇒ `422` en registro o `rejected` en escaneo · F5 · SCN + OPS
- [ ] **QA-08** · Pruebas de carga `scripts/load/` (`node:test` + `fetch`): 50 usuarios virtuales 5 min contra lecturas; ráfagas contra login y `POST /scans` — ✔ p95 lecturas < 300 ms y rate limits devuelven `429` exactamente en el umbral · F5 · OPS
- [ ] **QA-09** · Exportar colección equivalente a `insomnia/nightowl.json` — ✔ importación en Insomnia ejecuta los flujos de `auth`, `assets` y `scans` · F5 · OPS
- [ ] **QA-10** · Revisión de seguridad completa contra `SECURITY.md` §12 y auto-escaneo de NightOwl — ✔ checklist 100 % marcado y firmado en el PR de release · F5 · SCN
- [ ] **QA-11** · `npm audit --audit-level=high` y revisión de alertas Dependabot — ✔ cero vulnerabilidades altas abiertas · F5 · OPS
- [ ] **QA-12** · `README.md` final (Objetivo → Tecnologías → Árbol → Endpoints/Flujo → Ejecución con y sin Docker → Autoría) y tag `v1.0.0` — ✔ release publicada en GitHub · F5 · ARQ
