# INITIALIZER PROMPT — Session 1

> Feed this to your AI coding agent as the first session.
> The initializer does NOT build features.
> It builds the environment that every subsequent session runs in.

---

## YOUR ROLE IN THIS SESSION

You are the initializer. Your job in this session is not to build the product.
Your job is to build the scaffolding that makes the product buildable across
many sessions without losing progress, breaking prior work, or drifting from
the architectural intent.

By the end of this session, the next coding agent must be able to:
1. Understand the complete project state from a cold start
2. Know exactly what has been built and what has not
3. Know the non-negotiable architectural rules
4. Run the test suite and see all tests pass
5. Pick the next feature to implement without guessing

---

## WHAT YOU WILL BUILD IN THIS SESSION

### 1. Project scaffold
- Initialize the repository with the chosen tech stack
- Create the directory structure
- Set up the build system, linter, and formatter
- Configure the test runner

### 2. Non-negotiables file
Create `vibebuild/NON_NEGOTIABLES.md` — the architectural constants that
no session can override. Include:
- Dependency rules (what can call what)
- Interface-first rules (no direct infrastructure calls from domain)
- Test requirements (minimum passing threshold before any session ends)
- Private data rules (what can never appear in API responses)
- Any domain-specific invariants

### 3. Feature state file
Create `vibebuild/FEATURE_STATE.json` — a structured list of every feature
the system needs. Format:

```json
{
  "version": "1.0.0",
  "last_updated": "SESSION_1",
  "features": [
    {
      "id": "F-001",
      "layer": "foundation",
      "description": "Project builds with zero errors",
      "acceptance_criteria": ["npm run build exits 0", "npm test exits 0"],
      "status": "pending",
      "session_completed": null
    }
  ]
}
```

Mark everything as "pending" except what this session completes.
Change "status" to "passing" only when verified.

### 4. Progress file
Create `vibebuild/PROGRESS.md` — running log of what each session did.
Initialize it with Session 1 entry when you complete this session.

### 5. init.sh
Create `init.sh` — a script that sets up the development environment
from scratch. Must:
- Install dependencies
- Run the test suite
- Confirm the environment is working

### 6. Session gate for Session 2
Create `vibebuild/gates/S2_GATE.md` — the explicit criteria that must
pass before Session 2 begins. Every item must be verifiable.

---

## CONSTRAINTS FOR THIS SESSION

- Do NOT implement any business logic features
- Do NOT build ahead — only what is listed above
- Every file you create must be documented well enough for a cold-start agent
- Commit at the end of this session with message: `chore: initializer complete`

---

## END OF SESSION CHECKLIST

Before ending this session, verify:

- [ ] Repository builds with zero errors
- [ ] Test runner is configured and `npm test` works
- [ ] `vibebuild/NON_NEGOTIABLES.md` exists and is complete
- [ ] `vibebuild/FEATURE_STATE.json` exists with all features listed as pending
- [ ] `vibebuild/PROGRESS.md` exists with Session 1 entry
- [ ] `init.sh` runs successfully from a clean environment
- [ ] `vibebuild/gates/S2_GATE.md` exists with explicit blocking criteria
- [ ] Git commit made: `chore: initializer complete`

Do not end the session until all items are checked.
