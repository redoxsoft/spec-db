**Goal:** Understand the existing application and ask 2–3 short, helpful questions so we can write a clear Feature Spec.

**Scope:** Read the current codebase briefly and gather the user's product choices. Do not edit source code or create the SpecX document yet.

**Instructions:**

1. **Inspect the existing codebase:** Briefly review `server/` and `src/` to understand the current data model, API endpoints, and UI components.
2. **Ask 2–3 focused clarifying questions:** Based on the user's feature request and the existing app, ask 2–3 concise product questions in a single turn (for example: allowed values/defaults, UI behavior or filtering, and scope boundaries). Include a sensible recommended option for each question so the user can reply quickly.
3. **Lock the decisions:** Once the user replies, summarize in 4–5 bullet points:
   - **Feature Name** (used to title `<Feature Name> - Feature Spec`)
   - **Existing App Touchpoints** (`server/` and `src/` files affected)
   - **Confirmed Product Choices**
   - **Key Capabilities to Specify**

Save this summary to the run context and proceed to the next step.
