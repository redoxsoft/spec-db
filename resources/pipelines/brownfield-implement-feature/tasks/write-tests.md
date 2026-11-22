**Goal:** Write automated REST API and React UI tests covering the Feature Spec and `Team Engineering Standards`.

**Scope:** Add or update test files under `tests/`. Do not implement production code yet.

**Instructions:**

1. **Write Backend REST API Tests (`tests/*.api.test.ts`):**
   - Test against an isolated `:memory:` SQLite database (`openDatabase(':memory:')`).
   - Assert RESTful status codes (`200`, `201` + `Location` header, or `204` empty body) and `{ data }` envelopes (`STD-REST`, `STD-ENVELOPE`).
   - Include at least one invalid-input or missing-resource test asserting `400` / `404` with `{ error: { code, message } }`.
2. **Write Frontend UI Tests (`tests/*.ui.test.tsx`):**
   - Render with `@testing-library/react` and verify the new UI interactions using the planned `data-testid` and `aria-label` attributes (`STD-FRONTEND-UX`, `STD-TESTING`).
3. **Log Summary:** Record the test files and test cases added for Step 3.
