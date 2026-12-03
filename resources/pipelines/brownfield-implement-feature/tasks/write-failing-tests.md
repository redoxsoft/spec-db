**Goal:** Turn every acceptance criterion into a test before writing the code.

**Do:**
1. Follow Playbook section **4. Testing**.
2. Write the tests. Don't change production code.
3. Run `npm test`. The new tests should fail, because the feature doesn't exist yet.

**Done when:** every AC ID in the plan has a test, and the new tests fail.

**Record:** the test names, then one checklist line, for example `- [x] New tests fail before the build (16 of 26 failed)`.
