# REINFORCE SESSION PROMPT

> A reinforce session fixes architectural gaps without adding new features.
> It is triggered when chaos testing or gate verification reveals
> structural problems that cannot be fixed within a normal session.

---

## WHEN TO USE A REINFORCE SESSION

Trigger a reinforce session when:
- A chaos scenario reveals a design flaw, not just a bug
- A gate checklist item fails for architectural reasons
- A completed layer's tests pass but the architecture violates NON_NEGOTIABLES
- Concurrent access testing reveals race conditions in the core design

Do NOT use a reinforce session for:
- Normal bugs (fix in current session)
- Missing features (add in next session)
- Test count increases (those are feature sessions)

---

## ORIENTATION SEQUENCE

```bash
# Read what triggered this reinforce session
cat vibebuild/reinforce/TRIGGER.md

# Read the current state
cat vibebuild/PROGRESS.md
cat vibebuild/NON_NEGOTIABLES.md

# Run tests — document the current baseline
npm test

# Read the specific files that need reinforcement
[list specific files from TRIGGER.md]
```

---

## REINFORCE SCOPE

A reinforce session has a strictly limited scope:

**You will fix:** [Specific architectural gap from TRIGGER.md]
**You will NOT:** Add any new features
**You will NOT:** Increase test count beyond fixing the gap
**You will NOT:** Refactor code unrelated to the gap

---

## REINFORCE AUDIT FIRST

Before changing any code:

1. Document what currently exists — not what you think should exist
2. Identify the minimal change that fixes the gap
3. Identify what tests will be affected
4. Confirm the fix doesn't break adjacent components

Write findings to `vibebuild/reinforce/AUDIT_[SESSION].md` before coding.

---

## END OF REINFORCE SESSION

Before ending:

- [ ] The specific gap from TRIGGER.md is resolved
- [ ] All previously passing tests still pass
- [ ] The architectural fix is documented in PROGRESS.md
- [ ] NON_NEGOTIABLES.md updated if the fix reveals a new invariant
- [ ] Commit: `fix(reinforce): [gap description] — [count]/[count] tests`

---

## EXAMPLE — KLAVE Reinforce Session R1

**Trigger:** Chaos scenario T-05 (CORRUPTED_CIPHERTEXT) revealed that a failed
floor price decryption left the listing permanently locked in IN_NEGOTIATION
status. This was a CRITICAL architectural gap — a production system would have
listings permanently unavailable after any decryption failure.

**What was fixed:**
- `NegotiationService.initiateSession()` restructured to wrap the entire
  initiation sequence in a try/catch with explicit rollback
- Listing released to AVAILABLE status on any failure after lock
- `try/finally` overwrite extended to cover the initiation path,
  not just the active session path

**What was NOT changed:**
- No new features added
- No test count increases
- No refactoring of other components

**Result:** T-05 now passes. The listing is always released on decrypt failure.
193 tests passing. Gate for S5 cleared.
