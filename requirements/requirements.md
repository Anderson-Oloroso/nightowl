# requirements.md — Alcance Funcional y No Funcional de NightOwl

> Documento maestro de requisitos (*Spec First*) que sintetiza el alcance funcional, no funcional, invariantes críticas y exclusiones de **NightOwl**. Si existe conflicto entre documentos, prevalece `docs/SECURITY.md`, luego `docs/IA_CONTENT.md` y luego `docs/ARCHITECTURE.md`.

---

## 1. Propósito y Alcance

**NightOwl** es una plataforma defensiva de auditoría y monitoreo continuo de seguridad para APIs (**Mini-SOC**). Permite a usuarios autorizados registrar endpoints públicos propios, verificar su propiedad, ejecutar comprobaciones automatizadas (HTTP, TLS, CORS, fugas de datos, puertos expuestos y latencia), persistir resultados de forma políglota y generar recomendaciones de remediación fundamentadas en **OWASP API Security Top 10 (2023)** con soporte opcional de IA (RAG).

**Principio rector:** herramienta estrictamente defensiva. Nunca debe operar como escáner de terceros ni como proxy SSRF.

---

## 2. Requisitos Funcionales (`RF`)

| ID | Requisito | Descripción breve | Trazabilidad |
| :--- | :--- | :--- | :--- |
| `RF-01` | **Autenticación y RBAC** | Inicio de sesión con JWT de acceso (`15m`) en memoria y refresh token rotatorio en cookie `HttpOnly` (`7d`), bloqueo tras 5 intentos fallidos, roles `viewer`, `analyst`, `admin` y `automation` (n8n vía token de servicio hasheado). | `SECURITY.md` §4, `ARCHITECTURE.md` §5.2 |
| `RF-02` | **Registro y verificación de activos** | Alta, edición y baja lógica de activos (FQDN público), generación de token `nv_<32 hex>` almacenado como hash y verificación obligatoria vía DNS `TXT _nightowl.<host>` o `/.well-known/nightowl-verify.txt` con caducidad de 30 días. | `IA_CONTENT.md` §4 (`RN-01`), `SECURITY.md` §5.1 |
| `RF-03` | **Catálogo de reglas de auditoría** | Gestión del conjunto inicial de 15 reglas (`HDR-001..006`, `CORS-001`, `TLS-001..004`, `LAT-001`, `PRT-001`, `LEAK-001..002`), permitiendo listarlas a `viewer+` y activar/ajustar severidad por defecto a `admin`. | `IA_CONTENT.md` §6, `TASK.md` (`DB-06`, `BE-07`) |
| `RF-04` | **Encolado y ejecución de escaneos** | Encolado transaccional (`POST /api/v1/scans` → `202`), dispatcher sobre PostgreSQL (`FOR UPDATE SKIP LOCKED`), ejecución aislada en `nightowl-scanner` (Python/FastAPI + `owlprobe` C++20) y callback firmado en listener interno `:3001`. | `ARCHITECTURE.md` §5.3–§5.5, §6.2 |
| `RF-05` | **Persistencia políglota** | Estado transaccional e invariantes en PostgreSQL 17 (`core`), reportes crudos (`scan_reports`, TTL 90 d) y auditoría IA (`ai_generations`, TTL 365 d) en MongoDB 8.0, y base vectorial `nightowl_kb` (768 dims, Cosine) en Qdrant. | `STACK_TECH.md` §4, `DECISIONS.md` (`ADR-001`) |
| `RF-06` | **Hallazgos y semáforo de salud** | Normalización con deduplicación por `fingerprint`, resolución automática cuando una regla vuelve a pasar, historial en `finding_events`, cambio de estado manual con comentario y cálculo automático del semáforo (`healthy`, `degraded`, `critical`, `unknown`). | `IA_CONTENT.md` §5, §4 (`RN-07`), `STACK_TECH.md` §4.1 |
| `RF-07` | **Remediaciones IA fundamentadas (RAG)** | Enriquecimiento asíncrono de hallazgos `high|critical` mediante embeddings Gemini + búsqueda Qdrant (`top_k=5`, umbral `>= 0.70`), salida JSON validada con `zod`, indicador `grounded: true/false`, respaldo estático por playbook y regeneración manual limitada (`5/h`). | `IA_CONTENT.md` §4 (`RN-09`), `SKILLS.md` §5, `DECISIONS.md` (`ADR-011`) |
| `RF-08` | **Automatización y alertas (`n8n`)** | Despacho confiable desde `event_outbox` con firma HMAC y backoff exponencial hacia `wf-01` (escaneos programados), `wf-02` (alertas `critical` en Telegram), `wf-03` (digest diario `high`) y `wf-04` (reporte mensual en Google Sheets). | `ARCHITECTURE.md` §5.7–§5.8, `STACK_TECH.md` §2.7 |
| `RF-09` | **Dashboard web bitema** | Interfaz ligera (`login`, `index`, `assets`, `findings`, `scan`) en HTML5 + Tailwind CSS 4 + JS Vanilla (ES Modules) con identidad **Obsidian Amethyst** (modo noche y día), semáforo accesible y gráficas SVG nativas servidas por `nightowl-api`. | `STACK_TECH.md` §2.9, `DECISIONS.md` (`ADR-005`) |
| `RF-10` | **Observabilidad y reportería** | Endpoints `/health` y `/ready`, logs estructurados con `pino` (con redacción de secretos y `requestId`), auditoría `audit_log` *append-only*, vista de eventos `dead` del outbox para `admin` y endpoint `/reports/monthly?month=YYYY-MM`. | `ARCHITECTURE.md` §5.2, `SECURITY.md` §6.4, §10 |

