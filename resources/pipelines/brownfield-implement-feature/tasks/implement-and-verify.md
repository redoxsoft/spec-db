**Goal:** Implement the backend and frontend changes, run tests and build, enforce every `STD-*` standard (including updating `API Reference` in SpecX if any API changed), and log a Standards Verification Scorecard.

**Scope:** Update `server/` and `src/`, verify `npm test` + `npm run build`, and sync `API Reference` in SpecX when applicable.

**Instructions:**

1. **Implement Backend (`STD-REST`, `STD-ENVELOPE`, `STD-BACKEND-LAYER`):**
   - Update domain types/validators in `server/domain/`, SQLite schema/queries in `server/db/` + `server/repositories/`, and thin REST routes in `server/routes/`.
2. **Implement Frontend (`STD-FRONTEND-ARCH`, `STD-FRONTEND-UX`):**
   - Add typed methods to `TaskApiClient` (`src/api/taskApi.ts`) — never call `fetch()` inside components.
   - Build or update small components in `src/components/` with `aria-label`, kebab-case `data-testid`, in-flight disabled guards, and `ErrorBanner` error handling.
3. **Run Automated Verification (`STD-TESTING`):**
   - Run `npm test` and `npm run build`, fixing any issues until both exit `0`.
4. **Enforce Living API Docs (`STD-API-DOCS`):**
   - If any `/api/*` endpoint, sub-resource, query parameter, or request/response field was added or modified, read **`API Reference`** in SpecX (`document_list` -> `document_read`) and update it via `document_update` with the new/updated REST contract.
5. **Output Standards Verification Scorecard:** Log a clear bullet list showing each `STD-*` rule (`STD-REST`, `STD-ENVELOPE`, `STD-API-DOCS`, `STD-BACKEND-LAYER`, `STD-FRONTEND-ARCH`, `STD-FRONTEND-UX`, `STD-TESTING`) and the exact file, endpoint, test count, or SpecX section that proves it was followed.
