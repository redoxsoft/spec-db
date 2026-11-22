# SpecX + WorkX Brownfield Development Demo Guide

This guide covers the **5–7 minute live demo** showing predictable brownfield feature delivery using **SpecX**, **WorkX**, and **Spec DB** on **PulseBoard by Acme Cloud** ([redoxsoft/specx-brownfield-demo](https://github.com/redoxsoft/specx-brownfield-demo)).

## Companion Demo Repository

- **GitHub:** [https://github.com/redoxsoft/specx-brownfield-demo](https://github.com/redoxsoft/specx-brownfield-demo)
- **Stack:** Node.js 24 + Express 5 + built-in SQLite (`node:sqlite`) backend, React 19 + TypeScript + Tailwind CSS v4 frontend, living REST docs in `docs/API.md`, and Vitest + Supertest + React Testing Library tests.

## Catalog Resources (`brownfield-demo` collection — 4 reusable items)

| Kind | Slug | Title | Purpose |
|------|------|-------|---------|
| `template` | `brownfield-feature-spec-template` | Brownfield Feature Spec Template | Clean 3-part outline (`Feature Overview`, `Clarified Decisions`, `Requirements & Acceptance Criteria`) |
| `spec` | `brownfield-engineering-standards` | Team Engineering Standards | 7 concrete standards (`STD-REST`, `STD-ENVELOPE`, `STD-API-DOCS` -> `docs/API.md`, `STD-BACKEND-LAYER`, `STD-FRONTEND-ARCH`, `STD-FRONTEND-UX`, `STD-TESTING`) |
| `pipeline` | `brownfield-create-feature-spec` | Create Feature Spec | 2 steps: inspect repo + ask 2–3 questions -> create Feature Spec under `<Product Name>/Feature Specs` |
| `pipeline` | `brownfield-implement-feature` | Implement Feature & Update Release | 4 steps: read spec & standards -> write tests -> implement & enforce standards (`docs/API.md`) -> create/update `<Product Name> Release Notes` in SpecX |

---

## Workspace Folder Convention (Clean Separation)

Imported catalog resources stay untouched inside `Brownfield Demo/`, while all project-specific specs and release notes are created dynamically under a top-level `<Product Name>/` folder (`PulseBoard/`):

```text
SpecX Workspace Root/
├── Brownfield Demo/                        # Imported reusable pack (never mutated at runtime)
│   ├── Brownfield Feature Spec Template
│   └── Team Engineering Standards
└── PulseBoard/                             # Created automatically on the fly!
    ├── Feature Specs/
    │   └── <Feature Name> - Feature Spec
    └── Release Notes/
        └── PulseBoard Release Notes
```

*(Why this is great for demos: resetting SpecX between takes is a single click — just delete the top-level `PulseBoard/` folder!)*

---

## 1. One-Time Setup

### A. Clone & Start the PulseBoard Demo Repo

```bash
git clone https://github.com/redoxsoft/specx-brownfield-demo.git
cd specx-brownfield-demo
npm install
npm test
npm run dev
```

- **Dashboard UI:** `http://localhost:5188`
- **REST API (Express 5 + SQLite):** `http://localhost:3188/api/tasks`
- **Baseline Repo API Docs:** `docs/API.md`

### B. Import the `Brownfield Demo` Collection into Your Workspace

1. **In SpecX (`Explore -> Brownfield Demo`):** Click **Import All (2)** to import:
   - `Brownfield Feature Spec Template` *(Template)*
   - `Team Engineering Standards` *(Spec — rules `STD-REST` through `STD-TESTING`)*
2. **In WorkX (`Explore -> Brownfield Demo`):** Click **Import All (2)** to import:
   - `Create Feature Spec` *(2-step pipeline)*
   - `Implement Feature & Update Release` *(4-step pipeline)*
3. Open your coding agent in `specx-brownfield-demo` connected to Redoxsoft MCP (`Settings -> Agent Connections`) and Slack MCP.

---

## 2. Ready-to-Use One-Line Demo Prompts

Pick **any one** of these one-line feature requests during Act 1. Each naturally triggers a **RESTful API addition/change** so `STD-REST` and `STD-API-DOCS` (`docs/API.md` auto-update) shine without mentioning REST or docs in your prompt:

1. **Delete & Clear Completed Tasks *(fastest demo)*:**
   ```text
   Run my feature idea through Create Feature Spec:
   Let users delete individual tasks and clear all completed tasks in one click.
   ```
   *(Triggers `DELETE /api/tasks/:id` & `DELETE /api/tasks?status=done` -> `204 No Content` instead of RPC verb URLs, and automatically documents both in `docs/API.md`.)*

2. **Task Comments Thread *(sub-resource REST demo)*:**
   ```text
   Run my feature idea through Create Feature Spec:
   Allow team members to post comments on a task and view its comment thread on the card.
   ```
   *(Models `GET /api/tasks/:id/comments` -> `200` and `POST /api/tasks/:id/comments` -> `201` + `Location` header, and documents both in `docs/API.md`.)*

3. **Star / Pin Important Tasks *(partial-update REST demo)*:**
   ```text
   Run my feature idea through Create Feature Spec:
   Let users star important tasks so pinned tasks stay at the top of the board.
   ```
   *(Extends `PATCH /api/tasks/:id` with `{ "starred": boolean }` + ordering on `GET /api/tasks`, and updates `docs/API.md`.)*

---

## 3. Live Demo Walkthrough (5–6 Minutes)

1. **Opening (45s):**
   - Tour **PulseBoard** at `http://localhost:5188` and briefly show `docs/API.md` in the repo (only the baseline endpoints).
   - In **SpecX**, open `Team Engineering Standards` inside `Brownfield Demo/` and point out `STD-REST` (noun URLs, `201`/`204`), `STD-API-DOCS` (*"Always update `docs/API.md` when any API changes"*), and `STD-FRONTEND-ARCH` / `STD-FRONTEND-UX`.
2. **Act 1 — Guided Feature Spec Creation (1.5m):**
   - Run one of the one-line prompts above with `Create Feature Spec`, answer the 2–3 clarifying questions, and show the newly created **`PulseBoard/Feature Specs/<Feature Name> - Feature Spec`** in SpecX.
3. **Act 2 — Standards-Driven Implementation (2.5m):**
   - Run `Implement Feature & Update Release for "<Feature Name> - Feature Spec"`, then highlight:
     - **WorkX Run Logs:** Step 1's **Standards Plan** and Step 3's **Standards Verification Scorecard**.
     - **Live App (`http://localhost:5188`):** Show the feature working live against SQLite.
     - **Repo Diff (`docs/API.md` + routes + components):** *"Notice our one-line prompt never mentioned API docs, yet `docs/API.md` was updated alongside the REST route because `STD-API-DOCS` in SpecX required it!"*
     - **SpecX Release Hub:** Open **`PulseBoard/Release Notes/PulseBoard Release Notes`** (created automatically on Run 1, prepended on Run 2!) showing `v1.1.0 - <Feature Name>` and the `STD-*` verification summary.
4. **Act 3 — Live Pipeline Customization (1m):**
   - Edit `Implement Feature & Update Release` in WorkX and append Step 5 (`Send Implementation Summary on Slack`):

```markdown
**Goal:** Post a concise implementation summary to Slack once release notes are updated.

**Instructions:**
Send a short message to `#engineering-releases` on Slack including:
- **Feature Shipped:** Title of the Feature Spec implemented
- **REST & UI Highlights:** Endpoints (`docs/API.md`) and dashboard components added or updated
- **Verification:** Passing `npm test` count and confirmation that `PulseBoard Release Notes` in SpecX was updated
```

---

## 4. Resetting Between Demo Runs (15 seconds)

1. **Reset the Git Repo & SQLite DB:**
   ```bash
   cd specx-brownfield-demo
   npm run reset:demo
   # (runs: git reset --hard origin/main && git clean -fd && rm -f data/*.db*)
   ```
   *(Resets code, `docs/API.md`, and wipes/re-seeds SQLite in one command.)*
2. **Reset SpecX:** Delete the top-level **`PulseBoard`** folder in SpecX (`Brownfield Demo/` remains untouched).
3. **Reset WorkX:** Remove Step 5 (`Send Implementation Summary on Slack`) from `Implement Feature & Update Release`.
