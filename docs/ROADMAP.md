# ROADMAP.md - Plan evolutivo de NightOwl

> Este roadmap convierte el backlog de `TASK.md` en entregas incrementales. Cada fase termina con software ejecutable, pruebas verificables y una etiqueta SemVer. Las tareas no comienzan hasta que las fases anteriores hayan cumplido sus criterios de salida.

## 1. Convenciones

- **Objetivo:** resultado de producto observable al finalizar la fase.
- **Tareas:** IDs exactos de `TASK.md`; no se mezclan tareas de fases posteriores.
- **Criterio de salida:** conjunto de pruebas y evidencias que permiten cerrar la fase.
- **Versión:** fin de fase `v0.1.0` a `v0.5.0`; publicación final `v1.0.0`.
- **Calidad:** CI verde, colecciones Bruno relacionadas verdes y revisión obligatoria según `AGENTS.md` §3.
- **Seguridad:** `SECURITY.md` prevalece ante cualquier compresión de alcance o optimización.

```mermaid
timeline
    title Evolución por fases
    Fase 0 : Configuración y Compose base
    Fase 1 : Núcleo MVP
    Fase 1.1 : Dashboard inicial
    Fase 2 : Motor de escaneo
    Fase 3 : RAG e IA
    Fase 4 : Automatizacion
    Fase 5 : Endurecimiento y publicación
```

---

## Fase 0 - Configuración del repositorio, Docker Compose base y entornos

**Versión objetivo:** `v0.1.0`
**Duración orientativa:** 3 a 5 días
**Objetivo:** disponer de un entorno reproducible con servicios de datos aislados y reglas operativas verificables.

### Entregables
- Monorepo con la estructura definida en `ARCHITECTURE.md` §4.
- `.env.example` completo sin secretos.
- Compose con PostgreSQL 17, MongoDB 8.0 y Qdrant 1.x.
- Redes `edge_net`, `backend_net`, `scan_net` y `egress_net`.
- Healthchecks, perfil de desarrollo, tags Docker exactos y plantilla CI.

### Tareas
- `INF-01`, `INF-02`, `INF-03`, `INF-04`, `INF-05`, `INF-06`
- `QA-12` solo para preparar el README inicial; no se completa la publicación hasta Fase 5.

### Dependencias
- Ninguna externa; las imágenes deben estar disponibles en Docker Engine.
- Los tags exactos se fijan antes del primer arranque y quedan registrados en `docker-compose.yml`.

### Criterio de salida
- `docker compose up -d --build` deja PostgreSQL, MongoDB y Qdrant `healthy`.
- El perfil de desarrollo publica únicamente `127.0.0.1:5432`, `127.0.0.1:27017` y `127.0.0.1:6333`.
- No hay cadenas `latest`, secretos versionados ni puertos publicados fuera de `127.0.0.1`.
- El árbol coincide con `ARCHITECTURE.md` §4.
- La CI inicial ejecuta la validación del entorno y pasa.

---

## Fase 1 - Núcleo MVP: Backend Express/TS, PostgreSQL y Dashboard base

**Versión objetivo:** `v0.2.0`
**Duración orientativa:** 7 a 10 días
**Objetivo:** ofrecer autenticación, registro y verificación de activos, encolado de escaneos y visualización inicial del semáforo.

### Entregables
- `nightowl-api` ejecutable en `127.0.0.1:3000`.
- Esquema relacional principal: usuarios, activos, reglas, escaneos y hallazgos.
- Endpoints `/api/v1/auth`, `/assets`, `/rules`, `/scans`, `/findings`, `/dashboard` y salud/preparación.
- Dashboard HTML/Tailwind/JS con login y semáforo.
- Listener público limitado a las rutas versionadas de `ARCHITECTURE.md` §5.

### Tareas
- Infraestructura: `INF-07`, `INF-08`, `INF-09`
- Datos: `DB-01` a `DB-10`
- Backend: `BE-01` a `BE-11`
- Frontend: `FE-01` a `FE-06`
- QA: `QA-01`, `QA-02`, `QA-04`

### Dependencias
- Fase 0 completada.
- PostgreSQL disponible antes de ejecutar los scripts DDL/DML.
- `BE-06` depende de `targetPolicy.ts` y de los casos comunes de la política de seguridad.

