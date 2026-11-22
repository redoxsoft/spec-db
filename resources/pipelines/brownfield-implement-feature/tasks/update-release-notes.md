**Goal:** Prepend a new release entry to `Product Release Notes` in SpecX summarizing what shipped, which `STD-*` standards were verified, and test results.

**Scope:** Update `Product Release Notes` in SpecX only. Do not modify repository code.

**Instructions:**

1. **Read `Product Release Notes` in SpecX:**
   - Locate `Product Release Notes` (`document_list` -> `document_read`) and check its current `version` and latest release heading (for example, `v1.0.0` -> bump minor version to `v1.1.0`).
2. **Add the new release section:**
   - Use `document_update` (`create_section` with `templateOutlineKey: null`, positioned above the previous release section, plus `create_block` items) to add `v1.1.0 - <Feature Name>` containing:
     - **What Shipped:** Concise summary of user-visible UI capabilities and RESTful API changes.
     - **Standards Verified:** Concise proof for each `STD-*` rule (`STD-REST`, `STD-ENVELOPE`, `STD-API-DOCS` including `API Reference` sync, `STD-BACKEND-LAYER`, `STD-FRONTEND-ARCH`, `STD-FRONTEND-UX`, `STD-TESTING`).
     - **Verification:** Exact passing test counts from `npm test` and clean `npm run build` status.
3. **Final Handoff:** Report a short 5-line completion summary naming the shipped feature, REST endpoints added/updated, passing test count, and the SpecX documents updated (`API Reference` and `Product Release Notes`).