---

## 3. Requisitos No Funcionales (`RNF`)

| ID | Categoría | Criterio objetivo | Trazabilidad |
| :--- | :--- | :--- | :--- |
| `RNF-01` | **Seguridad defensiva y anti-SSRF** | Validación de rangos prohibidos IPv4/IPv6 idéntica en TS, Python y C++ (`ip_policy_cases.json`), resolución DNS única con IP *pinning*, redirecciones manuales revalidadas (máx. 3), anti-BOLA/BFLA/BOPLA y sanitización anti-Prompt Injection. | `SECURITY.md` §3, §5, §8 |
| `RNF-02` | **Aislamiento y mínimo privilegio** | 4 redes Docker (`edge_net`, `backend_net`, `scan_net`, `egress_net`); `nightowl-scanner` sin acceso a `backend_net` ni credenciales de BD; contenedores no root (`10000`/`10001`), `read_only: true`, `cap_drop: [ALL]`, `no-new-privileges`, sin `docker.sock` y reglas host `DOCKER-USER`. | `SECURITY.md` §5.8, §9, `ARCHITECTURE.md` §3 |
| `RNF-03` | **Rendimiento y límites** | Lecturas p95 `< 300 ms` bajo 50 usuarios virtuales (`QA-08`); consulta de dashboard `< 50 ms` con 10 000 hallazgos (`DB-10`); concurrencia global de escaneo `4`; timeouts estrictos (HTTP `10 s`, TLS `5 s`, trabajo `120 s`, Gemini `20 s`, n8n `5 s`). | `SECURITY.md` §5.7, `ROADMAP.md` (Fase 5) |
| `RNF-04` | **Resiliencia e idempotencia** | Callbacks y eventos idempotentes por `jobId`/`eventId`; recolector `fn_expire_stale_scans()` cada 60 s; outbox persistente con 10 reintentos antes de pasar a `dead`; apagado ordenado ante `SIGTERM`. | `ARCHITECTURE.md` §1.1, §7 |
| `RNF-05` | **Accesibilidad y seguridad web** | HTML5 semántico, navegación por teclado, contraste WCAG AA en modo claro/oscuro, color nunca como único indicador del semáforo, CSP estricta sin `unsafe-inline` y prohibición de `innerHTML` con datos externos. | `SECURITY.md` §7, `SKILLS.md` §2.6 |
| `RNF-06` | **Calidad y pruebas** | Cobertura `>= 80 %` en `modules/*/*.service.ts` (`node:test`), pruebas unitarias Python (`unittest`), CTest en `owlprobe` (fallo de build si falla), casos SQL en `dql/tests/` y colección Bruno ejecutable en CI. | `SKILLS.md` §4, `TASK.md` (`QA-01..QA-08`) |
| `RNF-07` | **Secretos y cadena de suministro** | Cero secretos en Git ni en exportaciones n8n; solo `.env.example` versionado; tags Docker exactos (prohibido `latest`); `npm ci`, `pip --require-hashes`, Dependabot y `npm audit --audit-level=high` en verde. | `SECURITY.md` §6, §11 |

---

## 4. Invariantes Críticas (`RN-01` a `RN-11`)

