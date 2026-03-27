# SESSION PROMPT — Session [N]: [LAYER NAME]

> Feed this to your AI coding agent at the start of each coding session.
> The agent must complete the orientation sequence before writing any code.

---

## ORIENTATION SEQUENCE — RUN THESE FIRST

Before writing a single line of code, complete these steps in order:

```bash
# 1. Confirm where you are
pwd
ls -la

# 2. Read the progress file — understand what has been built
cat vibebuild/PROGRESS.md

# 3. Read the non-negotiables — understand what cannot change
cat vibebuild/NON_NEGOTIABLES.md

# 4. Read this session's gate checklist — understand what must pass
cat vibebuild/gates/S[N]_GATE.md

# 5. Run the test suite — confirm clean baseline
npm test

# 6. Read the feature state — understand what's pending
cat vibebuild/FEATURE_STATE.json | grep '"layer": "[THIS_LAYER]"'

# 7. Check git log — understand recent work
git log --oneline -10
```

Do not proceed until all orientation steps complete successfully.
If the test suite fails at step 5, stop and fix it before building anything.

---

## THIS SESSION'S SCOPE

**Layer:** [LAYER NAME]
**Session number:** [N]
**Previous test count:** [COUNT FROM PREVIOUS SESSION]
**Required test count at end:** [PREVIOUS + EXPECTED NEW TESTS]

### What you will build:

[List specific components, not vague descriptions]

Example:
- `EscrowStateMachine` — 6 states, typed transitions only, no string state
- `FeeCalculator` — integer cents throughout, five fee components
- `IdempotencyService` — SHA-256 deterministic keys, conflict detection
- Payment chaos spec execution — 12 scenarios, all must pass

### What you will NOT build:

[Explicit exclusions prevent scope creep]

Example:
- Do not implement the delivery layer — that is Session [N+1]
- Do not swap MockPaymentService for Stripe — that is a production swap
- Do not modify the negotiation engine — it is complete and tested

---

## INCREMENTAL APPROACH — ONE COMPONENT AT A TIME

Build in this sequence:
1. Write the interface
2. Write the implementation
3. Write the tests
4. Run the tests — all must pass before moving to the next component
5. Commit

Do not move to the next component until the current one is fully tested.
Do not batch multiple components into a single untested block.

---

## CHAOS SPEC FOR THIS SESSION

Before implementing, read the chaos spec:

```bash
cat vibebuild/chaos/[LAYER]-chaos.md
```

The chaos scenarios in this spec are acceptance criteria.
Every scenario must pass before this session is complete.
Write the implementation with the chaos scenarios in mind — not after.

---

## END OF SESSION REQUIREMENTS

Before ending this session:

1. **Test count:** Must be >= [PREVIOUS COUNT + EXPECTED NEW]
2. **Chaos spec:** All scenarios for this layer must pass
3. **Feature state:** Update `FEATURE_STATE.json` — mark completed features as "passing"
4. **Progress file:** Add this session's entry to `PROGRESS.md`
5. **Next gate:** Create `vibebuild/gates/S[N+1]_GATE.md`
6. **Commit:** `feat([layer]): [description] — [count]/[count] tests — S[N+1] gate ready`

---

## WHAT CLEAN STATE LOOKS LIKE

A session ends in clean state when:
- All tests pass (not just new ones — all of them)
- No TypeScript errors
- No TODO comments left in production code
- Every new component has at least one test
- Git is committed with a descriptive message
- The next session's gate checklist exists

A session does NOT end in clean state when:
- Any test that previously passed now fails
- There are partially implemented components
- The feature state file has not been updated
- The progress file has not been updated
