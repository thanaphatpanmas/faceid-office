# Face ID Office

An office attendance system that uses face recognition for check-in and check-out.

**Project context:** Academic project. No longer in active development.

## Tech Stack

TypeScript, Next.js, NestJS, Python, FastAPI, PostgreSQL, and Redis.

## Getting Started

Copy [.env.example](.env.example) to `.env` and configure PostgreSQL and Redis. From the repository root, install the workspace dependencies and start the backing services:

```bash
pnpm install
docker compose up -d
```

Follow the setup guides for the [web app](client/README.md), [API](server/README.md), and [face recognition service](ai/README.md).

## Project Structure

- [client/](client/) — Web app.
- [server/](server/) — Attendance API and image storage.
- [ai/](ai/) — Face recognition service.
- [docker-compose.yml](docker-compose.yml) — PostgreSQL and Redis services.

## Original Development Workflow

Development branched from `dev` and used `feature/<module>/<task-name>`, `fix/<module>/<description>`, `hotfix/<module>/<critical-issue>`, `refactor/<module>/<description>`, or `ci/<system>/<task>`. See [commitlint.config.js](commitlint.config.js) for the commit message rules.

## Image Storage

Under `storage/<admin_id>/`, `detection-images/` groups known and unknown detections by camera and session. `profile-images/` stores profile photos by person ID. `face-images/<person_id>/` stores reference photos for each person.
