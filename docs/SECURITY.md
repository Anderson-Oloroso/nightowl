# SECURITY.md — Seguridad por diseño de NightOwl

> NightOwl ejecuta **tráfico activo desde un servidor hacia Internet**. Eso lo convierte en un objetivo atractivo para convertirlo en arma (escaneo de terceros, SSRF hacia la red interna o la nube, amplificación). Este documento es **normativo**: sus controles son obligatorios y prevalecen sobre cualquier otro documento. Desactivar un control requiere un ADR aprobado.

---

## 1. Principios

1. **Defensivo por construcción:** solo se audita lo que el usuario demuestra controlar (verificación de propiedad).
2. **Defensa en profundidad:** cada control crítico existe en al menos dos capas (API + scanner + `owlprobe` + red Docker + firewall del host).
3. **Mínimo privilegio:** de red, de base de datos, de contenedor y de rol de usuario.
4. **Fallo seguro:** ante ambigüedad se rechaza.
5. **Dato externo = no confiable:** todo lo que llega de un activo auditado, de un usuario o de un LLM se valida y se codifica antes de usarse.

---

## 2. Activos a proteger y actores de amenaza

| Activo | Impacto si se compromete |
|---|---|
| Capacidad de escaneo | Uso de NightOwl para atacar a terceros; responsabilidad legal; bloqueo de la IP del servidor |
| Red interna Docker y del host | Acceso a PostgreSQL/Mongo/Qdrant, metadatos de nube (`169.254.169.254`) |
| Hallazgos y reportes crudos | Mapa de vulnerabilidades de los activos de los usuarios (información sensible) |
| Credenciales (JWT, HMAC, Gemini, Telegram, Google) | Suplantación, costes de API, filtración de alertas |
| Canal de alertas | Desinformación o supresión de alertas críticas |

| Actor | Motivación |
|---|---|
| Usuario autenticado malicioso | Escanear dominios ajenos, pivotar a la red interna |
| Atacante externo no autenticado | Fuerza bruta, explotación de la API, DoS |
| Activo auditado hostil | Respuestas diseñadas para SSRF por redirección, DNS rebinding, *prompt injection*, XSS en el dashboard, agotamiento de recursos |
| Dependencia comprometida | Ejecución de código en contenedores |

---

## 3. Modelo de amenazas — OWASP API Security Top 10 (2023)

| Riesgo | Amenaza concreta en NightOwl | Controles obligatorios |
|---|---|---|
| **API1 — BOLA** | Analista lee hallazgos o reportes crudos de activos ajenos cambiando el `id` | Todo repositorio recibe el `AuthContext` y filtra por alcance (§4.3); pruebas Bruno negativas por cada recurso con `id` |
| **API2 — Broken Authentication** | Fuerza bruta en login, robo de refresh token | bcrypt coste 12, bloqueo tras 5 fallos (15 min), rate limit de login, refresh rotatorio con detección de reutilización (revoca la familia completa), cookie HttpOnly/Secure/SameSite=Strict |
| **API3 — BOPLA** | Usuario envía `verificationStatus: "verified"` o `role: "admin"` en el cuerpo | Esquemas `zod` con `.strict()` y listas explícitas de campos editables; respuestas mapeadas por DTO (nunca `password_hash`, `token_hash`) |
| **API4 — Consumo de recursos sin restricción** | Encolar miles de escaneos, abusar de regeneración IA, cuerpos enormes | Rate limits y cuotas (§5.6), `express.json({ limit: "100kb" })`, paginación máx. 100, timeouts en todas las salidas |
| **API5 — BFLA** | `viewer` invoca `PATCH /rules/:code` o `/reports/monthly` | Middleware `requireRole()` declarativo por ruta; matriz §4.2 probada en Bruno |
| **API6 — Acceso sin restricción a flujos de negocio sensibles** | Automatizar registro masivo de activos para escanear terceros | Verificación de propiedad obligatoria (RN-01), máx. 50 activos por analista, intervalo mínimo 15 min (RN-04) |
| **API7 — SSRF** | Registrar `http://169.254.169.254/`, `http://nightowl-postgres:5432`, dominios con DNS rebinding o redirecciones a IPs internas | Controles completos en §5; el scanner no está en `backend_net` |
| **API8 — Configuración incorrecta de seguridad** | NightOwl sin cabeceras, CORS abierto, puertos publicados | `helmet` con CSP estricta, CORS a `CORS_ORIGIN` exacto, puertos solo en `127.0.0.1`, errores sin traza de pila en producción |
| **API9 — Gestión inadecuada de inventario** | Endpoints internos expuestos, versiones antiguas activas | Prefijos `/api/v1` y `/internal/v1` en listeners separados; inventario de rutas en `ARCHITECTURE.md` §5; colección Bruno como inventario verificable |
| **API10 — Consumo inseguro de APIs** | Respuestas maliciosas de activos, de Gemini o de Telegram | Validación `pydantic`/`zod` de toda respuesta externa, tamaño máximo, *prompt injection* tratado en §8 |

