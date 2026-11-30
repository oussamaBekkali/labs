---
marp: true
theme: default
paginate: true
size: 16:9
style: |
  section {
    font-family: "Segoe UI", Arial, sans-serif;
    font-size: 28px;
    padding: 48px 64px;
    background: #101827;
    color: #e8eef7;
  }
  section.light {
    background: #f5f8fc;
    color: #202b3c;
  }
  h1, h2 { color: #56c2d6; }
  section.light h1, section.light h2 { color: #1769aa; }
  strong { color: #73d6bd; }
  section.light strong { color: #1769aa; }
  pre { font-size: 0.75em; }
---

# Lab: Build a Mini MVC Framework in PHP

**Student:** [STUDENT_NAME]  
**Supervisor:** [SUPERVISOR_NAME]

---

<!-- _class: light -->

## Presentation outline

1. Technical stack
2. MVC concepts
3. Task-project problem
4. Framework architecture
5. Implementation phases
6. Final deliverable

---

## Technical stack

- **PHP 8.3:** server-side application language.
- **PDO:** database access with prepared statements.
- **SQLite or MySQL:** persistent article and category data.
- **PHP built-in server:** local lab development.
- **HTML templates:** server-rendered views.
- **PHP test runner:** framework and integration verification.

---

<!-- _class: light -->

## Key concepts

- **MVC:** separates data, presentation, and request coordination.
- **Router:** maps a method and URI to application code.
- **Model:** represents and stores domain data.
- **Active Record:** lets a model save and load itself.
- **Service:** keeps reusable business rules outside controllers.
- **View:** renders prepared data as HTML.

---

## Request flow

```text
Browser
  -> Router
  -> Controller
  -> Service
  -> Model + PDO
  -> Database
  -> View
```

---

<!-- _class: light -->

## Problem

An application becomes hard to maintain when it mixes:

- SQL queries
- HTML rendering
- Form validation
- Routing
- Application rules

The lab solves this by assigning each responsibility to a clear component.

---

## Proposed solution

Build a reusable mini-framework for the task-management project:

- Task entity
- TaskStatus entity
- Developeur entity
- Status and developer relationships
- HTTP router
- Active Record models
- Task, status, and developer services
- Controller and view layers
- CRUD integration

---

<!-- _class: light -->

## Phase 1: Hello World

```php
<?php

echo "Hello, Task-Project MVC!";
```

```bash
php -S localhost:8000 -t public
```

Open `http://localhost:8000` and verify the response.

---

## Phase 2: Database

```sql
CREATE TABLE task_statuses (
  id INTEGER PRIMARY KEY,
  name TEXT NOT NULL
);

CREATE TABLE developeurs (
  id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  email TEXT NOT NULL UNIQUE
);
```

Use PDO and a placeholder for dynamic values:

```php
$statement = $pdo->prepare(
    'SELECT * FROM tasks WHERE id = :id'
);
$statement->execute(['id' => $id]);
```

---

<!-- _class: light -->

## Phase 3: Active Record

```php
class Task
{
    public function all(): array {}
    public function find(int $id): ?array {}
    public function create(array $data): int {}
    public function update(int $id, array $data): bool {}
    public function delete(int $id): bool {}
}
```

The model exposes domain operations without embedding HTML or routing.

---

## Phase 4: Service

```php
final class TaskService
{
    public function create(array $data): int
    {
        $this->validate($data);
        return $this->taskModel->create($data);
    }
}
```

The service owns reusable rules; the controller owns HTTP behavior.

---

<!-- _class: light -->

## Phase 5: Router

```php
$router->get('/tasks', [TaskController::class, 'index']);
$router->get('/tasks/{id}', [TaskController::class, 'show']);
$router->post('/tasks', [TaskController::class, 'store']);
$router->put('/tasks/{id}', [TaskController::class, 'update']);
$router->delete('/tasks/{id}', [TaskController::class, 'destroy']);
```

The router extracts parameters and dispatches the matching controller action.

---

## Phase 6: Integration

Implement CRUD for all three entities:

| Entity | Create | Read | Update | Delete |
| :--- | :---: | :---: | :---: | :---: |
| TaskStatus | Yes | Yes | Yes | Yes |
| Developeur | Yes | Yes | Yes | Yes |
| Task | Yes | Yes | Yes | Yes |

Use redirects after write operations and flash messages for feedback.

---

<!-- _class: light -->

## Testing the framework

- Route matching and 404 behavior
- PDO connection and migrations
- Model CRUD operations
- Task data validation
- Status and developer foreign-key integrity
- Controller-to-view rendering

---

## Final deliverable

- Runnable mini-framework
- Task, TaskStatus, and Developeur CRUD
- Prepared PDO queries
- Router and controller dispatch
- Service and model separation
- Test instructions and results

