# NightOwl

NightOwl es una plataforma defensiva de auditoría y monitoreo de APIs (Mini-SOC). Verifica la propiedad de los activos, realiza comprobaciones HTTP, TLS, latencia, filtraciones de datos y puertos expuestos, almacena los hallazgos y genera recomendaciones de remediación fundamentadas.

## Arquitectura

NightOwl utiliza un monorepo modular híbrido:

- `nightowl-api`: Node.js, Express y TypeScript estricto
- `nightowl-scanner`: Python, FastAPI y C++ `owlprobe`
- PostgreSQL para el estado transaccional y las invariantes de negocio
- MongoDB para los reportes crudos de escaneo y el registro de generación con IA
- Qdrant para la recuperación de conocimiento OWASP y remediaciones
- n8n para la programación, las alertas de Telegram y los reportes de Google Sheets
- Dashboard en HTML, Tailwind CSS y JavaScript estándar

## Documentación

- [Contexto maestro](docs/IA_CONTENT.md)
- [Arquitectura](docs/ARCHITECTURE.md)
- [Stack tecnológico](docs/STACK_TECH.md)
- [Controles de seguridad](docs/SECURITY.md)
- [Decisiones de arquitectura](docs/DECISIONS.md)
- [Backlog técnico](docs/TASK.md)
- [Agentes de IA](docs/AGENTS.md)
- [Habilidades y estándares de ingeniería](docs/SKILLS.md)
- [Roadmap de implementación](docs/ROADMAP.md)

El plan completo de configuración y ejecución se mantiene en [docs/](docs/). Comienza con el contexto maestro y continúa con el orden de lectura recomendado en [docs/IA_CONTENT.md](docs/IA_CONTENT.md).

## Nombres centrales de red

| Servicio | Puerto interno | Publicación en el host |
|---|---:|---|
| `nightowl-api` | 3000 público / 3001 interno | `127.0.0.1:3000` |
| `nightowl-scanner` | 8000 | No publicado |
| `nightowl-postgres` | 5432 | Solo perfil de desarrollo |
| `nightowl-mongo` | 27017 | Solo perfil de desarrollo |
| `nightowl-qdrant` | 6333 | Solo perfil de desarrollo |
| `nightowl-n8n` | 5678 | `127.0.0.1:5678` |

## Estado del desarrollo

Este repositorio contiene la documentación arquitectónica lista para implementar y el backlog técnico. El código de producción de la aplicación se implementará de forma incremental según el roadmap y la lista de tareas.

## Licencia

Este proyecto se distribuye bajo la [Licencia MIT](LICENSE).
