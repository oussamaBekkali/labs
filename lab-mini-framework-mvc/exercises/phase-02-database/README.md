# Phase 02 - Database

## Task

Create a database schema and a reusable PDO connection.

## Steps

1. Create `tasks`, `task_statuses`, and `developeurs` tables.
2. Link each task to one status and one developer.
3. Create `config/database.php`.
4. Test the connection and list a known table.

## Acceptance criteria

- PDO throws exceptions on database errors.
- Queries use prepared statements.
- Database credentials are kept outside source control.

