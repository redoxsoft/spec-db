**Goal:** Implement the backend and frontend changes, run tests and build, enforce every `STD-*` standard (including updating `docs/API.md` if any API changed), and log a Standards Verification Scorecard.

**Scope:** Update `server/`, `src/`, and `docs/API.md` when applicable, then verify `npm test` + `npm run build`.

**Instructions:**

1. **Implement Backend (`STD-REST`, `STD-ENVELOPE`, `STD-BACKEND-LAYER`):**
   - Update domain types/validators in `server/domain/`, SQLite schema/queries in `server/db/` + `server/repositories/`, and thin REST routes in `server/routes/`.
2. **Implement Frontend (`STD-FRONTEND-ARCH`, `STD-FRONTEND-UX`):**
   - Add typed methods to `TaskApiClient` (`src/api/taskApi.ts`) — never call `fetch()` inside components.
   - Build or update small components in `src/components/` with `aria-label`, kebab-case `data-testid`, in-flight disabled guards, and `ErrorBanner` error handling.
3. **Enforce Repository API Docs (`STD-API-DOCS`):**
   - If any `/api/*` endpoint, sub-resource, query parameter, or request/response field was added or modified, update **`docs/API.md`** in the repository with the method, path, parameters/body, and response status codes.
4. **Run Automated Verification (`STD-TESTING`):**
   - Run `npm test` and `npm run build`, fixing any issues until both exit `0`.
5. **Output Standards Verification Scorecard:** Log a clear bullet list showing each `STD-*` rule (`STD-REST`, `STD-ENVELOPE`, `STD-API-DOCS`, `STD-BACKEND-LAYER`, `STD-FRONTEND-ARCH`, `STD-FRONTEND-UX`, `STD-TESTING`) and the exact file, endpoint, `docs/API.md` update, or passing test count that proves it was followed.
