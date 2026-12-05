# NightOwl

NightOwl is a defensive API audit and monitoring platform (Mini-SOC). It verifies asset ownership, performs HTTP, TLS, latency, data-leak and exposed-port checks, stores findings, and produces grounded remediation recommendations.

## Architecture

NightOwl uses a hybrid modular monorepo:

- `nightowl-api`: Node.js, Express and strict TypeScript
- `nightowl-scanner`: Python, FastAPI and C++ `owlprobe`
- PostgreSQL for transactional state and business invariants
- MongoDB for raw scan reports and AI generation audit records
- Qdrant for OWASP and remediation knowledge retrieval
- n8n for scheduling, Telegram alerts and Google Sheets reporting
- An HTML, Tailwind CSS and vanilla JavaScript dashboard

## Documentation

- [Master context](docs/IA_CONTENT.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Technology stack](docs/STACK_TECH.md)
- [Security controls](docs/SECURITY.md)
- [Architecture decisions](docs/DECISIONS.md)
- [Technical backlog](docs/TASK.md)
- [AI agents](docs/AGENTS.md)
- [Engineering skills and standards](docs/SKILLS.md)
- [Implementation roadmap](docs/ROADMAP.md)

The complete setup and execution plan is maintained under [docs/](docs/). Start with the master context and then follow the recommended reading order in [docs/IA_CONTENT.md](docs/IA_CONTENT.md).

## Core Network Names

| Service | Internal port | Host publication |
|---|---:|---|
| `nightowl-api` | 3000 public / 3001 internal | `127.0.0.1:3000` |
| `nightowl-scanner` | 8000 | Not published |
| `nightowl-postgres` | 5432 | Development profile only |
| `nightowl-mongo` | 27017 | Development profile only |
| `nightowl-qdrant` | 6333 | Development profile only |
| `nightowl-n8n` | 5678 | `127.0.0.1:5678` |

## Development Status

This repository contains the implementation-ready architectural documentation and technical backlog. Application production code is defined incrementally by the roadmap and task checklist.
