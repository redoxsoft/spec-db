# Product Release Notes

## Release Log Format <!-- key: release-log-format -->

Whenever a feature ships, add a new top-level release section (for example, `v1.1.0 - <Feature Name>`) summarizing:

- **What Shipped:** User-visible dashboard capabilities and REST API changes.
- **Standards Verified:** Explicit checklist of `STD-*` rules (`STD-REST`, `STD-ENVELOPE`, `STD-API-DOCS`, `STD-BACKEND-LAYER`, `STD-FRONTEND-ARCH`, `STD-FRONTEND-UX`, `STD-TESTING`) with concrete proof.
- **Verification:** Automated test counts (`npm test`) and build check (`npm run build`).

## v1.0.0 - Initial PulseBoard Dashboard <!-- key: v1-0-0 -->

Baseline release of the Acme Cloud PulseBoard engineering dashboard.

- **What Shipped:** SQLite-backed REST API (`GET /api/health`, `GET /api/tasks`, `GET /api/tasks/:id`, `POST /api/tasks`, `PATCH /api/tasks/:id`) and branded React 19 dashboard (header search, KPI summary cards, task composer, status/category filters, task list, category & workload sidebar widgets, and live API status footer).
- **Standards Verified:** `STD-REST` (noun URLs, `201` + `Location`), `STD-ENVELOPE` (`{ data }` / `{ error }`), `STD-API-DOCS` (`API Reference` baseline published), `STD-BACKEND-LAYER` (`TaskRepository` on `node:sqlite`), `STD-FRONTEND-ARCH` (`TaskApiClient` + modular components), `STD-FRONTEND-UX` (`aria-label`, `data-testid`, `ErrorBanner`), and `STD-TESTING`.
- **Verification:** `npm test` passing (6 API tests, 3 UI tests) and `npm run build` clean.