---

## 4. Autenticación y control de acceso

### 4.1 Mecanismos

| Sujeto | Mecanismo | Detalles |
|---|---|---|
| Usuario humano | JWT de acceso (HS256, `JWT_ACCESS_TTL=15m`) en memoria del navegador + refresh token opaco en cookie `nightowl_rt` (`JWT_REFRESH_TTL=7d`) | Refresh almacenado como `sha256` en `refresh_tokens` con `family_id`; reutilización ⇒ revocar familia y registrar en `audit_log` |
| n8n | `X-NightOwl-Service-Token` | Token aleatorio de 32 bytes, almacenado como `sha256` en `service_tokens`; rol fijo `automation` |
| `nightowl-scanner` ↔ `nightowl-api` | HMAC-SHA256 con `SCANNER_HMAC_SECRET` | `ARCHITECTURE.md` §5.6 |
| `nightowl-api` → `nightowl-n8n` | HMAC-SHA256 con `N8N_WEBHOOK_SECRET` | `wf-02`/`wf-03` verifican la firma como primer nodo y descartan si falla |

Claims del JWT: `sub` (user id), `role`, `iat`, `exp`, `jti`. Sin datos personales adicionales.

### 4.2 Matriz RBAC

| Acción | `viewer` | `analyst` | `admin` | `automation` |
|---|:-:|:-:|:-:|:-:|
| Ver dashboard, activos, hallazgos, escaneos | ✅ | ✅ | ✅ | ✅ (solo lectura de activos y hallazgos) |
| Ver reporte crudo | ❌ | ✅ propios | ✅ | ❌ |
| Registrar / editar / verificar activo | ❌ | ✅ propios | ✅ | ❌ |
| Eliminar activo | ❌ | ❌ | ✅ | ❌ |
| Encolar escaneo | ❌ | ✅ propios | ✅ | ✅ (`scheduled`) |
| Cambiar estado de hallazgo / regenerar IA | ❌ | ✅ propios | ✅ | ❌ |
| Gestionar reglas | ❌ | ❌ | ✅ | ❌ |
| Reporte mensual | ❌ | ❌ | ✅ | ✅ |
| Gestionar usuarios y tokens de servicio | ❌ | ❌ | ✅ (CLI `npm run user:create`, `token:create`) | ❌ |

### 4.3 Alcance de datos (anti-BOLA)

NightOwl es **mono-organización**. `viewer` lee todo para supervisión; `analyst` **modifica** solo activos con `owner_id = sub` y lee reportes crudos solo de esos activos; `admin` sin restricción. El filtro se aplica en la capa *repository* (`WHERE owner_id = $1` cuando corresponde), nunca solo en el controlador.

---

## 5. Prevención de SSRF y abuso del motor de escaneo

### 5.1 Verificación de propiedad (RN-01)

1. Al registrar el activo se genera un token `nv_<32 hex>`; en PG solo se guarda su hash.
2. El usuario publica **uno** de:
   - DNS `TXT` en `_nightowl.<host>` con valor `nightowl-verify=<token>`.
   - Archivo `https://<host>/.well-known/nightowl-verify.txt` con el token como único contenido.
3. La verificación la ejecuta `nightowl-scanner` (`POST /v1/verifications`) aplicando **todos** los controles de §5.2–§5.5.
4. La propiedad caduca a los 30 días: `fn_enqueue_scan` rechaza con `SQLSTATE NO004` (`ASSET_VERIFICATION_EXPIRED`) los activos con `verified_at` anterior a 30 días, y el dashboard muestra el aviso de re-verificación.
5. Máximo 10 intentos de verificación por activo y día.

### 5.2 Rangos de destino prohibidos

La lista se implementa idéntica en `apps/api/src/shared/security/targetPolicy.ts`, `services/scanner/app/security/ssrf_guard.py` y `services/owlprobe/src/ip_policy.cpp`:

