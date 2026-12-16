# Testing

The project has 17 GoogleTest tests.

| Type | Count | Needs a database | What it checks |
|---|---|---|---|
| Unit | 9 | No | Input validation and command-line parsing |
| Integration | 8 | Yes | Add, list, update, delete and rollback on real PostgreSQL |

## Run the tests

```bash
./scripts/start.sh
./scripts/test.sh
```

Without a running database, the integration tests are skipped. They use only IDs 990001-990099 and delete them afterwards, so other records are not changed.

## CI

GitHub Actions runs on every pull request and on pushes to `main` and `develop`:

1. **ShellCheck** checks the Bash scripts.
2. **Build and test** compiles the program, runs all tests against a PostgreSQL service and tries each CRUD command.
3. **Docker image** builds the image. It runs only if step 2 passes.
