# DECISIONS.md — Registro de Decisiones de Arquitectura (ADR)

> Formato: **Contexto → Decisión → Alternativas consideradas → Consecuencias**. Estados posibles: `Propuesta`, `Aceptada`, `Sustituida por ADR-XXX`, `Obsoleta`. Un ADR aceptado no se edita: se sustituye con uno nuevo.

| ADR | Título | Estado | Fecha |
|---|---|---|---|
| ADR-001 | Persistencia políglota: PostgreSQL + MongoDB + Qdrant | Aceptada | 2026-12-05 |
| ADR-002 | Motor de escaneo híbrido Python + C++ | Aceptada | 2026-12-05 |
| ADR-003 | n8n como orquestador externo de automatización | Aceptada | 2026-12-05 |
| ADR-004 | TypeScript estricto sobre Express para el backend central | Aceptada | 2026-12-05 |
| ADR-005 | Tailwind CSS + JavaScript vanilla para el dashboard | Aceptada | 2026-12-05 |
| ADR-006 | PostgreSQL como cola de trabajos (sin broker) e instancia única de API | Aceptada | 2026-12-05 |
| ADR-007 | `nightowl-api` como único escritor de persistencia | Aceptada | 2026-12-05 |
| ADR-008 | Escaneo TCP *connect* sin raw sockets | Aceptada | 2026-12-05 |
| ADR-009 | Monorepo con criterios explícitos de división | Aceptada | 2026-12-05 |
| ADR-010 | Verificación de propiedad obligatoria antes de escanear | Aceptada | 2026-12-05 |
| ADR-011 | RAG y Prompt Engineering dentro de `nightowl-api`, no en n8n | Aceptada | 2026-12-05 |

---

## ADR-001 — Persistencia políglota: PostgreSQL + MongoDB + Qdrant

**Contexto.** NightOwl maneja tres tipos de datos con patrones de acceso muy distintos: (1) estado transaccional con integridad referencial y reglas de transición (usuarios, activos, trabajos, hallazgos); (2) reportes crudos voluminosos, heterogéneos y de esquema evolutivo (cada versión del scanner añade campos); (3) conocimiento semántico consultado por similitud vectorial.

**Decisión.**
- **PostgreSQL 17 + PL/pgSQL** para el estado transaccional. Las invariantes de negocio (RN-01, RN-03, RN-04, RN-07, semáforo) viven en funciones y triggers para que se cumplan aunque exista un error en la capa de aplicación.
- **MongoDB 8.0** para `scan_reports` y `ai_generations`: documentos JSON anidados, validador `$jsonSchema` versionado por `schemaVersion` y TTL nativo para retención.
- **Qdrant** para `nightowl_kb`: búsqueda vectorial con filtros de payload (`rule_codes`, `owasp_category`) indexados.

**Alternativas consideradas.**
| Alternativa | Motivo de descarte |
|---|---|
| Solo PostgreSQL (JSONB + extensión vectorial) | Reduce piezas, pero mezcla cargas OLTP con blobs grandes y búsqueda vectorial en la misma instancia; la extensión vectorial no forma parte del stack definido; TTL requiere jobs manuales. |
| Solo MongoDB | Pierde integridad referencial, transacciones con triggers y la expresividad de PL/pgSQL para la máquina de estados. |
| Guardar reportes crudos en el sistema de archivos | Sin consultas, sin validación de esquema, sin TTL ni backups consistentes. |

**Consecuencias.**
- ➕ Cada motor hace lo que mejor sabe; el esquema relacional se mantiene pequeño y rápido.
- ➕ Las reglas críticas sobreviven a bugs del backend.
- ➖ Tres motores que operar, respaldar y monitorizar (mitigado con Docker Compose, healthchecks y `scripts/backup/`).
- ➖ No hay transacción distribuida: se escribe primero en Mongo (crudo) y luego en PG en una transacción que referencia `raw_report_id`. Un fallo intermedio deja un documento huérfano en Mongo que el TTL elimina; nunca un hallazgo sin reporte.

---

## ADR-002 — Motor de escaneo híbrido Python + C++

**Contexto.** Las auditorías HTTP/TLS requieren un ecosistema rico (parsing de cabeceras, certificados, DNS TXT, HTTP asíncrono). El escaneo de puertos y la medición de latencia requieren alta concurrencia de sockets con consumo mínimo de memoria y temporización precisa, sin depender del *event loop* de Python.

**Decisión.**
- **Python 3.13** (`nightowl-scanner`) orquesta: guardas SSRF, verificación, checks HTTP/TLS/fugas, evaluación de reglas, reporte y callback.
- **C++20** (`owlprobe`) ejecuta TCP *connect* concurrente con `epoll` y muestreo de latencia. Se comunica con Python por **subprocess + JSON por stdin/stdout** (contrato en `ARCHITECTURE.md` §5.5).

