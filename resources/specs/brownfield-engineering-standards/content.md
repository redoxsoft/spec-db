# Team Engineering Standards

## Overview <!-- key: overview -->

Every feature shipped in this codebase must satisfy the backend, API documentation, frontend, and testing standards below. Implementation runs must explicitly record how each `STD-*` rule was verified.

> [!IMPORTANT]
> Any new or modified API endpoint, query filter, or payload field requires updating `docs/API.md` in the repository during the same delivery run (`STD-API-DOCS`).

## 1. STD-REST - RESTful Resource Design <!-- key: std-rest -->

Design HTTP endpoints around noun resources and standard HTTP semantics:

- **Noun-only paths:** Use plural resource nouns (`/api/tasks`, `/api/tasks/:id`, `/api/tasks/:id/comments`). Never place action verbs in URLs (such as `/toggle`, `/star`, `/clear-completed`, or `/rename`).
- **Query filtering:** Express collection filters via query parameters (for example, `GET /api/tasks?status=done` or `DELETE /api/tasks?status=done`).
- **HTTP methods & status codes:**
  - `GET` returns `200 OK`
  - `POST` returns `201 Created` and sets the `Location` header to the new resource URI
  - `PATCH` returns `200 OK` for partial attribute updates on a resource
  - `DELETE` returns `204 No Content` with an empty response body

## 2. STD-ENVELOPE - Consistent JSON Envelopes <!-- key: std-envelope -->

Keep wire responses uniform across all endpoints:

- **Success (`200` / `201`):** Wrap payloads in `{ "data": <payload> }` (`204 No Content` returns an empty body).
- **Error (`400` / `404`):** Return `{ "error": { "code": "<UPPER_SNAKE_CODE>", "message": "<human-readable message>" } }` (`VALIDATION_ERROR` for invalid input, `NOT_FOUND` for missing resources).

## 3. STD-API-DOCS - Repository API Documentation Sync <!-- key: std-api-docs -->

Keep repository API documentation synchronized with code:

- Whenever an `/api/*` endpoint, sub-resource, query parameter, or request/response attribute is added or changed, update **`docs/API.md`** in the git repository with the HTTP method, path, parameters/request body, and response status codes before finishing delivery.

## 4. STD-BACKEND-LAYER - Thin Routes & SQLite Repository <!-- key: std-backend-layer -->

Maintain clean backend boundaries across `server/`:

- **Domain (`server/domain/`):** Define TypeScript types and validation functions that throw `DomainValidationError`.
- **Repository (`server/repositories/`):** Encapsulate all `node:sqlite` SQL queries inside repository classes. Never write SQL inside Express route handlers.
- **Routes (`server/routes/`):** Parse HTTP input, call domain validators + repository methods, and return the HTTP response.

## 5. STD-FRONTEND-ARCH - Modular Components & Typed API Client <!-- key: std-frontend-arch -->

Keep React 19 + TypeScript code modular and DRY:

- **Focused components:** Split UI into small, single-purpose components under `src/components/` rather than growing `src/App.tsx` into a monolith.
- **Centralized API client:** Route all HTTP requests through typed methods on `TaskApiClient` (`src/api/taskApi.ts`). Never call `fetch()` directly inside React components.

## 6. STD-FRONTEND-UX - Accessibility, Pending Guards & Test IDs <!-- key: std-frontend-ux -->

Keep every UI interaction accessible, resilient, and testable:

- **Labels & test IDs:** Every interactive element (buttons, inputs, selects, tabs) must include both an accessible label (`aria-label` or `<label>`) and a descriptive kebab-case `data-testid` attribute.
- **Pending & error feedback:** Disable mutating controls while requests are in flight to prevent double submissions, and surface failures via the dismissible `role="alert"` `ErrorBanner`.

## 7. STD-TESTING - Full-Stack Automated Tests <!-- key: std-testing -->

Every feature must pass `npm test` and `npm run build` with coverage at both layers:

1. **Backend API tests (`tests/*.api.test.ts`):** Test REST status codes (`200`/`201`/`204`/`400`/`404`), `Location` header on `POST`, and `{ data }` / `{ error }` envelopes against an isolated `:memory:` SQLite database.
2. **Frontend UI tests (`tests/*.ui.test.tsx`):** Test user-visible behavior with `@testing-library/react` using the required `data-testid` and `aria-label` attributes.