| IPv4 | IPv6 |
|---|---|
| `0.0.0.0/8`, `10.0.0.0/8`, `100.64.0.0/10`, `127.0.0.0/8`, `169.254.0.0/16`, `172.16.0.0/12`, `192.0.0.0/24`, `192.0.2.0/24`, `192.88.99.0/24`, `192.168.0.0/16`, `198.18.0.0/15`, `198.51.100.0/24`, `203.0.113.0/24`, `224.0.0.0/4`, `240.0.0.0/4`, `255.255.255.255/32` | `::/128`, `::1/128`, `::ffff:0:0/96` (se evalúa la IPv4 mapeada), `64:ff9b::/96`, `100::/64`, `2001:db8::/32`, `fc00::/7`, `fe80::/10`, `ff00::/8` |

Además se rechazan: nombres sin punto, `localhost`, sufijos `.local`, `.internal`, `.localhost`, nombres de servicios de `docker-compose.yml` y cualquier IP literal en `base_url` (solo se aceptan FQDN).

### 5.3 Resolución DNS y DNS rebinding

1. El scanner resuelve A/AAAA **una sola vez** por trabajo con `dnspython` (timeout 3 s).
2. Si **cualquier** IP resuelta está prohibida ⇒ `rejected` con `TARGET_RESOLVES_TO_PRIVATE_IP` (no se usa "la primera pública").
3. Todas las conexiones del trabajo (HTTP, TLS, `owlprobe`) usan esas IPs fijadas; `Host` y SNI llevan el nombre original. No hay segunda resolución ⇒ no hay rebinding.
4. Máximo 4 IPs por trabajo (las demás se ignoran y se registran en el reporte).

### 5.4 Redirecciones, esquemas y puertos HTTP

- Esquemas permitidos: `https` y `http`. Puertos HTTP permitidos: 80, 443, 8080, 8443.
- `follow_redirects` deshabilitado en `httpx`; el scanner sigue manualmente hasta `SCAN_MAX_REDIRECTS=3`, **re-aplicando §5.2–§5.3 en cada salto** y solo si el host de destino es el mismo activo o un subdominio suyo.
- Sin credenciales, cookies ni cabeceras del usuario: el scanner solo envía `GET`/`HEAD` con `User-Agent: NightOwl-Scanner/1.0 (+PUBLIC_BASE_URL)`.

### 5.5 Puertos sondeados (RN-05)

- Solo `SCAN_ALLOWED_PORTS`, máx. 32 por trabajo; validado en la API (`zod`), en el scanner (`pydantic`) y en `owlprobe` (código de salida 2).
- Escaneo TCP *connect* sin raw sockets ⇒ el contenedor no necesita `NET_RAW` ni `NET_ADMIN`.
- `owlprobe` máx. 128 sockets concurrentes y `OWLPROBE_TIMEOUT_MS=1500` por puerto.

### 5.6 Rate limiting y cuotas

| Ámbito | Límite | Capa |
|---|---|---|
| Global por IP | 300 peticiones / 15 min | `express-rate-limit` |
| `POST /auth/login` | 5 / 15 min por IP + email | `express-rate-limit` + bloqueo de cuenta en PG |
| `POST /auth/refresh` | 30 / 15 min por IP | `express-rate-limit` |
| `POST /scans` | 20 / h por usuario | `express-rate-limit` (clave = `sub`) |
| Escaneos por activo | 1 activo a la vez, ≥ 15 min entre escaneos, ≤ 48 / 24 h | `fn_enqueue_scan` (RN-03, RN-04) |
| Activos por analista | 50 | `assets.service` + trigger `trg_assets_owner_quota` en PG |
| `POST /assets/:id/verify` | 10 / día por activo | `assets.service` |
| `POST /findings/:id/remediation` | 5 / h por usuario | `express-rate-limit` |
| Concurrencia de escaneo global | `SCAN_MAX_CONCURRENCY=4` | Dispatcher + semáforo del scanner |

> `express-rate-limit` usa almacén en memoria: válido porque `nightowl-api` corre como **instancia única** (ADR-006). Las cuotas que deben sobrevivir reinicios viven en PostgreSQL.

### 5.7 Timeouts y límites de tamaño

| Operación | Límite |
|---|---|
| Trabajo completo | `SCAN_JOB_TIMEOUT_MS=120000` |
| Conexión / lectura HTTP | 5 s / `SCAN_HTTP_TIMEOUT_MS=10000` |
| Handshake TLS | 5 s |
| Cuerpo leído por respuesta | `SCAN_MAX_BODY_BYTES=1048576` (lectura en *stream*, se corta al superar) |
| Proceso `owlprobe` | `jobTimeoutMs / 2`, luego `SIGKILL` |
| Llamadas a Gemini | 20 s, 1 reintento |
| Webhook a n8n | 5 s |

