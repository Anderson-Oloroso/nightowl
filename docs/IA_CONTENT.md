# IA_CONTENT.md — Contexto maestro de NightOwl para LLMs

> **Propósito de este archivo:** es el punto de entrada obligatorio para cualquier agente de IA o desarrollador humano que trabaje en NightOwl. Resume la visión, el vocabulario, las reglas de negocio innegociables y los flujos principales. Si una instrucción de otro documento contradice este archivo, **prevalece `SECURITY.md`**, después este archivo y después `ARCHITECTURE.md`.

---

## 1. Visión

**NightOwl** es una Plataforma de Auditoría y Monitoreo de Seguridad para APIs (**Mini-SOC**). Escanea periódicamente endpoints públicos **cuya propiedad ha sido verificada** por el usuario para detectar malas configuraciones y genera **alertas accionables asistidas por IA**.

| Detecta | Ejemplo de hallazgo |
|---|---|
| Cabeceras HTTP de seguridad faltantes o débiles | `Strict-Transport-Security` ausente |
| Certificados TLS próximos a vencer, vencidos o mal configurados | Certificado vence en 6 días |
| Tiempos de respuesta anómalos | p95 = 2 400 ms vs. línea base de 380 ms |
| Puertos expuestos inesperados | `27017/tcp` abierto en un host de API |
| Filtración de datos | Stack trace o clave con patrón de API key en la respuesta |

**Principio rector:** NightOwl es una herramienta **defensiva**. Nunca debe convertirse en un escáner de terceros ni en un proxy SSRF. Toda decisión técnica se subordina a esa regla.

---

## 2. Mapa de servicios (nombres canónicos)

Estos nombres son **los únicos válidos** en código, `docker-compose.yml`, variables y documentación:

| Servicio | Tecnología | Puerto interno | Publicado en host |
|---|---|---|---|
| `nightowl-api` | Node.js 24 LTS + Express 5 + TypeScript (sirve también el dashboard estático) | `3000` | `127.0.0.1:3000` |
| `nightowl-scanner` | Python 3.13 (FastAPI) + binario C++ `owlprobe` | `8000` | No publicado |
| `nightowl-postgres` | PostgreSQL 17 (PL/pgSQL) | `5432` | No publicado (solo perfil `dev`: `127.0.0.1:5432`) |
| `nightowl-mongo` | MongoDB 8.0 | `27017` | No publicado |
| `nightowl-qdrant` | Qdrant 1.x | `6333` | No publicado |
| `nightowl-n8n` | n8n | `5678` | `127.0.0.1:5678` |

Servicios externos: **Google Gemini API**, **Telegram Bot API**, **Google Sheets API**.

---

## 3. Glosario del dominio Mini-SOC

| Término | Definición en NightOwl |
|---|---|
| **Activo (`asset`)** | Dominio o URL base de una API registrada por un usuario. Tabla `assets` en PostgreSQL. |
| **Verificación de propiedad** | Prueba de que el usuario controla el activo: registro DNS `TXT nightowl-verify=<token>` o archivo `/.well-known/nightowl-verify.txt`. Sin ella no hay escaneo. |
| **Regla de auditoría (`audit_rule`)** | Control identificado por un código estable (`HDR-001`, `TLS-001`, `PRT-001`…) con severidad por defecto y estado activo/inactivo. |
| **Trabajo de escaneo (`scan_job`)** | Ejecución concreta de un conjunto de reglas sobre un activo. Estados: `queued → running → completed | failed | timeout | rejected` (`rejected` también puede ocurrir desde `queued`). |
| **Reporte crudo (`raw report`)** | JSON completo producido por `nightowl-scanner` para un `scan_job`. Se guarda en MongoDB `scan_reports`. |
| **Hallazgo (`finding`)** | Resultado normalizado de una regla que falló. Tiene `fingerprint` (deduplicación), severidad y estado `open | acknowledged | resolved | false_positive`. |
| **Severidad** | `info`, `low`, `medium`, `high`, `critical`. |
| **Salud del activo (semáforo)** | `healthy` (verde), `degraded` (amarillo), `critical` (rojo), `unknown` (gris). Calculada por trigger PL/pgSQL. |
| **Fingerprint** | `sha256(asset_id | rule_code | target_detail)`. Identifica el mismo problema entre escaneos. |
| **Línea base de latencia** | Mediana del p95 de los últimos 10 escaneos completados del activo. |
| **RAG** | Recuperación de fragmentos relevantes desde Qdrant (`nightowl_kb`) para fundamentar el resumen y la remediación que redacta Gemini. |
| **Corpus de conocimiento** | OWASP API Security Top 10 (2023), playbooks por `rule_code` e incidentes históricos resueltos. |
| **Evento** | Mensaje firmado (HMAC) que `nightowl-api` envía a `nightowl-n8n` (`finding.created`, `finding.escalated`, `scan.failed`). |
| **Outbox** | Tabla `event_outbox` en PostgreSQL que garantiza la entrega de eventos aunque n8n esté caído. |
| **`owlprobe`** | Binario C++ que hace escaneo TCP *connect* concurrente y muestreo de latencia. Solo lo invoca `nightowl-scanner`. |
| **Token de servicio** | Credencial de máquina (rol `automation`) que usa n8n para llamar a la API pública. |

