# Brownfield Demo v2: Design Notes

The demo shows that templates and pipelines make AI output **consistent, reliable, and governed**. The audience should see, in under a minute each:

1. **The steps were followed:** the run shows every step and what it produced.
2. **The rules were followed:** one step records a pass/fail check per rule, with evidence, and the presenter confirms two of them live.

The presenter script is `specx-brownfield-demo/DEMO_GUIDE.md`. This note records why v2 looks the way it does.

---

## 1. What was wrong in v1

| Item | Problem |
| --- | --- |
| Template | An unfamiliar outline (`Feature Overview / Clarified Decisions / Requirements`). Every section was required. Only 2 levels. Nothing showed required vs. optional. |
| Create-spec pipeline | "Ask 2–3 focused questions" wasn't tied to the template, so the questions felt random and the pipeline added little. |
| Standards | Formal IDs (`STD-BACKEND-LAYER`) and dense paragraphs. The baseline already followed every rule, and the README labeled the code with the rule IDs, so following a rule proved nothing. No rule said how to check it. |
| Implement pipeline | The step text repeated the standards, so adherence couldn't be traced to the guideline. Proof was a free-text scorecard. |

## 2. Principles

1. **Familiar over clever:** a lightweight PRD with user stories and Given/When/Then acceptance criteria.
2. **The template drives the questions.** The agent asks only about gaps, and tags each question with the section it fills.
3. **Steps reference rules; they never restate them.** "Follow Playbook sections 1–3."
4. **Some rules can't be learned from the code** (API-3, BE-2, FE-2, TEST-1). When they're followed, the Playbook is the only possible source.
5. **Every rule has a Check**, and one step runs them all and records a check per rule.
6. **Short steps, one shape:** Goal / Read / Do / Done when / Record.
7. **Process tasks stay:** `docs/API.md` (rule API-3) and Release Notes in SpecX (the last step).

## 3. What was built

### Template: `Feature Spec` (`brownfield-feature-spec-template`)

```text
Overview                         R
├─ Summary                       R
├─ Problem                       R
└─ Out of Scope                  O
User Stories                     R
└─ Story: {name}                 R, 1–5
   ├─ Acceptance Criteria        R   AC-<story>.<n>, Given/When/Then
   ├─ UI Notes                   O
   └─ Edge Cases                 O
Open Questions                   R   "None" when decided; Build Feature stops otherwise
```

Spec DB has two rules that shaped this outline:

- Every top-level section must be required (`TOP_LEVEL_MUST_BE_FIXED`).
- An optional section can't contain a required one (`REQUIRED_UNDER_OPTIONAL`).

So the optional sections all sit at level 2 or deeper.

### Spec: `Engineering Playbook` (`brownfield-engineering-standards`)

There are 4 sections and 10 rules. Each rule is its own sub-section, so a pipeline can point to a whole section or to a single rule.

