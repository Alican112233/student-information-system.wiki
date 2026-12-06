# Week 2 Progress (02.12 – 08.12)

## Done
- Shared helpers for all scripts: `scripts/common.sh` (logging, ERR trap, `.env` loading, docker checks) and `.env.example` — #17
- C++ connection layer (`DbConfig`, `Database` with libpqxx) and `sis ping` command — #18
- Multi-stage Dockerfile (ubuntu:24.04): build stage with CMake, runtime stage with only libpqxx + binary, non-root user — #18
- `start.sh`: creates network `sis-net` and volume `sis-pgdata` if missing, starts PostgreSQL, waits with `pg_isready`, builds and runs the app container, checks app → DB connection — #19
- `./sis` wrapper that runs commands inside the app container — #19
- `stop.sh` (removes containers and network, keeps the volume) and `status.sh` — #20
- `push.sh` and first public image on Docker Hub: https://hub.docker.com/r/alican112233/sis-project-app (`v0.2`, `latest`) — #21
- CI with three jobs (shellcheck, C++ build, docker build), all green; PR template with self-review checklist — #23

## Tests I ran
- `./scripts/start.sh` twice → second run only reports "already exists / already running"
- `./sis ping` → `Connected to sis-db:5432/sis_db`
- `./scripts/stop.sh` twice → second run skips everything, exit 0
- `shellcheck scripts/*.sh sis` → no issues

## Decisions
- The app is a CLI, so the app container stays alive and receives commands with `docker exec` (#16)
- `pg_isready` checks over TCP, because during first start the postgres image runs a temporary server only on the unix socket
- The volume is mounted at `/var/lib/postgresql`, which works with the postgres 18+ data layout (`postgres:latest` is now 19)
- The app container is recreated only when the image changes (image ID stored as a label)

## Problems & fixes
- `gh pr edit --milestone` failed with "Projects (classic) is being deprecated" on gh 2.46 → set milestones through the REST API instead
- I created duplicate Week 1/Week 2 milestones by mistake → moved all issues and PRs to the original milestones and deleted the duplicates
- shellcheck could not follow `source common.sh` without `-x` → added `.shellcheckrc`

## Next week
- CRUD commands (`add`, `list`, `update`, `delete`) with transactions
- Input validation and logging
- Unit and integration tests (8–10), `reset.sh`, final docs, release `v1.0`
