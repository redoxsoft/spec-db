**Goal:** Create `<Feature Name> - Feature Spec` in SpecX under `<Product Name>/Feature Specs` using `Brownfield Feature Spec Template` and the confirmed answers from Step 1.

**Scope:** Create and populate the structured SpecX document only. Do not modify repository code or place runtime documents inside the imported `Brownfield Demo` folder.

**Instructions:**

1. **Locate the workspace and template in SpecX:**
   - Find the active workspace and locate `Brownfield Feature Spec Template` (`template_list` -> `template_read`).
2. **Create and populate `<Feature Name> - Feature Spec`:**
   - Check `document_list` (`title: "<Feature Name> - Feature Spec"`): if it already exists, update it in place; otherwise call `document_create` with `templateId`, `title: "<Feature Name> - Feature Spec"`, and `folderPath: ["<Product Name>", "Feature Specs"]` (for example, `["PulseBoard", "Feature Specs"]`).
   - Fill each section concisely in plain, scannable English:
     - **Feature Overview -> Goal & User Value:** 2–3 sentences describing the feature and user benefit.
     - **Feature Overview -> Existing App Touchpoints:** Bullet list of backend (`server/`) and frontend (`src/`) files this feature extends.
     - **Clarified Decisions -> Scope & Confirmed Choices:** Bullet list of the choices confirmed with the user.
     - **Requirements & Acceptance Criteria:** Create 2–3 `Requirement: <Name>` sections, each with short behavior notes and observable pass/fail bullet points.
3. **Report completion:** Share the exact SpecX document path (`<Product Name>/Feature Specs/<Feature Name> - Feature Spec`) and a 3-bullet overview of what was specified.
