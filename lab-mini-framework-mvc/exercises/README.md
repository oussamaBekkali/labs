# Task-Project MVC Exercises

Work inside [`task-project-mvc/`](../task-project-mvc/).

## Phase 01 - Project setup

Create this structure:

```text
task-project-mvc/
├── app/
│   ├── Controllers/
│   ├── Models/
│   ├── Services/
│   └── Views/
├── config/
├── public/
├── tests/
└── database/
```

Create `public/index.php` and verify this Hello World:

```php
<?php

echo "Hello, Task-Project MVC!";
```

Start the server:

```bash
cd task-project-mvc
php -S localhost:8000 -t public
```

Open `http://localhost:8000`.

## Phase 02 - Database

- Create a SQLite or MariaDB/MySQL database.
- Define `categories` and `articles`.
- Add an article foreign key referencing `categories.id`.
- Create `config/database.php` with PDO configuration.
- Verify the connection before writing application code.

Example PDO connection:

```php
<?php

$pdo = new PDO(
    "sqlite:" . __DIR__ . '/../database/miniblog.sqlite',
    null,
    null,
    [
        PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
        PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
    ]
);
```

## Phase 03 - Active Record models

Implement `Task`, `TaskStatus`, and `Developeur`.

Required methods:

- `all(): array`
- `find(int $id): ?array`
- `create(array $data): int`
- `update(int $id, array $data): bool`
- `delete(int $id): bool`

Use prepared statements for every dynamic value.

## Phase 04 - Service layer

Create:

- `TaskService`
- `TaskStatusService`
- `DevelopeurService`

Validate required fields, check category existence, and normalize slugs. Keep SQL outside the service when possible.

## Phase 05 - Controller and view

Create an index and detail action for articles and categories.

Example controller flow:

```php
<?php

final class TaskController
{
    public function index(): void
    {
        $articles = $this->articleService->all();
        require __DIR__ . '/../Views/tasks/index.php';
    }
}
```

## Phase 06 - Router

Map HTTP methods and paths:

```php
$router->get('/tasks', [TaskController::class, 'index']);
$router->get('/tasks/{id}', [TaskController::class, 'show']);
$router->post('/tasks', [TaskController::class, 'store']);
$router->put('/tasks/{id}', [TaskController::class, 'update']);
$router->delete('/tasks/{id}', [TaskController::class, 'destroy']);
```

Dispatch only the exact HTTP method and route pattern.

## Phase 07 - Integration

Complete full CRUD for:

- Categories
- Tasks
- Task statuses
- Developers

Verify category-to-article relationships and redirect after create, update, and delete operations.

## Testing

Test at least:

- PDO connects and creates tables.
- Router matches and rejects routes.
- Models perform CRUD operations.
- Task validation rejects empty titles.
- Task index renders task names.
- Delete operations do not leave an article referencing a missing category.

## Final deliverable

The student repository must include:

- Working setup instructions.
- Database schema.
- Framework source code.
- Task-project CRUD interface.
- Tests and results.
- A short architecture explanation.

