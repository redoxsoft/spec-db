**Goal:** Prove that every Playbook rule was followed.

**Do:**
1. Go through every rule in the Playbook, in order, and run its **Check** against this change.
2. Fix anything that fails, then check it again.
3. Run `npm test` and `npm run build`.

**Done when:** every rule passes or is marked n/a with a reason, and the tests and the build pass.

**Record:** a checklist, one line per rule, then one for `npm test` (with the test count) and one for `npm run build`. Use `- [x]` for passed or n/a, `- [ ]` for failed, and end each line with its evidence. For example:
- `- [x] API-3 · Document Every API Change: docs/API.md documents both new endpoints`
- `- [x] BE-2 · Never Hard-Delete User Data: n/a, nothing is deleted`
