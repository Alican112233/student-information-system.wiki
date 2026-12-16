# Database and Transactions

## Table

All records are in one table, `students`. The application creates it if it does not exist.

| Column | Type | Rule |
|---|---|---|
| `id` | INTEGER | Primary key, greater than 0 |
| `name`, `surname` | VARCHAR(50) | Required |
| `department` | VARCHAR(10) | Required |
| `email` | VARCHAR(100) | Required, unique |
| `created_at`, `updated_at` | TIMESTAMPTZ | Set automatically |

## Transactions

Add, update and delete use the `inTransaction` helper in `src/student_repository.cpp`:

- If every step succeeds, it commits.
- If any step throws an exception, it rolls back, writes a warning to the log and passes the error on.

Example: an update changes both name and e-mail, but the e-mail belongs to another student. The whole update is rolled back, so the name does not change either. The test `FailedUpdateIsRolledBack` checks this.

## Protection against bad data

- **SQL injection:** values are sent as parameters (`$1`, `$2`), never added to the SQL text.
- **Two updates at the same time:** `SELECT ... FOR UPDATE` locks the row until the transaction ends.
- **Two inserts at the same time:** the primary key and unique constraint reject the second one, even if both passed the earlier check.
