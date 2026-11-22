**Goal:** Read the approved Feature Spec and `Team Engineering Standards` from SpecX, inspect the repository, and log a clear implementation & standards plan.

**Scope:** Read SpecX documents and inspect the local repository (`README.md`, `docs/API.md`, `server/`, `src/`, `tests/`). Do not edit code or tests yet.

**Instructions:**

1. **Read the Feature Spec in SpecX:** Open `<Feature Name> - Feature Spec` (`document_list` -> `document_read`) and note every requirement and acceptance criterion. Also identify `<Product Name>` from the repository (for example, `PulseBoard`).
2. **Read `Team Engineering Standards` in SpecX:** Load `Team Engineering Standards` and review `docs/API.md` in the repository so you know the current documented REST contract.
3. **Log the Implementation & Standards Plan:** Output a concise plan mapping each standard ID to your concrete design choices so it is clearly visible in the run log:
   - **`STD-REST`:** Exact noun-only REST resource path(s), HTTP verb(s), query params, and status codes (`200` / `201` + `Location` / `204 No Content` — never verb URLs).
   - **`STD-ENVELOPE`:** `{ data }` / `{ error: { code, message } }` handling.
   - **`STD-API-DOCS`:** Whether `docs/API.md` in the repository must be updated in Step 3 (and which endpoint section(s)).
   - **`STD-BACKEND-LAYER`:** Domain validators (`server/domain/`) and SQLite repository methods (`server/repositories/`).
   - **`STD-FRONTEND-ARCH` & `STD-FRONTEND-UX`:** `TaskApiClient` methods, focused components in `src/components/`, `aria-label` + `data-testid` names, pending guards, and `ErrorBanner` handling.
   - **`STD-TESTING`:** Planned backend (`tests/*.api.test.ts`) and frontend (`tests/*.ui.test.tsx`) test cases.
