<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/nightowl-logo-horizontal-night.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/nightowl-logo-horizontal-day.png">
    <img alt="NightOwl" src="assets/nightowl-logo-horizontal-night.png" width="420">
  </picture>
</p>

# NightOwl

NightOwl es una plataforma defensiva de auditoría y monitoreo de APIs (Mini-SOC). Verifica la propiedad de los activos, realiza comprobaciones HTTP, TLS, latencia, filtraciones de datos y puertos expuestos, almacena los hallazgos y genera recomendaciones de remediación fundamentadas.

## Identidad visual y paleta de colores

NightOwl utiliza la paleta oficial **Obsidian Amethyst** (púrpura ejecutivo maduro, sin tonos azules ni dorados para evitar colisión con los estados del semáforo).

| Rol | Modo Noche (`dark`) | Modo Día (`light`) |
|---|---|---|
| Fondo base | `#0E0918` (Obsidian Purple) | `#FAF9FC` (Alabaster Violet) |
| Superficie / tarjeta | `#171126` | `#FFFFFF` |
| Tinta primaria (`Night`) | `#F8F7FC` | `#1C1030` (Sovereign Plum) |
| Acento de marca (`Owl`) | `#A855F7` (Luminous Amethyst) | `#7C3AED` (Royal Violet) |

Los recursos de marca viven en [assets/](assets/) (`favicon.ico` multi-resolución y 4 lockups PNG día/noche en horizontal y vertical). El mapa completo de tokens y colores semánticos del semáforo está en [docs/STACK_TECH.md](docs/STACK_TECH.md) §2.9.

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