### Criterio de salida
- Un analista puede crear una cuenta local, iniciar sesión, registrar un activo autorizado y ver su estado.
- Los activos sin verificar no pueden encolar escaneos.
- RBAC, BOLA y BFLA están cubiertos por Bruno.
- `node:test` alcanza el umbral definido y `npm ci` reproduce el build desde limpio.
- Dashboard accesible, responsivo y sin datos coloreados sin texto equivalente.

---

## Fase 2 - Motor de escaneo: Python, C++, MongoDB y resultados

**Versión objetivo:** `v0.3.0`
**Duración orientativa:** 8 a 12 días
**Objetivo:** ejecutar escaneos activos defensivos y persistir reportes crudos con deduplicación de hallazgos.

### Entregables
- `nightowl-scanner` en FastAPI, HMAC y semáforo de concurrencia.
- `owlprobe` C++20 con puertos TCP connect y latencia.
- Validación SSRF en API, scanner y binario.
- Callback interno autenticado en el puerto `3001`.
- Persistencia de reportes en MongoDB y hallazgos en PostgreSQL.
- Dashboard de escaneos y hallazgos.

### Tareas
- Infraestructura: `INF-10`, `INF-12`
- Datos: `DB-11` a `DB-17`
- Backend: `BE-12` a `BE-17`
- Scanner: `SCN-01` a `SCN-17`
- Frontend: `FE-07` a `FE-10`
- QA: `QA-03`, `QA-04`

### Dependencias
- Fase 1 completada.
- Contrato HMAC y callback cerrado por `BE-12`, `BE-16` y `SCN-02`, `SCN-15`.
- `DB-11` a `DB-16` deben preceder a la persistencia de hallazgos.
- Fixture de política IP compartido antes de implementar `targetPolicy.ts` e `ip_policy.cpp`.

### Criterio de salida
- Un activo verificado completa un escaneo HTTP/TLS/puertos en entorno controlado.
- No se conecta a IP privada, loopback, link-local, CGNAT, reservada, Docker ni a metadatos de nube.
- Reglas fallidas generan hallazgos deduplicados y reglas aprobadas resuelven hallazgos anteriores.
- El callback repetido es idempotente y el reporte Mongo conserva la evolución del esquema.
- CTest, unittest y Bruno están verdes.

---

## Fase 3 - Inteligencia y RAG: Qdrant, corpus OWASP y Gemini

**Versión objetivo:** `v0.4.0`
**Duración orientativa:** 6 a 9 días
**Objetivo:** transformar hallazgos en remediaciones fundamentadas y auditables mediante RAG.

### Entregables
- Corpus OWASP API Top 10 2023 en español y 15 playbooks.
- Colección Qdrant `nightowl_kb` con embeddings de 768 dimensiones.
- Pipeline de consulta RAG, Gemini y validación `zod`.
- Respaldo mediante playbook sin IA y auditoría en Mongo.
- Panel frontend de remediación con indicador `grounded`.

### Tareas
- Datos e IA: `DB-18`, `AI-01` a `AI-09`
- Backend: `BE-18`, `BE-19`
- Frontend: `FE-11`
- QA: `QA-05`

### Dependencias
- Fases 1 y 2 completadas.
- Modelo y dimensión de embeddings fijados en `STACK_TECH.md`.
- Playbooks revisados por `Scanner-SecOps-Agent` antes de ingresar al corpus.

### Criterio de salida
- `setup:qdrant` e `ingest:kb` son idempotentes.
- Consulta de una regla recupera su playbook por encima del umbral.
- La inyección de instrucciones no modifica el rol ni el formato de salida.
- Toda generación queda registrada en `ai_generations`.
- Una salida inválida o no fundamentada activa el respaldo estático sin alucinar CVEs.

---

## Fase 4 - Automatización: n8n, Telegram y Google Sheets

**Versión objetivo:** `v0.5.0`
**Duración orientativa:** 5 a 7 días
**Objetivo:** automatizar la cadencia de escaneos, las alertas y los reportes históricos.

### Entregables
- n8n operativo con base PostgreSQL y editor solo en `127.0.0.1:5678`.
- `wf-01-scheduled-scans`.
- `wf-02-critical-alerts` con verificación HMAC.
- `wf-03-daily-digest`.
- `wf-04-monthly-sheets`.
- Outbox resiliente con estados `pending`, `sent` y `dead`.

