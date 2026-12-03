**Goal:** Know exactly what to build, and which Playbook rules apply, before touching code.

**Read:**
- The feature spec in SpecX: `<Feature Name> - Feature Spec`.
- The `Engineering Playbook` spec in SpecX: all four sections.
- The code the feature touches, and `docs/API.md`.

**Do:**
1. **Gate:** if the spec's Open Questions isn't "None", stop and tell the user what's still open. Don't build a spec that isn't ready.
2. For each acceptance criterion, decide the change in each layer it touches: controller, service, repository, UI.
3. List the Playbook rules that apply to this change, by ID.
4. If the spec and the Playbook disagree, the spec decides what users see and the Playbook decides how it's built. Ask the user only if users would notice the difference.

**Don't:** edit any code yet.

**Done when:** every acceptance criterion is mapped to a change.

**Record:** a plan table: `AC | Change | Files | Rules`.
