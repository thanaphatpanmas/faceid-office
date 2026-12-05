# Face ID Office

An office attendance system that uses face recognition for check-in and check-out. It stores reference faces, detection images, and attendance records.

> **Status** · Academic project · Discontinued

## Tech Stack

TypeScript, Next.js, NestJS, Prisma, Python, FastAPI, PostgreSQL, and Redis.

## Getting Started

Use Node.js 20, pnpm, Docker Compose, and Python 3.11 with Poetry. Copy the [root environment example](.env.example) to `.env` and configure PostgreSQL and Redis. From the repository root, run:

```bash
pnpm install
docker compose up -d
```

Configure each service from its environment example. Run each application in a separate terminal.

| Service | Setup | Start command from its directory |
| --- | --- | --- |
| API | [Environment](server/.env.example) · [Prisma and database setup](server/README.md) | `pnpm dev` |
| Face recognition | [Environment](ai/.env.example) · [Python setup](ai/README.md) | `poetry run fastapi dev` |
| Web app | [Environment](client/.env.example) · [Client guide](client/README.md) | `pnpm dev` |

## Project Structure

- [client/](client/) — Attendance and camera interface.
- [server/](server/) — Attendance API and image storage.
- [ai/](ai/) — Face recognition service.
- [docker-compose.yml](docker-compose.yml) — PostgreSQL and Redis.

## Image Storage

Under `storage/<admin_id>/`, `detection-images/` groups known and unknown detections by camera and session, `profile-images/` stores profile photos, and `face-images/<person_id>/` stores reference faces.

## Development History

Work branched from `dev`. The original branch prefixes were `feature/`, `fix/`, `hotfix/`, `refactor/`, and `ci/`. [Commit message rules](commitlint.config.js).