### 5.8 Firewall del host para el egress del scanner

Como capa externa a Docker, el host aplica en la cadena `DOCKER-USER` reglas que **descartan** tráfico desde la subred de `egress_net` hacia los rangos de §5.2 y hacia la IP de metadatos de la nube. Script versionado en `scripts/host-firewall/` (tarea `INF-11`).

### 5.9 Uso responsable

- Términos de uso en el dashboard: el usuario declara ser propietario o tener autorización escrita.
- `audit_log` registra quién registró, verificó y escaneó cada activo, con IP de origen.
- Parada de emergencia: `docker compose stop nightowl-scanner` (los trabajos quedan en `queued` y el recolector los cierra).

---

## 6. Gestión de secretos y variables de entorno

### 6.1 Reglas

- `.env`, `secrets/` y cualquier `*.pem`/`*.key` están en `.gitignore`. Solo se versiona `.env.example` con valores vacíos.
- Secretos generados con `openssl rand -hex 32` (mín. 32 bytes). `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`, `SCANNER_HMAC_SECRET`, `N8N_WEBHOOK_SECRET` y `N8N_ENCRYPTION_KEY` son **distintos** entre sí.
- La cuenta de servicio de Google se monta como `secret` de Compose (`/run/secrets/google_sa.json`), nunca como variable.
- Credenciales de Telegram y Google viven cifradas en n8n; los flujos exportados en `workflows/n8n/` se revisan para que no contengan IDs de credenciales ni tokens.
- GitHub *secret scanning* y *push protection* activados en el repositorio.

### 6.2 Rotación

| Secreto | Periodicidad | Procedimiento |
|---|---|---|
| `JWT_*_SECRET` | 90 días o incidente | Reemplazar y reiniciar API (invalida sesiones) |
| `SCANNER_HMAC_SECRET` / `N8N_WEBHOOK_SECRET` | 90 días | Actualizar `.env` y reiniciar ambos extremos en la misma ventana |
| `N8N_SERVICE_TOKEN` | 90 días | `npm run token:create`, actualizar credencial en n8n, revocar el anterior |
| `GEMINI_API_KEY`, `TELEGRAM_BOT_TOKEN`, cuenta de servicio Google | 180 días o incidente | Consola del proveedor |
| Contraseñas de PG/Mongo | 180 días | `ALTER ROLE` / `db.updateUser` + `.env` |

### 6.3 Endpoint interno `/internal/v1`

- Se sirve en un **listener separado** `INTERNAL_PORT=3001` (no publicado en el host).
- Doble control: HMAC válido **y** IP de origen igual a la IP resuelta de `nightowl-scanner` (se refresca cada 60 s).
- El listener público `3000` responde `404` a cualquier ruta `/internal/*`.

### 6.4 Registro sin secretos

`pino` con `redact` para `req.headers.authorization`, `req.headers.cookie`, `*.password`, `*.token`, `*.apiKey`, `X-NightOwl-Service-Token`, `X-NightOwl-Signature`. La evidencia de fugas (`LEAK-002`) se enmascara antes de persistir: se conservan 4 caracteres iniciales y 4 finales.

---

## 7. Validación de entradas y codificación de salidas

- **API:** `zod` en `body`, `params` y `query` de cada ruta mediante el middleware `validate(schema)`. `base_url` debe ser `https?://FQDN[:puerto permitido]` sin credenciales, sin fragmento y ≤ 2 048 caracteres.
- **SQL:** consultas siempre parametrizadas con `pg`; prohibido concatenar.
- **Mongo:** filtros construidos con tipos validados (sin pasar objetos del usuario directamente ⇒ evita inyección de operadores `$`).
- **Dashboard:** prohibido `innerHTML` con datos de la API; se usa `textContent` y creación de nodos. La evidencia y las respuestas de IA se muestran como texto plano.
- **Cabeceras de NightOwl (servidas por `helmet`):** `Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self' data:; connect-src 'self'; frame-ancestors 'none'; base-uri 'none'; form-action 'self'`, HSTS en producción, `X-Content-Type-Options`, `Referrer-Policy: no-referrer`. NightOwl debe pasar sus propias reglas `HDR-*`.

---

## 8. Seguridad de la capa de IA

