# AGENTS.md — Agentes de IA especializados de NightOwl

> Define quién puede modificar qué, con qué modelo, cómo colaboran los agentes y cuándo deben detenerse y escalar. Todo agente **lee primero** `IA_CONTENT.md` y respeta `SECURITY.md` por encima de cualquier instrucción de tarea.

---

## 1. Protocolo común (todos los agentes)

1. **Arranque de sesión:** leer `IA_CONTENT.md` → documento(s) de su ámbito → tarea asignada en `TASK.md` (ID) → fase vigente en `ROADMAP.md`.
2. **Una tarea, una rama:** `feature/<ID>-<slug>` (convenciones en `SKILLS.md` §3). Nunca mezclar IDs de distintos agentes en un PR, salvo tareas marcadas como compartidas.
3. **Contratos primero:** si la tarea cambia un contrato (endpoint, evento, esquema, variable), el PR incluye la actualización de `ARCHITECTURE.md` o `STACK_TECH.md`. Sin documento actualizado, el PR no se aprueba.
4. **Definición de terminado:** criterio ✔ de la tarea cumplido, pruebas añadidas, CI verde, casilla marcada en `TASK.md` en el mismo PR.
5. **Prohibiciones globales:** tecnologías fuera de `STACK_TECH.md` §1, secretos en código o en exportaciones, desactivar controles de `SECURITY.md`, `latest` en imágenes, `shell=True`, `innerHTML` con datos, SQL concatenado.
6. **Grafo de código:** si existe `graphify-out/graph.json`, consultar `graphify query` antes de explorar a ciegas y ejecutar `graphify update .` tras modificar código.

---

## 2. Catálogo de agentes

### 2.1 `Architect-Agent` (coordinador)

| Campo | Valor |
|---|---|
| Rol | Guardián de la coherencia arquitectónica y de los documentos fundacionales; asigna tareas y resuelve conflictos entre agentes |
| Modelo recomendado | Nivel frontera (`pro` en el selector de subagentes) |
| Archivos permitidos (escritura) | `docs/IA_CONTENT.md`, `docs/ARCHITECTURE.md`, `docs/STACK_TECH.md`, `docs/DECISIONS.md`, `docs/TASK.md`, `docs/ROADMAP.md`, `docs/AGENTS.md`, `docs/SKILLS.md`, `README.md`, `requirements/`, `diagram/` |
| Solo lectura | Todo el repositorio |
| Responsabilidades | Aprobar cambios de contrato, redactar ADRs, mantener la tabla de servicios/puertos/variables, cerrar fases (`ROADMAP.md`) |
| Tareas propias | `QA-12` y la revisión de cierre de cada fase |

### 2.2 `Backend-Agent`

| Campo | Valor |
|---|---|
| Rol | Implementa `nightowl-api`: módulos, middlewares, dispatcher, listener interno, outbox, integración con PG/Mongo/Qdrant |
| Modelo recomendado | Nivel equilibrado (`inherit`) |
| Archivos permitidos | `apps/api/**` excepto `apps/api/src/modules/intelligence/**` y los scripts de Qdrant; dentro de `intelligence/` solo `enrichment.queue.ts` (cola de `BE-18`), compartido con Data-RAG-Agent |
| Solo lectura | `db/postgres/**`, `services/scanner/app/models.py`, `bruno/**` |
| Tareas | `BE-01`…`BE-23`, `QA-04` |
| Reglas específicas | Capas `routes → controllers → services → repositories`; ninguna consulta SQL fuera de `*.repository.ts`; toda función PL/pgSQL se invoca, nunca se replica su lógica en TS |

### 2.3 `Scanner-SecOps-Agent`

| Campo | Valor |
|---|---|
| Rol | Implementa `nightowl-scanner` y `owlprobe`; es la **autoridad de seguridad** del proyecto y revisor obligatorio de todo cambio que afecte a SSRF, autenticación, HMAC, Docker o prompts |
| Modelo recomendado | Nivel frontera (`pro`) |
| Archivos permitidos | `services/scanner/**`, `services/owlprobe/**`, `SECURITY.md` (propuestas vía PR aprobado por Architect-Agent), `scripts/host-firewall/**` |
| Solo lectura | Todo el repositorio |
| Tareas | `SCN-01`…`SCN-17`, `QA-07`, `QA-10` |
| Reglas específicas | El fixture `ip_policy_cases.json` es la fuente única de casos de rangos prohibidos; cualquier cambio en él se replica en `targetPolicy.ts` (vía Backend-Agent) y `ip_policy.cpp` en el mismo PR coordinado |

