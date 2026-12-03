# Engineering Playbook

## How to Use This Playbook <!-- key: how-to-use -->

- Rules are grouped into four sections: **1. API**, **2. Backend**, **3. Frontend**, and **4. Testing**.
- Every rule has an ID, such as `API-3`. Pipelines point to a whole section ("follow 2. Backend") or to one rule.
- Every rule has a **Check**. A change is done when every Check passes, or is marked n/a with a reason.

## 1. API <!-- key: api -->

### API-1 · Nouns in URLs, Not Verbs <!-- key: api-1 -->

**Rule:** Paths name resources: `/api/tasks`, `/api/tasks/:id`, `/api/tasks/:id/comments`. The HTTP method says what happens. Filters are query parameters, for example `DELETE /api/tasks?status=done`. Never put a verb in a path: no `/delete`, `/clear`, `/toggle`, or `/star`.

**Why:** Anyone can guess the API without reading the code.

**Check:** No route path in `server/controllers/` contains a verb.

### API-2 · Status Codes and Response Shape <!-- key: api-2 -->

**Rule:**

- `GET` and `PATCH` return `200`.
- `POST` returns `201` with a `Location` header.
- `DELETE` returns `204` with an empty body.
- Success bodies are `{ "data": … }`.
- Errors are `{ "error": { "code", "message" } }`: `400 VALIDATION_ERROR` or `404 NOT_FOUND`.

**Why:** Clients handle every endpoint the same way.

**Check:** API tests assert the status code and the body shape for every new endpoint.

### API-3 · Document Every API Change <!-- key: api-3 -->

**Rule:** When an endpoint, parameter, or field is added or changed, update `docs/API.md` in the same change. Give the method, path, parameters, body, and status codes.

**Why:** Docs that lag behind the code mislead the people who use the API.

**Check:** `git diff --stat` lists `docs/API.md` whenever files in `server/controllers/` changed.

## 2. Backend <!-- key: backend -->

### BE-1 · Controller → Service → Repository <!-- key: be-1 -->

**Rule:** Each layer has one job, and only calls the layer below it.

- **Controllers** (`server/controllers/`) handle HTTP only: read the request, call a service, send the response.
- **Services** (`server/services/`) hold validation and business rules. They signal problems by throwing `DomainValidationError` or `NotFoundError` (`server/domain/errors.ts`).
- **Repositories** (`server/repositories/`) hold all SQL.

**Why:** Business rules live in one place and can be tested without HTTP or SQL.

**Check:** No file in `server/controllers/` imports a repository or contains SQL. No SQL outside `server/repositories/` and `server/db/`.

### BE-2 · Never Hard-Delete User Data <!-- key: be-2 -->

**Rule:** Deleting sets a `deleted_at` timestamp. Reads and lists skip deleted rows. Never run `DELETE FROM` on user data.

**Why:** We must be able to audit and restore anything a user removes.

**Check:** No `DELETE FROM` in `server/`. A test shows that a deleted item no longer appears in the list.

## 3. Frontend <!-- key: frontend -->

### FE-1 · All HTTP Through the API Client <!-- key: fe-1 -->

**Rule:** Components call typed methods on `TaskApiClient` (`src/api/taskApi.ts`). Never call `fetch()` in a component.

**Why:** One place handles URLs, envelopes, and errors.

**Check:** No `fetch(` in `src/components/` or `src/App.tsx`.

### FE-2 · Confirm Destructive Actions <!-- key: fe-2 -->

**Rule:** Any delete or bulk change asks first, with the shared `ConfirmDialog` (`src/components/ConfirmDialog.tsx`). Pass `pending` while the request runs so it can't be sent twice.

**Why:** One mis-click should never lose work.

**Check:** Every delete handler opens `ConfirmDialog` before it calls the API.

### FE-3 · Label and Tag Every Control <!-- key: fe-3 -->

**Rule:** Every button, input, and select has an `aria-label` (or a `<label>`) and a kebab-case `data-testid`.

**Why:** Screen readers can use it, and tests can find it.

**Check:** Every control in new or changed components has both attributes.

## 4. Testing <!-- key: testing -->

### TEST-1 · One Test per Acceptance Criterion <!-- key: test-1 -->

**Rule:** Every acceptance criterion in the feature spec has at least one test, named with its ID, for example `it('AC-1.2: clearing completed tasks keeps open ones', …)`.

**Why:** Every criterion in the spec can be traced to a test.

**Check:** Every AC ID in the spec appears in a test name in `tests/`.

### TEST-2 · Test Both Layers <!-- key: test-2 -->

**Rule:** Put API behavior in `tests/*.api.test.ts` (Supertest, in-memory SQLite). Put UI behavior in `tests/*.ui.test.tsx` (React Testing Library, finding elements by `data-testid` or label).

**Why:** A passing API test doesn't prove the screen works, and the reverse is also true.

**Check:** `npm test` and `npm run build` both pass.
