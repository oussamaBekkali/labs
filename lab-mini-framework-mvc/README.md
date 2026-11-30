# Lab: Build a Mini MVC Framework in PHP

## 1. Need for the technical project

- PHP applications are often difficult to extend when SQL, HTML, validation, and routing are mixed in the same files.
- This lab teaches how to separate concerns with a small MVC framework.
- The project-tracking application uses `Task`, `TaskStatus`, and `Developeur` entities to demonstrate the complete request lifecycle.
- Expected result: a runnable CRUD blog built with PHP, PDO, a router, controllers, models, services, views, and tests.

## 2. Concepts and techniques to learn

- **MVC**: separates data access (Model), HTTP coordination (Controller), and rendering (View).
- **Router**: maps an HTTP method and URI to a controller action (for example, `GET /tasks` opens `TaskController::index()`).
- **PDO**: provides secure database access and prepared statements.
- **Active Record**: a model object can load and persist its own database row (for example, `$article->save()`).
- **Service**: contains reusable application rules outside controllers (for example, category validation).
- **HTTP request flow**: route → controller → service/model → view or redirect.
- **Testing**: verifies framework behavior such as routes, database operations, and rendered pages.

## 3. Expected outcome

Create a complete English technical lab that enables students to build the task-management mini-framework in `task-project-mvc/` step by step.

The deliverable must include:

- A research document that defines MVC, Active Record, PDO, routing, services, and controller-view responsibilities.
- Seven implementation phases: project setup, database, model, service, controller/view, router, and integration.
- Runnable PHP examples and explicit file locations for each phase.
- CRUD operations for `Task`, `TaskStatus`, and `Developeur`.
- Unit and integration test instructions.
- A final checklist and self-evaluation grid.
- A Marp presentation that summarizes the stack, architecture, problem, and solution.

Constraints:

- Use PHP 8.3 or newer and the repository convention of PDO.
- Keep the implementation as the student's deliverable; do not replace instructions with a completed framework.
- Include a quick start and a working Hello World before CRUD work.
- Use prepared SQL statements and never concatenate untrusted input into queries.

## Lab documents

| Document | Description |
| :--- | :--- |
| [Architecture research](./resources/architecture/architecture.md) | Framework design and component responsibilities |
| [Exercise guide](./exercises/README.md) | Seven implementation phases and final tests |
| [Task-project workspace](./task-project-mvc/README.md) | Student implementation workspace |
| [Presentation](./presentation.md) | Marp slide deck |

