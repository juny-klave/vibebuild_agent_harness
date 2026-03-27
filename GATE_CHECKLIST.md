# SESSION [N] GATE CHECKLIST

> This gate must pass before Session [N] begins.
> Every item is verifiable — not subjective.
> If any item fails, Session [N-1] is not complete.

---

## HOW TO USE THIS GATE

Run each verification command. Record the result.
Do not begin the next session until all items show PASS.

This gate is not a formality. It is the mechanism that prevents
one session's bugs from becoming the next session's assumptions.

---

## GATE ITEMS

### Test Floor
```bash
npm test -- --passWithNoTests
```
**Required:** [PREVIOUS SESSION COUNT] tests passing, 0 failing
**Result:** [ ] PASS / [ ] FAIL — actual count: ___

---

### TypeScript Errors
```bash
npx tsc --noEmit
```
**Required:** Zero errors
**Result:** [ ] PASS / [ ] FAIL

---

### [LAYER-SPECIFIC CHECK 1]
```bash
[verification command]
```
**Required:** [expected output]
**Result:** [ ] PASS / [ ] FAIL

---

### [LAYER-SPECIFIC CHECK 2]
```bash
[verification command]
```
**Required:** [expected output]
**Result:** [ ] PASS / [ ] FAIL

---

### Private Parameter Check (if applicable)
```bash
# Verify private parameters absent from all API response shapes
grep -r "floor_price\|floorPrice\|buyer_ceiling\|buyerCeiling" src/api --include="*.ts"
```
**Required:** Zero results
**Result:** [ ] PASS / [ ] FAIL

---

### Interface Compliance (if applicable)
```bash
# Verify no direct infrastructure imports in domain layer
grep -r "import.*infrastructure" src/domain --include="*.ts"
```
**Required:** Zero results
**Result:** [ ] PASS / [ ] FAIL

---

### Git State
```bash
git status
git log --oneline -1
```
**Required:** Clean working tree. Last commit describes Session [N-1] completion.
**Result:** [ ] PASS / [ ] FAIL

---

### Chaos Spec Status
```bash
cat vibebuild/chaos/[LAYER]-chaos.md | grep "Result:"
```
**Required:** All scenarios show PASS
**Result:** [ ] PASS / [ ] FAIL

---

## GATE SUMMARY

| Item | Result |
|------|--------|
| Test floor | |
| TypeScript errors | |
| [Layer check 1] | |
| [Layer check 2] | |
| Private parameter check | |
| Interface compliance | |
| Git state | |
| Chaos spec status | |

**Gate status:** [ ] ALL PASS — Session [N] may begin
**Gate status:** [ ] BLOCKED — resolve failures before Session [N]

---

## EXAMPLE GATE — KLAVE Session 5 (Payment Layer)

The actual gate used before building the payment layer:

```
Test floor:             377 tests passing ✓
TypeScript errors:      0 ✓
EscrowStateMachine:     all 6 states defined, typed transitions only ✓
FeeCalculator:          integer cents throughout, 5 components ✓
IdempotencyService:     SHA-256 keys, conflict detection ✓
Private params:         floor_price absent from all responses ✓
Interface compliance:   IPaymentService — no direct Stripe imports in domain ✓
Git state:              clean, "feat(negotiation): session layer complete" ✓
Chaos spec S4:          12/12 negotiation scenarios passing ✓
```

All items passed. Session 5 began.
