**Goal:** Prove that every Playbook rule was followed.

**Do:**
1. Go through every rule in the Playbook, in order, and run its **Check** against this change.
2. Fix anything that fails, then check it again.
3. Run `npm test` and `npm run build`.

**Done when:** every rule passes or is marked n/a with a reason, and the tests and the build pass.

**Record:**
- One check per rule, named with its ID and title (for example `API-3 · Document Every API Change`), with the evidence: a file and line, or command output.
- A check for `npm test` (with the test count) and one for `npm run build`.