**Alternativas consideradas.**
| Alternativa | Motivo de descarte |
|---|---|
| Todo en Python con `asyncio` | Viable, pero la precisión de latencia se degrada con el *event loop* ocupado por TLS/HTTP y el consumo por socket es mayor. |
| Extensión nativa (binding C++ ↔ Python) | Un fallo de memoria en C++ tumbaría el proceso Python; el subprocess aísla fallos y permite límites de tiempo y `SIGKILL`. |
| Todo en C++ | Coste de desarrollo y riesgo de seguridad alto para parsing HTTP/TLS/DNS. |
| Ejecutar binarios de escaneo de terceros | Fuera del stack, superficie de ataque y licencias difíciles de controlar. |

**Consecuencias.**
- ➕ Aislamiento de fallos, límites de recursos por proceso y binario pequeño y auditable.
- ➕ Contrato JSON testeable de forma independiente (CTest y `unittest`).
- ➖ Dos toolchains en la imagen del scanner (mitigado con build multi-stage: el runtime solo contiene Python y el binario).
- ➖ La lista de IPs prohibidas se mantiene en tres lenguajes (mitigado con un vector de pruebas común en `services/scanner/tests/fixtures/ip_policy_cases.json` que usan los tres).

---

## ADR-003 — n8n como orquestador externo de automatización

**Contexto.** NightOwl necesita programar escaneos, enviar alertas por Telegram, construir digests y registrar históricos en Google Sheets. Son integraciones con APIs de terceros que cambian con frecuencia y que el equipo quiere ajustar sin redeploy del backend.

**Decisión.** Usar **n8n** como orquestador externo con cuatro flujos (`wf-01` a `wf-04`). n8n **no contiene lógica de seguridad**: consume la API pública con un token de servicio de rol `automation` y recibe eventos firmados desde el outbox.

**Alternativas consideradas.**
| Alternativa | Motivo de descarte |
|---|---|
| Cron y clientes de Telegram/Sheets dentro de `nightowl-api` | Acopla integraciones volátiles al núcleo; cada cambio de formato de alerta exige release. |
| Cron del sistema operativo | Sin reintentos, sin UI de ejecución, sin credenciales cifradas. |

**Consecuencias.**
- ➕ Cambios de canal o formato de alerta sin tocar código; historial visual de ejecuciones.
- ➕ Si n8n cae, el núcleo sigue funcionando: los eventos esperan en `event_outbox` y los escaneos manuales siguen disponibles.
- ➖ Los flujos deben versionarse manualmente (exportación JSON sin credenciales en `workflows/n8n/`, tarea `AI-12`).
- ➖ Superficie adicional: el editor se publica solo en `127.0.0.1:5678` (`SECURITY.md` §9).

---

## ADR-004 — TypeScript estricto sobre Express para el backend central

**Contexto.** El backend concentra contratos con cinco sistemas (PG, Mongo, Qdrant, scanner, n8n, Gemini). Los errores de forma en esos contratos son la principal fuente de fallos en sistemas distribuidos.

**Decisión.** **Express 5 + TypeScript** con `strict: true`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, ES Modules y tipos inferidos desde esquemas `zod` (`z.infer`), de modo que validación en runtime y tipos en compilación provienen de la misma definición.

**Alternativas consideradas.**
| Alternativa | Motivo de descarte |
|---|---|
| JavaScript con JSDoc | Menor garantía en refactors y en contratos entre módulos. |
| Frameworks con más convenciones sobre Express | Fuera del stack definido. |

**Consecuencias.**
- ➕ Contratos verificables, refactors seguros, autocompletado útil para agentes de IA.
- ➖ Paso de compilación (`tsc`) en build y CI.

---

## ADR-005 — Tailwind CSS + JavaScript vanilla para el dashboard

**Contexto.** El dashboard es interno, con pocas pantallas (semáforo, activos, hallazgos, detalle de escaneo) y requisitos de seguridad estrictos (CSP sin `unsafe-inline`, sin dependencias de runtime).

**Decisión.** **HTML5 semántico + Tailwind CSS 4 (CLI en build) + JavaScript ES Modules**, gráficas en SVG generadas por código propio, servido como estáticos por `nightowl-api`.

**Alternativas consideradas.**
| Alternativa | Motivo de descarte |
|---|---|
| Framework SPA (p. ej. React) | Prohibido por alcance; añade build y dependencias de runtime innecesarias para 5 pantallas. |
| CSS a mano sin utilidades | Más lento de mantener coherente en modo claro/oscuro y responsive. |
| Librería de gráficas | Dependencia de terceros en el navegador; las tres gráficas necesarias son simples. |

**Consecuencias.**
- ➕ CSS final purgado y pequeño; cero JS de terceros en el navegador; CSP estricta posible.
- ➖ Gestión de estado y vistas manual (mitigado con módulos por vista en `apps/web/src/js/views/`).

---

