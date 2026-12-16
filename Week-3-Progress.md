# Week 3 Progress (09.12 – 18.12)

## Done (15.12)
- CRUD commands add / list / update / delete with libpqxx — #25, PR #28
- Each write runs in one transaction; update locks the row with SELECT ... FOR UPDATE
- Input validation and file logging, `sis log` — #26, PR #29
- 17 GoogleTest tests (9 unit, 8 integration), `scripts/test.sh`, tests in CI — #27, PR #30
- Docker Hub image v0.3

## Done (16.12)
- `reset.sh` removes containers, network and volume, and asks before deleting data — PR #31
- Final README, INSTALL and MANUAL, now in the project root — PR #32
- Release v1.0: merged develop into main (PR #34), GitHub release, Docker Hub image `v1.0`

## Tests I ran (16.12)
- `reset.sh --yes` twice on a separate test setup → second run skips everything without error

## Problems & fixes
- The ERR trap did not run when a command failed inside a function → scripts now use `set -Eeuo pipefail` (PR #31)
- CI failed on PR #32 while installing packages, because `packages.microsoft.com` returned 403 → read the log, ran the failed job again, it passed

## Next
- Presentation