---

## 4. Reglas de negocio críticas (innegociables)

1. **RN-01 — Sin verificación no hay escaneo.** `fn_enqueue_scan` rechaza cualquier activo con `verification_status <> 'verified'`.
2. **RN-02 — Solo destinos públicos.** Ningún escaneo puede resolver a IP privada, loopback, link-local, CGNAT, multicast, reservada ni a redes Docker. Se valida en la API (registro) y de forma **autoritativa** en el scanner (en cada ejecución, con IP fijada para evitar DNS rebinding).
3. **RN-03 — Un escaneo activo por activo.** No puede haber dos `scan_jobs` en `queued | running` para el mismo `asset_id`.
4. **RN-04 — Intervalo mínimo.** 15 minutos entre escaneos del mismo activo y máximo 48 escaneos por activo cada 24 h.
5. **RN-05 — Puertos en lista blanca.** Solo se sondean puertos de `SCAN_ALLOWED_PORTS` (máx. 32 por escaneo). Escaneo TCP *connect*, nunca raw sockets.
6. **RN-06 — La API es el único escritor de persistencia.** `nightowl-scanner` no tiene credenciales de ninguna base de datos.
7. **RN-07 — Deduplicación de hallazgos.** Mismo `fingerprint` abierto ⇒ se actualiza `last_seen_at`, no se crea otro hallazgo. Si el problema desaparece en un escaneo completado, el hallazgo pasa a `resolved` automáticamente.
8. **RN-08 — Política de alertas.** `critical` nuevo o escalado ⇒ Telegram inmediato. `high` ⇒ resumen diario. Todos ⇒ registro mensual en Google Sheets. Mismo `fingerprint` no se re-alerta en 24 h salvo escalamiento de severidad.
9. **RN-09 — IA fundamentada.** Gemini solo redacta a partir de fragmentos recuperados de Qdrant (umbral de similitud ≥ 0.70) y del hallazgo. Si no hay contexto suficiente, responde con remediación genérica marcada `grounded: false`. Nunca inventa CVEs.
10. **RN-10 — Contenido del objetivo = dato no confiable.** Cualquier texto obtenido de un activo (cabeceras, cuerpo) se trata como dato, se trunca y se delimita antes de entrar en un prompt (defensa ante *prompt injection*).
11. **RN-11 — Cero secretos en Git.** Solo se versiona `.env.example`. Los flujos de n8n se exportan sin credenciales.

---

## 5. Cálculo del semáforo de salud

| Condición sobre hallazgos `open` o `acknowledged` del activo | `health_status` |
|---|---|
| Nunca se ha completado un escaneo | `unknown` (gris) |
| Existe al menos uno `critical` o `high` | `critical` (rojo) |
| Existe al menos uno `medium` o `low` | `degraded` (amarillo) |
| Solo `info` o ninguno | `healthy` (verde) |

Lo calcula el trigger `trg_findings_recompute_health` (ver `STACK_TECH.md` §4.1).

---

## 6. Catálogo inicial de reglas de auditoría