## ADR-006 — PostgreSQL como cola de trabajos (sin broker) e instancia única de API

**Contexto.** Los escaneos deben encolarse y despacharse con concurrencia limitada. El stack no incluye broker de mensajes ni Redis.

**Decisión.** La tabla `scan_jobs` actúa como cola: el dispatcher de `nightowl-api` toma trabajos con `SELECT … FOR UPDATE SKIP LOCKED`; el índice único parcial `uq_scan_jobs_active_asset` impide duplicados. `nightowl-api` se despliega como **instancia única** (el rate limiting en memoria depende de ello).

**Consecuencias.**
- ➕ Transaccionalidad entre encolado y reglas de negocio; cero componentes extra.
- ➕ `SKIP LOCKED` permite escalar a varias instancias en el futuro sin cambiar el modelo de cola.
- ➖ Escalar horizontalmente la API exigirá mover las cuotas de rate limiting a PostgreSQL (registrar un nuevo ADR en ese momento).

---

## ADR-007 — `nightowl-api` como único escritor de persistencia

**Contexto.** El scanner procesa contenido hostil. Si tuviera credenciales de base de datos, un compromiso del scanner comprometería todos los datos.

**Decisión.** `nightowl-scanner` **no tiene credenciales** ni ruta de red hacia `backend_net`. Envía el reporte crudo y los hallazgos en el callback firmado; la API valida, persiste en Mongo y PG.

**Consecuencias.**
- ➕ Radio de impacto mínimo ante RCE en el scanner; un único punto de validación de datos.
- ➖ Callbacks más pesados (reporte crudo limitado a 2 MB; la API rechaza cuerpos mayores en `/internal/v1`).

---

## ADR-008 — Escaneo TCP *connect* sin raw sockets

**Contexto.** Los escaneos SYN requieren `CAP_NET_RAW`, son más intrusivos y se asocian a actividad ofensiva.

**Decisión.** `owlprobe` usa exclusivamente `connect()` no bloqueante. Los estados son `open`, `closed`, `filtered`.

**Consecuencias.**
- ➕ El contenedor corre con `cap_drop: [ALL]`; tráfico equivalente a un cliente legítimo.
- ➖ Algo más lento y visible en logs del objetivo: aceptable porque el objetivo es del propio usuario.

---

## ADR-009 — Monorepo con criterios explícitos de división

**Contexto.** La metodología de ingeniería del autor prefiere repositorios hermanos (`-frontend`, `-backend`, `-n8n-rag`) cuando la escala lo exige. En la fase inicial, los contratos entre servicios cambian a diario.

**Decisión.** **Monorepo** con límites de directorio estrictos (`apps/`, `services/`, `db/`, `workflows/`, `knowledge/`) y propiedad por agente (`AGENTS.md`). Se dividirá en `nightowl-backend`, `nightowl-frontend`, `nightowl-scanner` y `nightowl-n8n-rag` cuando se cumpla **cualquiera** de: (a) equipos distintos con ciclos de release independientes, (b) el scanner se despliega en un host separado, (c) CI supera 15 minutos.

**Consecuencias.**
- ➕ Cambios de contrato atómicos en un solo PR; documentación única.
- ➖ Requiere disciplina de límites (verificada en revisión de PR por el agente propietario).

---

## ADR-010 — Verificación de propiedad obligatoria antes de escanear

**Contexto.** Sin verificación, NightOwl sería un servicio de escaneo de terceros con implicaciones legales y de abuso.

**Decisión.** Ningún escaneo (pasivo ni activo) se ejecuta sobre activos no verificados por DNS TXT o archivo `.well-known`, con caducidad de 30 días (`SECURITY.md` §5.1). La regla vive en PL/pgSQL (`fn_enqueue_scan`) además de en la API.

**Consecuencias.**
- ➕ Elimina el principal vector de abuso; trazabilidad en `audit_log`.
- ➖ Fricción de onboarding (mitigada con instrucciones paso a paso en la UI, tarea `FE-07`).

---

## ADR-011 — RAG y Prompt Engineering dentro de `nightowl-api`, no en n8n

**Contexto.** n8n ofrece nodos de IA, pero los prompts, la validación de salida y los filtros de Qdrant forman parte de la lógica de producto y deben probarse y versionarse como código.

**Decisión.** El módulo `apps/api/src/modules/intelligence/` implementa embeddings, recuperación, plantillas de prompt versionadas (`prompts/remediation.v1.ts`), validación `zod` y auditoría en `ai_generations`. n8n solo **distribuye** el resultado.

**Consecuencias.**
- ➕ Prompts revisables por PR, testeables con `node:test` y con contrato de salida estricto.
- ➕ Una única ruta de datos hacia Gemini, más fácil de auditar (`SECURITY.md` §8).
- ➖ Cambiar el tono de un mensaje de Telegram se hace en n8n, pero cambiar el contenido de la remediación requiere release de la API.
