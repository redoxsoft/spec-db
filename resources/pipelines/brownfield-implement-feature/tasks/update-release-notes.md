**Goal:** Create or update `<Product Name> Release Notes` in SpecX under `<Product Name>/Release Notes` summarizing what shipped, which `STD-*` standards were verified, and test results.

**Scope:** Create or update `<Product Name> Release Notes` in SpecX only. Do not modify repository code or write inside the imported `Brownfield Demo` folder.

**Instructions:**

1. **Find or create `<Product Name> Release Notes` in SpecX:**
   - Use `<Product Name>` from the repository (for example, `PulseBoard` -> document title `PulseBoard Release Notes`).
   - Search `document_list` (`title: "<Product Name> Release Notes"`):
     - **If not found (first release run):** Locate the `Unstructured` template via `template_list` (`documentMode: "unstructured"`), then call `document_create` with `title: "<Product Name> Release Notes"` and `folderPath: ["<Product Name>", "Release Notes"]` (for example, `["PulseBoard", "Release Notes"]`). Use `v1.1.0` as the release version (building on the `v1.0.0` baseline repo).
     - **If found (subsequent runs):** Read it via `document_read` and increment the minor version from the latest release heading (for example, `v1.1.0` -> `v1.2.0`).
2. **Add the new release section:**
   - Call `document_update` (`create_section` with `templateOutlineKey: null`, positioned at the top of the document, plus `create_block` items) to add `v1.x.0 - <Feature Name>` containing:
     - **What Shipped:** Concise summary of user-visible UI capabilities and RESTful API changes.
     - **Standards Verified:** Concise proof for each `STD-*` rule (`STD-REST`, `STD-ENVELOPE`, `STD-API-DOCS` including `docs/API.md` sync, `STD-BACKEND-LAYER`, `STD-FRONTEND-ARCH`, `STD-FRONTEND-UX`, `STD-TESTING`).
     - **Verification:** Exact passing test counts from `npm test` and clean `npm run build` status.
3. **Final Handoff:** Report a short 5-line completion summary naming the shipped feature, REST endpoints added/updated, `docs/API.md` sync, passing test count, and the SpecX release document path (`<Product Name>/Release Notes/<Product Name> Release Notes`).
