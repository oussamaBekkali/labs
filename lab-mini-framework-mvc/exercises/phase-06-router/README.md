# Phase 06 - Router

## Task

Implement method-and-path route dispatch.

## Steps

1. Register GET, POST, PUT, and DELETE routes.
2. Support route parameters such as `{id}`.
3. Call the matching controller action.
4. Return a 404 response for unknown routes.

## Acceptance criteria

- `/tasks/5` dispatches `show(5)` or the equivalent implementation.
- POST and GET routes do not use the same path incorrectly.
- Unknown methods and routes receive a clear response.

