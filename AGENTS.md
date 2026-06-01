# Compliance Manager — Cursor Cloud instructions

## Repository layout

The git workspace root contains `compliance-mgr-feature-adhi-changes.zip`. Extract it once (or rely on the VM update script) and work from:

`extracted/compliance-mgr-feature-adhi-changes/`

Runnable apps: `v_API` (FastAPI) and `v_UI` (Vite + React).

## Required infrastructure (must be running)

| Service | How to start | Default |
|--------|----------------|---------|
| PostgreSQL | `sudo pg_ctlcluster 16 main start` (or `sudo service postgresql start`) | DB `ValidateNow`, user `user` / password `root` (see `v_API/.env.example`) |
| Neo4j | From `v_API`: `sudo docker compose -f docker-compose.neo4j.yml up -d` | `bolt://localhost:7687`, user `neo4j` / password `neo4j_password` |
| API | `cd v_API && source .venv/bin/activate && python -m app.main` | http://127.0.0.1:8005 |
| UI | `cd v_UI && npm run dev` | http://127.0.0.1:5175 |

Docker: use `sudo docker` if the daemon socket is not in your group. `dockerd` may need to be started manually in cloud VMs (see setup notes in VM snapshot).

## First-time `.env` (API)

Copy `v_API/.env.example` → `v_API/.env` and set at minimum:

- `JWT_SECRET_KEY` (any non-empty dev value)
- `DEFAULT_ADMIN_EMAIL` / `DEFAULT_ADMIN_PASSWORD` — use a **real** domain (e.g. `admin@example.com`); `.local` addresses fail email validation on login.

Optional: `LLM_ENABLED=False` to avoid external LLM calls during local dev.

## Tests

From `v_API` with venv active:

```bash
PYTHONPATH=. pytest
```

Expect most tests to pass; a few lifecycle tests use incomplete fakes and may fail independently of environment health.

## Lint

No ESLint/Ruff/Makefile lint targets are defined in this repo.

## Linux UI note

Vite on Linux is case-sensitive. If the dev server reports missing `@/app/components/ui/Badge` (or similar), imports must match the **lowercase** filenames under `v_UI/src/app/components/ui/` (e.g. `badge.tsx`, not `Badge`).

## Seeded admin (default dev)

After first API start with admin env vars set: `admin@example.com` / `Admin123!` (if you used the example values above).

## Optional

- Weaviate: `docker compose -f docker-compose.weaviate.yml up -d` in `v_API`
- OpenAPI: http://127.0.0.1:8005/docs
