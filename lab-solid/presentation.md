---
marp: true
theme: gaia
paginate: true
size: 16:9
author: oussama bekkali
---

<!-- _class: lead -->

# Discover the SOLID Principles

**Student:** Bekkali Oussama
**Supervisor:** ES-SARRAJ Fouad

<!-- This lab demonstrates how SOLID principles improve maintainable PHP design. -->

---

<!-- _class: light -->

## Presentation outline

1. Technical stack
2. SOLID definitions
3. Project need
4. Five demonstrations
5. Implementation and demo

<!-- This outline shows the journey from project context to executable principles. -->

---

## Introduction & technical stack

- **PHP 8.5.10 CLI** — executes standalone examples.
- **Markdown** — documents tutorials and slides.
- **Marp** — renders the presentation.
- **No dependencies** — runs without Composer packages.

> Domain objects are educational simulations, not application code.

<!-- This stack keeps each SOLID example simple, local, and dependency-free. -->

---

<!-- _class: light -->

## Definitions

| Principle | Core idea                                   |
| :-------- | :------------------------------------------ |
| SRP       | One main responsibility                     |
| OCP       | Extend behavior, avoid stable-code rewrites |
| LSP       | Safe implementation substitution            |
| ISP       | Small, focused interfaces                   |
| DIP       | Depend on abstractions                      |

SOLID is guidance, not an abstraction mandate.

<!-- Each principle addresses a different risk in software design or evolution. -->

---

## Problem and need

- Coupled task logic becomes harder to change and test.
- Storage changes should not affect request handling or task rules.
- New task exports should not require rewriting stable reporting.
- Project context: `Developer`, `Task`, `TaskStatus`.
<!--
The project needs clear boundaries so task requirements can evolve independently. -->

<!-- Placeholder: architecture diagram for HTTP -> business rules -> persistence -->

---

<!-- _class: light -->

## SRP — Separate responsibilities

```php
$counts = $summary->countByStatus($tasks);
echo $presenter->render($counts);
```

- Status counting and report formatting are separate.

<!-- SRP gives each class one main reason to change. -->

<!-- Placeholder: screenshot of SRP output -->

---

## OCP — Extend with exporters

```php
interface TaskExporter
{
    public function export(array $tasks): string;
}
```

- JSON and CSV implement the same contract.
- Add CSV behavior without rewriting `TaskReportService`.

<!-- OCP allows new export formats by extension rather than modification of stable code. -->

<!-- Placeholder: exporter diagram -->

---

<!-- _class: light -->

## LSP — Substitute collections

- Array and JSON collections implement `TaskCollection`.
- `TaskListPrinter` uses either implementation.
- Both return the same task shape and behavior.

<!-- LSP ensures that replacing a collection does not surprise the caller. -->

<!-- Placeholder: code or diagram for collection substitution -->

---

## ISP — Keep interfaces focused

```php
interface TaskReader
{
    public function findById(int $id): ?Task;
}
```

- Reading is separate from saving and deleting.
- A read-only dashboard depends only on `TaskReader`.

<!-- ISP prevents clients from depending on operations they never use. -->

---

<!-- _class: light -->

## DIP — Inject the task abstraction

- `TaskStatusReport` depends on `TaskReader`.
- Array and JSON-string adapters implement the contract.
- Report logic remains unchanged when sources vary.

<!-- DIP makes high-level report logic independent of concrete data sources. -->

<!-- Placeholder: diagram of report -> TaskReader <- adapters -->

---

## Quick Start

```powershell
php --version
php hello-world.php
php .\SRP\exemple.php
php .\OCP\exemple.php
php .\LSP\exemple.php
php .\ISP\exemple.php
php .\DIP\exemple.php
```

Validate with `php -l` for each PHP file.

<!-- Run these commands from `lab-solid` to validate the environment and all demonstrations. -->

---

<!-- _class: light -->

## Implementation / demo

1. Run SRP and verify status counts.
2. Run OCP and compare JSON and CSV output.
3. Run LSP and compare both collections.
4. Run ISP and confirm read-only access.
5. Run DIP and compare array and JSON reports.

<!-- Each demo provides observable evidence that the corresponding principle works. -->

<!-- Placeholder: live terminal screenshot -->
