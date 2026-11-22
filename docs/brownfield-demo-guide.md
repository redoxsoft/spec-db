# SpecX + WorkX Brownfield Development Demo Guide

This guide covers the **5–7 minute live demo** showing predictable brownfield feature delivery using **SpecX**, **WorkX**, and **Spec DB** on **PulseBoard by Acme Cloud** (`/home/dhaundiyal/src/specx-brownfield-demo`).

## Catalog Resources (`brownfield-demo` collection)

| Kind | Slug | Title | Purpose |
|------|------|-------|---------|
| `template` | `brownfield-feature-spec-template` | Brownfield Feature Spec Template | Clean 3-part outline (`Feature Overview`, `Clarified Decisions`, `Requirements & Acceptance Criteria`) |
| `spec` | `brownfield-engineering-standards` | Team Engineering Standards | 7 concrete standards (`STD-REST`, `STD-ENVELOPE`, `STD-API-DOCS`, `STD-BACKEND-LAYER`, `STD-FRONTEND-ARCH`, `STD-FRONTEND-UX`, `STD-TESTING`) |
| `spec` | `brownfield-api-reference` | API Reference | Living REST API doc for `/api/health` and `/api/tasks` — automatically updated via `STD-API-DOCS` |
| `spec` | `brownfield-release-notes` | Product Release Notes | Living release log seeded at `v1.0.0`, updated to `v1.1.0` with `STD-*` scorecard |
| `pipeline` | `brownfield-create-feature-spec` | Create Feature Spec | 2 steps: inspect repo + ask 2–3 questions -> create Feature Spec in SpecX |
| `pipeline` | `brownfield-implement-feature` | Implement Feature & Update Release | 4 steps: read spec & standards -> write tests -> implement & enforce standards -> update release notes |

---

## 1. Local Demo Repo Setup

```bash
cd /home/dhaundiyal/src/specx-brownfield-demo
npm install
npm test
npm run dev
```

- **Dashboard UI:** `http://localhost:5188`
- **REST API (Express 5 + SQLite):** `http://localhost:3188/api/tasks`

---

## 2. One-Line Demo Prompts

1. `"Let users delete individual tasks and clear all completed tasks in one click."` *(triggers `DELETE /api/tasks/:id` & `DELETE /api/tasks?status=done` -> `204 No Content` + updates `API Reference`)*
2. `"Allow team members to post comments on a task and view its comment thread on the card."` *(triggers `GET` & `POST /api/tasks/:id/comments` + updates `API Reference`)*
3. `"Let users star important tasks so pinned tasks stay at the top of the board."` *(extends `PATCH /api/tasks/:id` with `{ starred }` + updates `API Reference`)*

---

## 3. Live Slack Step (Act 3 Customization)

Append Step 5 (`Send Implementation Summary on Slack`) to `Implement Feature & Update Release`:

```markdown
**Goal:** Post a concise implementation summary to Slack once release notes are updated.

**Instructions:**
Send a short message to `#engineering-releases` on Slack including:
- **Feature Shipped:** Title of the Feature Spec implemented
- **REST & UI Highlights:** Endpoints and dashboard components added or updated
- **Verification:** Passing `npm test` count and confirmation that `API Reference` and `Product Release Notes` in SpecX are up to date
```

---

## 4. Resetting Between Demo Runs

```bash
cd /home/dhaundiyal/src/specx-brownfield-demo
npm run reset:demo
# (runs: git reset --hard v1.0.0 && git clean -fd && rm -f data/*.db*)
```

Then in SpecX/WorkX:
1. Delete `<Feature Name> - Feature Spec`.
2. Restore `API Reference` and `Product Release Notes` to their `v1.0.0 Baseline` saved versions.
3. Remove Step 5 from `Implement Feature & Update Release`.