| Riesgo | Control |
|---|---|
| *Prompt injection* desde contenido del activo | La evidencia entra en el prompt truncada (≤ 512 caracteres por campo), dentro de delimitadores `<evidencia>…</evidencia>` y con la instrucción de sistema de tratarla como dato. El modelo no tiene herramientas ni acceso a red. |
| Salida maliciosa o inválida | Respuesta JSON validada con `zod`; campos de texto con longitud máxima; se renderiza como texto plano. |
| Filtración de datos a terceros | A Gemini solo se envían: `rule_code`, severidad, título, evidencia enmascarada y fragmentos del corpus. Nunca emails, tokens, IPs internas ni el reporte crudo completo. |
| Alucinación de remediaciones | RAG con umbral 0.70; `grounded: false` visible en el dashboard y en la alerta; prohibido citar CVEs no presentes en el contexto. |
| Coste descontrolado | Enriquecimiento solo para `high`/`critical`, cola con concurrencia 2, límite de regeneración 5/h por usuario, auditoría de tokens en `ai_generations`. |
| Envenenamiento del corpus | Solo `knowledge/` versionado en Git (revisión por PR) y incidentes generados de hallazgos cerrados por `analyst`/`admin`. |

---

## 9. Aislamiento de contenedores Docker

| Control | `nightowl-api` | `nightowl-scanner` | Bases de datos | `nightowl-n8n` |
|---|:-:|:-:|:-:|:-:|
| Usuario no root | ✅ 10000 | ✅ 10001 | Usuario de la imagen oficial | Usuario `node` de la imagen |
| `read_only: true` + `tmpfs /tmp` | ✅ | ✅ | ❌ (volumen de datos) | ❌ (volumen `.n8n`) |
| `cap_drop: [ALL]` | ✅ | ✅ | ✅ con `cap_add` mínimo requerido por la imagen (`CHOWN`, `SETUID`, `SETGID`, `DAC_OVERRIDE`, `FOWNER`) | ✅ |
| `no-new-privileges` | ✅ | ✅ | ✅ | ✅ |
| Límites CPU/memoria/PIDs | 1 CPU / 768 MB / 256 | 1 CPU / 512 MB / 128 | Definidos por servicio | 1 CPU / 1 GB / 256 |
| Redes | `edge_net`, `backend_net`, `scan_net`, `egress_net` | `scan_net`, `egress_net` | `backend_net` | `edge_net`, `backend_net`, `egress_net` |
| Puertos publicados | `127.0.0.1:3000` | ninguno | ninguno (solo perfil dev en `127.0.0.1`) | `127.0.0.1:5678` |

Adicionales: imágenes fijadas por tag exacto (sin `latest`); `owlprobe` con permisos `0555` y sin bit SUID; sin montaje de `/var/run/docker.sock` en ningún servicio; el editor de n8n solo accesible vía `127.0.0.1` (túnel SSH en servidores remotos) y con su gestión de usuarios activada.

---

## 10. Registro, auditoría y detección

- `audit_log` (append-only para `nightowl_app`): login exitoso/fallido, cambios de rol, alta/baja/verificación de activos, encolado de escaneos, cambios de estado de hallazgos, reutilización de refresh token.
- Logs JSON estructurados con `requestId` propagado API → scanner (`X-Request-Id`).
- Alertas internas por Telegram (`wf-02`) ante: ≥ 3 `scan.failed` consecutivos de un activo, outbox con eventos `dead`.

---

## 11. Cadena de suministro

- `npm ci` con `package-lock.json` y `pip install --require-hashes` desde `requirements.lock`.
- Dependabot para npm, pip, Docker y GitHub Actions; `npm audit --audit-level=high` bloquea CI.
- Acciones de GitHub fijadas por SHA de commit.
- Compilación de `owlprobe` con *flags* de endurecimiento (`STACK_TECH.md` §2.3) y CTest obligatorio en la etapa de build.

---

## 12. Checklist de seguridad previa a la publicación

- [ ] Suite SSRF (`QA-07`) en verde: IP literal, decimal/octal/hex (`2130706433`, `0x7f000001`), IPv6 mapeada, `localhost`, nombres de servicios Docker, redirección a `169.254.169.254`, DNS rebinding con TTL 0, dominio con registros A mixtos público/privado.
- [ ] Pruebas Bruno de BOLA/BFLA (`QA-02`, `QA-03`) en verde para cada rol.
- [ ] Rate limits verificados bajo carga (`QA-08`).
- [ ] `/internal/*` inaccesible desde el puerto 3000 y sin HMAC.
- [ ] Ningún secreto en el historial de Git (secret scanning sin alertas abiertas).
- [ ] NightOwl auditándose a sí mismo sin hallazgos `HDR-*` ni `CORS-001`.
- [ ] Contenedores con `docker inspect` conforme a §9.
- [ ] Reglas `DOCKER-USER` aplicadas en el host de producción.