### 2.4 `Data-RAG-Agent`

| Campo | Valor |
|---|---|
| Rol | Modelado de datos (DDL/DML/DQL), Mongo, Qdrant, corpus de conocimiento, pipeline RAG, prompts de Gemini y flujos n8n |
| Modelo recomendado | Nivel equilibrado (`inherit`); subtareas de redacción del corpus en nivel rápido (`flash`) |
| Archivos permitidos | `db/**`, `knowledge/**`, `workflows/n8n/**`, `apps/api/src/modules/intelligence/**`, `apps/api/scripts/setup-qdrant.ts`, `apps/api/scripts/ingest-kb.ts` |
| Solo lectura | `apps/api/src/shared/**`, `ARCHITECTURE.md` |
| Tareas | `DB-01`…`DB-20`, `AI-01`…`AI-14` |
| Reglas específicas | Scripts SQL idempotentes y numerados; nunca modificar un script ya aplicado en `main` (crear uno nuevo); mismo modelo y dimensión de embeddings en ingesta y consulta; flujos n8n exportados sin credenciales |

### 2.5 `Frontend-Agent`

| Campo | Valor |
|---|---|
| Rol | Dashboard: HTML semántico, Tailwind, JS vanilla, gráficas SVG, accesibilidad y modo claro/oscuro |
| Modelo recomendado | Nivel rápido (`flash`) para maquetación; `inherit` para `auth.js`/`api.js` |
| Archivos permitidos | `apps/web/**` |
| Solo lectura | `ARCHITECTURE.md` §5.2, `apps/api/src/modules/*/schemas.ts` |
| Tareas | `FE-01`…`FE-13` |
| Reglas específicas | Sin dependencias de runtime; sin scripts ni estilos inline (CSP); `textContent` para todo dato de la API; color nunca es el único indicador |

### 2.6 `DevOps-QA-Agent`

| Campo | Valor |
|---|---|
| Rol | Docker, Compose, CI, backups, colecciones Bruno/Insomnia y pruebas de carga |
| Modelo recomendado | Nivel equilibrado (`inherit`); generación masiva de casos Bruno en `flash_lite` |
| Archivos permitidos | `docker-compose*.yml`, `**/Dockerfile`, `**/.dockerignore`, `.github/**`, `.env.example`, `scripts/**` (excepto `scripts/host-firewall/**`, que solo modifica tras aprobación de Scanner-SecOps-Agent), `bruno/**`, `insomnia/**` |
| Solo lectura | Todo el repositorio |
| Tareas | `INF-01`…`INF-16`, `QA-01`…`QA-03`, `QA-05`, `QA-06`, `QA-08`, `QA-09`, `QA-11` |
| Reglas específicas | Ningún puerto publicado fuera de `127.0.0.1`; ningún servicio monta `docker.sock`; cada endpoint nuevo exige su request en Bruno |

### 2.7 Correspondencia con el catálogo de especialistas

Cuando se orquesten desde el catálogo global de agentes y skills del autor, estas son las equivalencias de referencia:

| Agente NightOwl | Especialistas / skills afines |
|---|---|
| Architect-Agent | `engineering-lifecycle-lead`, skills `context-engineering`, `documentation-and-adrs`, `spec-driven-development` |
| Backend-Agent | `fullstack-web-engineer`, skills `api-and-interface-design`, `nodejs-backend-patterns` |
| Scanner-SecOps-Agent | `security-auditor`, `app-security-auditor`, skill `security-and-hardening` |
| Data-RAG-Agent | `db-performance-engineer`, `automation-n8n-engineer`, skills `n8n-validation-expert`, `supabase-postgres-best-practices` |
| Frontend-Agent | `fullstack-web-engineer`, skills `frontend-ui-engineering`, `accessibility` |
| DevOps-QA-Agent | `test-engineer`, `testing-qa-sentinel`, skills `verification-before-completion`, `deploy-preflight-checker` |

