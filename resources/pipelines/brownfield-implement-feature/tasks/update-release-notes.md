**Goal:** Tell the team what shipped, in SpecX.

**Do:**
1. Find `<Product Name> Release Notes` in SpecX, in the folder `<Product Name>/Release Notes`. If it doesn't exist, create it with no template. The first release is `v1.1.0`. After that, raise the minor version: `v1.1.0` → `v1.2.0`.
2. Add a section at the top titled `v1.x.0 · <Feature Name>` with:
   - **What shipped:** 2–3 bullets a user would understand.
   - **API changes:** each new or changed endpoint, as written in `docs/API.md`.
   - **Playbook:** the rules checked, for example "10 rules: 8 passed, 2 n/a".
   - **Tests:** the `npm test` count and the build status.
   - **Spec:** the feature spec's title.

**Done when:** the release section is in SpecX.

**Record:** the release notes path and version. Then give the user a 4-line summary: feature, endpoints, Playbook result, test count.
