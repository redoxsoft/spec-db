# API Reference

## REST Conventions <!-- key: rest-conventions -->

PulseBoard exposes a JSON REST API rooted at `/api`:

- **Resource-oriented URLs:** Plural nouns only (`/api/tasks`, `/api/tasks/:id`). Filtering uses query parameters rather than RPC verb paths.
- **Success envelope (`200 OK`, `201 Created`):** `{ "data": <payload> }`.
- **Empty success (`204 No Content`):** Empty body on resource deletion.
- **Error envelope (`400 Bad Request`, `404 Not Found`):** `{ "error": { "code": "<UPPER_SNAKE_CODE>", "message": "<human-readable message>" } }`.

## GET /api/health - Service Health <!-- key: get-health -->

Returns API service and SQLite storage readiness.

- **Status:** `200 OK`
- **Response:**

```json
{
  "data": {
    "service": "pulseboard-api",
    "storage": "sqlite",
    "status": "ok",
    "version": "1.0.0"
  }
}
```

## GET /api/tasks - List & Filter Tasks <!-- key: list-tasks -->

Returns tasks ordered newest-first. Supports optional query filters:

- `status` — `todo` | `in_progress` | `done`
- `category` — `Backend` | `Frontend` | `Infra` | `UX`
- `q` — case-insensitive match against `title`, `taskKey`, or `assignee`
- **Status:** `200 OK` (or `400 Bad Request` with `VALIDATION_ERROR` if a filter enum is invalid)

## GET /api/tasks/:id - Get Task by ID <!-- key: get-task -->

Returns a single task resource by UUID/ID.

- **Status:** `200 OK` with `{ "data": Task }`, or `404 Not Found` with `{ "error": { "code": "NOT_FOUND", "message": "Task not found." } }`.

## POST /api/tasks - Create Task <!-- key: create-task -->

Creates a new task in `todo` status with an auto-generated `PLS-xxx` key.

- **Request Body:** `{ "title": string, "description"?: string, "priority"?: "low" | "medium" | "high", "category"?: "Backend" | "Frontend" | "Infra" | "UX", "assignee"?: string }`
- **Status:** `201 Created` with `Location: /api/tasks/:id` header and `{ "data": Task }`, or `400 Bad Request` (`VALIDATION_ERROR`).

## PATCH /api/tasks/:id - Update Task Attributes <!-- key: update-task -->

Partially updates one or more fields on an existing task.

- **Request Body:** Any subset of `{ "title", "description", "status", "priority", "category", "assignee" }`
- **Status:** `200 OK` with `{ "data": Task }`, `400 Bad Request` (`VALIDATION_ERROR`), or `404 Not Found` (`NOT_FOUND`).