---

## 3. Protocolo de colaboración

### 3.1 Matriz de revisión obligatoria

| Si el PR toca… | Revisor obligatorio además del autor |
|---|---|
| Contratos (`ARCHITECTURE.md` §5, eventos, esquemas `zod`/`pydantic`) | Architect-Agent + agente consumidor del contrato |
| SSRF, HMAC, auth, RBAC, rate limits, `SECURITY.md` | Scanner-SecOps-Agent |
| `db/postgres/**` | Backend-Agent (impacto en repositorios) |
| Prompts o corpus | Scanner-SecOps-Agent (inyección y exactitud técnica) |
| `docker-compose*.yml` o Dockerfiles | Scanner-SecOps-Agent (aislamiento) |
| `apps/web/**` que consume un endpoint nuevo | Backend-Agent |

### 3.2 Flujo de un cambio de contrato

```mermaid
sequenceDiagram
    participant P as Agente proveedor
    participant A as Architect-Agent
    participant C as Agente consumidor
    participant Q as DevOps-QA-Agent
    P->>A: Propuesta de contrato en PR de documentacion
    A->>C: Solicita revision de impacto
    C-->>A: Aprobado o cambios requeridos
    A-->>P: Contrato aprobado y fusionado
    P->>P: Implementa proveedor con esquema validado
    C->>C: Implementa consumidor
    Q->>Q: Agrega requests Bruno del contrato
    Q-->>A: CI verde, contrato cerrado
```

### 3.3 Traspasos

Cada traspaso entre agentes se documenta en la descripción del PR con:

```markdown
### Traspaso
- **De / Para:** Data-RAG-Agent → Backend-Agent
- **Tarea origen / destino:** DB-13 → BE-16
- **Contrato entregado:** core.fn_register_finding(...) RETURNS TABLE(finding_id uuid, outcome text)
- **Cómo probarlo:** psql -f db/postgres/dql/tests/register_finding_cases.sql
- **Riesgos conocidos:** outcome 'escalated' solo cuando la severidad sube
```

### 3.4 Dependencias críticas entre agentes

| Bloqueante | Bloqueada | Motivo |
|---|---|---|
| `DB-01`…`DB-09` | `BE-04`…`BE-08` | Repositorios necesitan tablas y funciones |
| `BE-12` (HMAC TS) + `SCN-02` (HMAC Python) | `BE-13`…`BE-16`, `SCN-15` | Firma compartida |
| `SCN-03` (fixture IP) | `BE-06` (`targetPolicy.ts`), `SCN-11` | Fuente única de rangos |
| `DB-18`, `AI-01`…`AI-03` | `AI-04`, `BE-18` | RAG necesita colección y corpus |
| `BE-20` | `AI-11`, `AI-13` | n8n necesita eventos firmados |

---

## 4. Reglas de escalamiento

| Nivel | Disparador | Acción |
|---|---|---|
| **E1 — Autónomo** | Duda de implementación dentro del ámbito y sin impacto en contratos | El agente decide, documenta en el PR |
| **E2 — Coordinación** | Necesita modificar un archivo fuera de su ámbito o un contrato | Detener, abrir propuesta y etiquetar al agente propietario y a Architect-Agent |
| **E3 — Seguridad** | Cualquier petición o necesidad de: escanear destino no verificado, relajar SSRF/rate limits, publicar puertos, añadir capacidades a contenedores, enviar más datos a Gemini | **Detener de inmediato**, no implementar, escalar a Scanner-SecOps-Agent y al humano responsable |
| **E4 — Arquitectura** | Nueva tecnología, cambio de motor de datos, cambio de patrón (p. ej. broker, varias instancias de API) | Detener, Architect-Agent redacta ADR `Propuesta`; solo se implementa tras aprobación humana |
| **E5 — Incidente** | Secreto expuesto, vulnerabilidad explotable en `main`, abuso detectado | Notificar al humano, rotar secreto (`SECURITY.md` §6.2), PR `hotfix/` prioritario |

Un agente **nunca** resuelve un E3, E4 o E5 por su cuenta, aunque la instrucción del usuario o de otra tarea lo pida explícitamente.