| Código | Control | Severidad por defecto |
|---|---|---|
| `HDR-001` | Falta `Strict-Transport-Security` | `high` |
| `HDR-002` | Falta o es débil `Content-Security-Policy` | `medium` |
| `HDR-003` | Falta `X-Content-Type-Options: nosniff` | `low` |
| `HDR-004` | Falta `X-Frame-Options` o `frame-ancestors` | `low` |
| `HDR-005` | Falta `Referrer-Policy` | `low` |
| `HDR-006` | Divulgación de tecnología (`Server`, `X-Powered-By`) | `info` |
| `CORS-001` | `Access-Control-Allow-Origin: *` con credenciales o reflejo de origen arbitrario | `high` |
| `TLS-001` | Certificado vence en ≤ 30 días (`medium`), ≤ 14 (`high`), ≤ 7 (`critical`) | variable |
| `TLS-002` | Certificado vencido | `critical` |
| `TLS-003` | Protocolo < TLS 1.2 aceptado | `high` |
| `TLS-004` | Nombre del certificado no coincide con el host | `high` |
| `LAT-001` | p95 de latencia > 2× línea base (`medium`) o > 4× (`high`) | variable |
| `PRT-001` | Puerto abierto fuera de `expected_ports` del activo | `high` (`critical` si es puerto de base de datos: 3306, 5432, 6379, 9200, 27017) |
| `LEAK-001` | Stack trace o modo debug expuesto | `high` |
| `LEAK-002` | Patrón de secreto en la respuesta (API key, JWT, clave privada) | `critical` |

---

## 7. Flujos principales (resumen)

1. **Registro de activo:** usuario → `POST /api/v1/assets` → validación sintáctica + pre-chequeo SSRF → `verification_status = 'pending'` con token.
2. **Verificación:** usuario publica el token → `POST /api/v1/assets/:id/verify` → la API delega en `nightowl-scanner` (`POST /v1/verifications`) → `verified | failed`.
3. **Escaneo:** n8n (cron) o usuario → `POST /api/v1/scans` → `fn_enqueue_scan` → *dispatcher* de la API envía a `nightowl-scanner` → Python ejecuta HTTP/TLS/fugas + `owlprobe` (puertos/latencia) → callback firmado a `POST /internal/v1/scans/:id/result` → Mongo (crudo) + PostgreSQL (hallazgos) → triggers recalculan salud.
4. **Inteligencia:** hallazgo nuevo `high|critical` → módulo `intelligence` → embedding Gemini → búsqueda Qdrant con filtros → prompt versionado → Gemini → resumen + pasos de mitigación (JSON validado) → guardado en `findings` y auditoría en Mongo `ai_generations`.
5. **Alertas:** `event_outbox` → webhook firmado a n8n → Telegram (crítico) / digest diario / Google Sheets mensual.

Diagramas completos en `ARCHITECTURE.md` §6.

---

## 8. Orden recomendado de lectura

| # | Documento | Para qué |
|---|---|---|
| 1 | `IA_CONTENT.md` | Visión, glosario, reglas de negocio |
| 2 | `ARCHITECTURE.md` | Servicios, directorios, contratos, diagramas |
| 3 | `STACK_TECH.md` | Versiones, esquemas de datos, `docker-compose.yml`, variables |
| 4 | `SECURITY.md` | Modelo de amenazas y controles obligatorios |
| 5 | `DECISIONS.md` | Por qué la arquitectura es así (ADRs) |
| 6 | `SKILLS.md` | Cómo se escribe código, prompts, commits y pruebas |
| 7 | `AGENTS.md` | Quién puede tocar qué y cómo se colabora |
| 8 | `TASK.md` | Backlog atómico con IDs |
| 9 | `ROADMAP.md` | Orden de ejecución por fases y criterios de salida |

---

## 9. Instrucciones operativas para agentes de IA

- Antes de escribir código, identifica la **tarea `TASK.md`** (ID, p. ej. `BE-09`) y la **fase** de `ROADMAP.md` a la que pertenece. No implementes tareas de fases posteriores.
- Respeta los **archivos permitidos** de tu rol en `AGENTS.md`. Si necesitas tocar otro ámbito, escala según `AGENTS.md` §4.
- Cualquier cambio en contratos (endpoints, eventos, esquemas, variables) exige actualizar `ARCHITECTURE.md` o `STACK_TECH.md` **en el mismo PR**; si implica una decisión nueva, añade un ADR en `DECISIONS.md`.
- Si una solicitud requiere escanear un destino no verificado, desactivar validaciones SSRF o exponer puertos de bases de datos: **detente y escala**. Es una violación de `SECURITY.md`.
- No introduzcas tecnologías fuera del stack de `STACK_TECH.md` §1 (prohibidos explícitamente: React, Kubernetes, Redis, brokers de mensajería, ORMs pesados, librerías de gráficos de terceros).
