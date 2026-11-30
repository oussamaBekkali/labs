# Phase 04 - Service Layer

## Task

Create services for task, task-status, and developer business rules.

## Steps

1. Create `TaskService`, `TaskStatusService`, and `DevelopeurService`.
2. Reject missing titles, status IDs, developer IDs, or due dates.
3. Normalize text and validate status/developer existence.
4. Delegate persistence to models.

## Acceptance criteria

- Controllers call services rather than repeating validation.
- Services do not render HTML.
- Invalid input is reported before a database write.

