# Architecture

Two containers run on one private bridge network. Bash scripts manage them, Docker Compose is not used.

| Resource | Name | Purpose |
|---|---|---|
| Container | `sis-app` | C++ command-line application |
| Container | `sis-db` | PostgreSQL (official image) |
| Network | `sis-net` | Connects the two containers |
| Volume | `sis-pgdata` | Keeps the database files |

## What happens when I run a command

1. `./sis list` runs on the host and calls `docker exec` on `sis-app`.
2. The program reads the connection settings from the `DB_*` environment variables.
3. It connects to `sis-db` by name. Docker's DNS resolves the name inside `sis-net`.
4. It runs the SQL with libpqxx, prints the result and exits.

## Design decisions

- **The app container runs `sleep infinity`.** A CLI program exits after each command. Keeping the container alive lets `docker exec` send commands to it.
- **Data is in a named volume.** Containers can be removed and created again without losing data. Only `reset.sh` deletes the volume.
- **The database port is not published by default.** Only containers on `sis-net` can reach it.
- **The Dockerfile has several stages.** The compiler stays in the build stage, so the final image contains only the program and its runtime libraries.
