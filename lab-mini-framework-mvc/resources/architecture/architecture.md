# Mini MVC Framework Architecture

## Goals

The framework should make the request path predictable:

```text
Browser
  -> public/index.php
  -> Router
  -> Controller
  -> Service (optional)
  -> Model / PDO
  -> Database
  -> View
  -> HTML response
```

## Components

### Router

- Accepts HTTP method and URI.
- Associates a route with a controller and action.
- Passes route parameters, such as an article ID.
- Example: `GET /tasks/{id}` → `TaskController::show($id)`.

### Controller

- Receives an HTTP request.
- Validates or prepares input.
- Calls a service or model.
- Returns a view or redirect.
- Should not contain SQL or HTML.

### Model

- Represents one domain entity.
- Uses PDO to read and write data.
- Implements the Active Record pattern when each object manages its own persistence.
- Example operations: `find()`, `all()`, `save()`, `delete()`.

### Service

- Encapsulates reusable application rules.
- Keeps controllers focused on HTTP coordination.
- Example: `TaskService::create(array $data)` validates data and creates the task.

### View

- Converts prepared data into HTML.
- Should not execute SQL or modify application state.
- PHP templates may use variables supplied by the controller.

### Database layer

- PDO owns connections and prepared statements.
- A single configuration source supplies host, database, user, and password.
- Use `PDO::ERRMODE_EXCEPTION` and placeholders such as `:title`.

## Task management design

```text
TaskStatus 1 ──── * Task
Developeur 1 ──── * Task

TaskStatus
- id
- name

Developeur
- id
- name
- email

Task
- id
- title
- description
- task_status_id
- developeur_id
- due_date
```

## Separation rules

| Action | Responsible component |
| :--- | :--- |
| Match `/tasks/5` | Router |
| Read `id = 5` | Controller |
| Check article data | Service |
| Query article | Model |
| Render article | View |

## Architecture diagram

See [diagrams/](./diagrams/) for the location of project diagrams.