Resumen operativo (detalle normativo en `docs/IA_CONTENT.md` §4):

| Código | Regla innegociable | Capa principal de aplicación |
| :--- | :--- | :--- |
| `RN-01` | Sin verificación de propiedad no hay escaneo. | PL/pgSQL (`fn_enqueue_scan`) + API |
| `RN-02` | Solo destinos IP públicos (sin privadas, loopback, CGNAT, link-local ni redes Docker). | API + Scanner (IP *pinning*) + `owlprobe` + Docker + `DOCKER-USER` |
| `RN-03` | Máximo un escaneo activo (`queued \| running`) por activo. | Índice único parcial `uq_scan_jobs_active_asset` |
| `RN-04` | Intervalo mínimo de 15 min y máximo 48 escaneos/24 h por activo. | PL/pgSQL (`fn_enqueue_scan`) |
| `RN-05` | Solo puertos en `SCAN_ALLOWED_PORTS` (máx. 32), TCP *connect* sin raw sockets. | API (`zod`) + Scanner (`pydantic`) + `owlprobe` |
| `RN-06` | `nightowl-api` es el único escritor de PostgreSQL, MongoDB y Qdrant. | Topología Docker + `ADR-007` |
| `RN-07` | Deduplicación de hallazgos por `fingerprint` y resolución automática al pasar. | PL/pgSQL (`fn_register_finding`, `fn_resolve_missing_findings`) |
| `RN-08` | `critical` → Telegram inmediato; `high` → digest diario; anti-spam 24 h salvo escalamiento. | PL/pgSQL (`fn_enqueue_event`) + n8n |
| `RN-09` | IA fundamentada en Qdrant (`>= 0.70`); sin contexto → `grounded: false` y sin CVEs inventados. | `intelligence/rag.service.ts` + validación `zod` |
| `RN-10` | Contenido del objetivo tratado como dato no confiable (truncado y delimitado). | `intelligence/prompts/` |
| `RN-11` | Cero secretos versionados en Git o en flujos n8n exportados. | `.gitignore` + CI + secret scanning |

---

## 5. Fuera de Alcance Explícito

- Escaneo de activos de terceros sin verificación de propiedad comprobable.
- Escaneo SYN o uso de *raw sockets* (`CAP_NET_RAW` / `CAP_NET_ADMIN`).
- Tecnologías fuera de `docs/STACK_TECH.md` §1 sin ADR aprobado: **React**, **Kubernetes**, **Redis**, brokers de mensajería externos, ORMs pesados, librerías de gráficos de terceros y Nginx (Express sirve estáticos).
- Operación multi-organización (v1 es mono-organización) y despliegue multi-instancia de `nightowl-api` (rate limiting en memoria, ver `ADR-006`).

---

## 6. Trazabilidad Documental

| Documento | Contenido autoritativo |
| :--- | :--- |
| [docs/IA_CONTENT.md](../docs/IA_CONTENT.md) | Visión, glosario, `RN-01..RN-11`, semáforo y catálogo de 15 reglas |
| [docs/ARCHITECTURE.md](../docs/ARCHITECTURE.md) | Servicios, topología Docker, estructura del monorepo y contratos HTTP/JSON/HMAC |
| [docs/STACK_TECH.md](../docs/STACK_TECH.md) | Stack fijado, paleta Obsidian Amethyst, esquemas PG/Mongo/Qdrant, `.env` y Compose |
| [docs/SECURITY.md](../docs/SECURITY.md) | Modelo de amenazas OWASP API Top 10, anti-SSRF, RBAC, endurecimiento y checklist |
| [docs/DECISIONS.md](../docs/DECISIONS.md) | 11 ADRs aceptados (`ADR-001` a `ADR-011`) |
| [docs/SKILLS.md](../docs/SKILLS.md) | Estándares de código, GitFlow, Conventional Commits, pruebas/Bruno y prompts ROCAV-L |
| [docs/AGENTS.md](../docs/AGENTS.md) | Roles especializados, archivos permitidos y protocolo de escalamiento |
| [docs/TASK.md](../docs/TASK.md) | Backlog atómico de 115 tareas (`INF`, `DB`, `BE`, `SCN`, `AI`, `FE`, `QA`) |
| [docs/ROADMAP.md](../docs/ROADMAP.md) | Plan incremental de Fase 0 (`v0.1.0`) a Fase 5 (`v1.0.0`) |