### Tareas
- Infraestructura: `INF-13`
- Datos: `DB-19`, `DB-20`
- Backend: `BE-20` a `BE-22`
- IA/Automatización: `AI-10` a `AI-14`
- Frontend: `FE-12`
- QA: `QA-06`

### Dependencias
- Fases 2 y 3 completadas.
- Secretos externos disponibles como credenciales cifradas de n8n.
- Contrato de eventos firmado definido antes de exportar flujos.

### Criterio de salida
- El cron no duplica escaneos activos ni viola el intervalo mínimo.
- Eventos inválidos no llegan a Telegram.
- Si n8n se detiene, el outbox conserva eventos y los reintenta al recuperarse.
- El reporte mensual se crea en Google Sheets sin exponer secretos.
- Los archivos exportados no contienen credenciales ni identificadores secretos.

---

## Fase 5 - Endurecimiento y publicación

**Versión objetivo:** `v1.0.0`
**Duración orientativa:** 7 a 10 días
**Objetivo:** liberar una plataforma endurecida, probada bajo carga y operable con seguridad.

### Entregables
- Endurecimiento Docker completo y HTTPS en producción.
- Firewall de host `DOCKER-USER`.
- Pruebas de carga y ratificación de límites.
- Colecciones Bruno e Insomnia versionadas.
- Copias de seguridad restaurables, auditoría y cadena de suministro endurecida.
- README final y publicación en GitHub.

### Tareas
- Infraestructura: `INF-11`, `INF-14`, `INF-15`, `INF-16`
- Backend: `BE-23`
- Frontend: `FE-13`
- QA: `QA-07` a `QA-12`
- Revisión transversal según `AGENTS.md` §3.

### Dependencias
- Todas las fases anteriores cerradas.
- Host de despliegue disponible para aplicar reglas externas de firewall.
- Certificados TLS reales solo si el despliegue usa HTTPS nativo.

### Criterio de salida
- Checklist completo de `SECURITY.md` §12.
- Suite SSRF extremo a extremo verde.
- BOLA, BFLA, HMAC, RBAC y conteo de rate limits verdes.
- Prueba de carga cumple p95 de lecturas menor a 300 ms y límites exactos.
- `npm audit --audit-level=high` sin vulnerabilidades altas abiertas.
- Contenedores cumplen aislamiento, usuario no root y limites definidos.
- Copias de seguridad restaurables en un entorno limpio.
- Git tag `v1.0.0` firmado y publicado después de revisión final.

---

## 2. Dependencias críticas entre fases

```mermaid
flowchart LR
    f0["Fase 0 - Configuración"] --> f1["Fase 1 - Núcleo MVP"]
    f1 --> f2["Fase 2 - Scanner"]
    f1 --> db["PostgreSQL estable"]
    db --> f2
    f2 --> f3["Fase 3 - RAG"]
    f3 --> f4["Fase 4 - Automatizacion"]
    f2 --> f4
    f4 --> f5["Fase 5 - Endurecimiento"]
    f3 --> f5
```

| Bloqueante | Dependiente | Motivo |
|---|---|---|
| `DB-01` a `DB-09` | `BE-04` a `BE-08` | Los repositorios dependen de tablas y funciones |
| `BE-12` + `SCN-02` | Callback y alertas | Firma HMAC compartida |
| `SCN-03` | `BE-06` + `SCN-11` | Fixture único de rangos SSRF |
| `DB-18` + `AI-01` a `AI-03` | `BE-18` + `AI-04` | Colección y corpus antes del RAG |
| `BE-20` | `AI-11` + `AI-13` | n8n consume eventos firmados |

## 3. Reglas de cierre

Una fase solo se considera cerrada cuando:

1. Toda tarea incluida aparece marcada como completada en `TASK.md`.
2. Todas las pruebas y colecciones de la fase estan verdes en CI.
3. Los documentos afectados muestran los contratos finales.
4. Scanner-SecOps-Agent revisa SSRF, HMAC, autenticacion, Docker y cambios de prompt.
5. Architect-Agent aprueba el cierre y registra la version.
6. Se crea la rama `release/vX.Y.Z`, se fusiona por PR y se publica el tag correspondiente.