| Section | Rules | Learnable from the code? |
| --- | --- | --- |
| 1. API | API-1 Nouns in URLs · API-2 Status codes and response shape · API-3 Document every API change | API-1/2 yes · **API-3 no** |
| 2. Backend | BE-1 Controller → Service → Repository · BE-2 Never hard-delete | BE-1 yes · **BE-2 no** |
| 3. Frontend | FE-1 All HTTP through the API client · FE-2 Confirm destructive actions · FE-3 Label and tag every control | FE-1/3 yes · **FE-2 no** (`ConfirmDialog` exists but isn't used yet) |
| 4. Testing | TEST-1 One test per AC, named with its ID · TEST-2 Test both layers | **TEST-1 no** · TEST-2 yes |

**Was adding architecture practices too much?** No. They fit as sub-sections and add no complexity to the core demo:

- The core demo (prompt A) proves the "learned from the Playbook only" rules.
- The architecture rules (BE-1, API-2) show **consistency** with the existing design.
- Prompt B (comments) gives an optional architecture tour when there's extra time.

### Pipelines

| Pipeline | Steps |
| --- | --- |
| **Write Feature Spec** (`brownfield-create-feature-spec`) | Map the Gaps → Ask About the Gaps → Write and Check the Spec |
| **Build Feature** (`brownfield-implement-feature`) | Plan (gate on Open Questions) → Write Failing Tests → Build → Check Against the Playbook → Update Release Notes |

### Sample app (`specx-brownfield-demo`)

- The backend is now **Controller → Service → Repository**:
  - `server/controllers/taskController.ts`
  - `server/services/TaskService.ts`
  - `server/repositories/TaskRepository.ts`
  - `server/domain/errors.ts` (`DomainValidationError` → 400, `NotFoundError` → 404)
- Added an unused `src/components/ConfirmDialog.tsx` for rule FE-2.
- Removed the `STD-*` labels from `README.md` and `docs/API.md`.
- Rewrote `DEMO_GUIDE.md`. `spec-db/docs/brownfield-demo-guide.md` is now a pointer to it.

### Template: `Release Notes` (`brownfield-release-notes-template`)

```text
Releases                         R
└─ Release {version}: {feature}  R, repeatable, newest first
   ├─ What Shipped               R
   ├─ API Changes                O
   └─ Checks                     R   Playbook result, test count, build
```

The release-notes step now only says "create from the template and follow its guidance". The format lives in one place.

## 4. Rehearsal 1 (2026-12-03) and what changed

A Sonnet sub-agent ran both pipelines end to end in the Demo v2 workspace. Write Feature Spec took about 1.5 min and Build Feature about 3.3 min, with no SpecX tool errors. The result: 26/26 tests, 10/10 rules. Step 4 caught a missed `docs/API.md` update (API-3) and fixed it.

| Finding | Fix (kept small) |
| --- | --- |
| The spec said deletes are "permanent" and called soft-delete out of scope, which contradicts BE-2. Build asked the user. | Template guidance: describe only what users see and do; the Playbook decides how it's built. The Plan step now says: spec decides what users see, Playbook decides how; ask only if users would notice. |
| Release notes came out as one flat bullet list. | New Release Notes template; the step shrank to two lines. |
| "At most 5 questions" clashed with yes/no asks for each optional section. | One closing yes/no line for optional sections, outside the 5. |
| TEST-1's Check relied on `npm test` output listing test names, which it doesn't by default. | The Check now looks for the AC ID in a test name in `tests/`. |
| Acceptance criteria were numbered twice ("1. AC-1.1"). | AC guidance says to use a bullet list. |
| Build Feature's Plan saved run-context keys nothing read. | Removed. |
| Checks were recorded as prose. `task_run_record` takes only Markdown text or a file; it has no structured checks. | Checks are recorded as a Markdown checklist (`- [x]` passed, `- [ ]` failed, with evidence). The run view renders these as ✓ and ✗ (spec-edit-fe, alongside GFM tables). |

## 5. Verified in the platform code

- **Imported templates are strict.** Spec DB import gives the root, and every section that has children, `strict` (`spec-edit-be/src/templates/outline.ts`). Leaf sections are freeform.
- **Structure is enforced.** SpecX refuses:
  - a parent created without its required children;
  - deleting a required section below its minimum;
  - a section that isn't in the template under a strict parent.

  The error is `TEMPLATE_OUTLINE_CARDINALITY_BELOW_MIN`, in `spec-edit-be/src/templates/spec-template.ts`.
- **Some gaps aren't enforced.** A missing top-level required section is *reported*, not rejected, and empty content is allowed. The Step 3 ready checks cover this. Say it honestly in the demo: "the platform enforces structure; the pipeline enforces completeness."

## 6. Still to check in a rehearsal

1. **Deleting a required section in the editor UI shows a clear error.** The backend refuses it; the UI message hasn't been seen yet.
2. **"Add a Technical Design section" is refused at the top level.** Leaf sections are freeform, so the agent could put it *under* a leaf instead. If it does, skip that add-on.
3. **Per-rule checks are easy to read in the run view.**
4. **Run time:** rehearsal 1 measured about 3.3 min of agent time for Build Feature. Check it again with the presenter's own agent and model.
5. **`npm run reset:demo` resets to `origin/main`.** Push the new baseline before the first rehearsal, or the reset brings back v1.
