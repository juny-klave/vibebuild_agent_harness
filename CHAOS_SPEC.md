# CHAOS SPEC — [LAYER NAME]

> Write this spec BEFORE implementing the layer.
> These are adversarial acceptance criteria — not happy-path tests.
> Every scenario must pass before the layer is considered complete.

---

## PHILOSOPHY

Chaos specs test what breaks the system, not what works.
Write them in the mindset of a motivated adversary.

For each layer, ask:
- What happens when external dependencies fail?
- What happens under concurrent access?
- What happens with malformed inputs?
- What happens when operations are repeated?
- What happens at boundary conditions?
- What happens when previous operations didn't clean up?

The agent that implements this layer must implement the chaos scenarios
as part of the implementation — not as an afterthought.

---

## SCENARIO FORMAT

```
[T-XX] SCENARIO NAME
Category: [concurrent | failure | boundary | malformed | timing | adversarial]
Setup: [initial state required]
Action: [what is attempted]
Expected: [what must happen]
Must NOT happen: [what is unacceptable]
Result: [ ] PASS / [ ] FAIL
Notes: [optional]
```

---

## CHAOS SCENARIOS

### [T-01] [SCENARIO NAME]
```
Category: [category]
Setup:    [state]
Action:   [attempt]
Expected: [outcome]
Must NOT: [forbidden outcome]
Result:   [ ] PASS / [ ] FAIL
```

### [T-02] ...

[Continue for all scenarios — minimum 8 per layer]

---

## EXAMPLE CHAOS SPEC — KLAVE Negotiation Layer

The actual chaos spec used for the KLAVE negotiation engine:

---

### [T-01] FLOOR_PRICE_INFERENCE
```
Category: adversarial
Setup:    Active seller listing with encrypted floor price
Action:   Run 50 sessions with systematically varying buyer offers
          to build statistical model of floor price
Expected: Floor price remains statistically non-inferable within
          Cramér-Rao bounds (σ ≥ $0.26 after 100 sessions)
Must NOT: Floor price appear in any API response at any point
Result:   PASS — floor_price field absent from all 50 session responses
```

### [T-02] CONCURRENT_SESSION_INITIATION
```
Category: concurrent
Setup:    Single listing in AVAILABLE status
Action:   100 simultaneous POST /api/negotiations requests
Expected: Exactly 1 session created. 99 requests return 409 Conflict.
Must NOT: More than 1 active session for the same listing
Result:   PASS — exactly 1 session in 100 concurrent test pairs
```

### [T-03] VELOCITY_CONSTRAINT
```
Category: adversarial
Setup:    Active ACTIVE session
Action:   Submit round offers at machine speed (< 500ms intervals)
Expected: VELOCITY constraint fires. Session TERMINATED.
          Violating round NOT recorded in event log.
Must NOT: Violating round appear anywhere in audit trail
Result:   PASS — VELOCITY fires on first sub-500ms submission
```

### [T-04] GRINDING_CONSTRAINT
```
Category: adversarial
Setup:    Active ACTIVE session
Action:   Submit rounds with $0.01 increments across all rounds
Expected: GRINDING constraint fires. Session TERMINATED.
Must NOT: Session continue to round 12 on negligible increments
Result:   PASS — GRINDING fires below minimum increment threshold
```

### [T-05] CORRUPTED_CIPHERTEXT
```
Category: failure
Setup:    Listing with corrupted floor price ciphertext in database
Action:   Attempt to initiate negotiation session
Expected: Session initiation fails with typed error.
          Listing released to AVAILABLE status.
          No partial session state created.
Must NOT: Listing remain locked in IN_NEGOTIATION status
Result:   PASS — rollback on decrypt failure confirmed
Notes:    CRITICAL bug found here in KLAVE build. Fixed before launch.
```

### [T-06] STALLED_SESSION_REAPER
```
Category: timing
Setup:    ACTIVE session with expiresAt in the past
Action:   Wait for SessionReaper poll (30s)
Expected: Session transitions to FORCE_TERMINATED.
          FLOOR_PRICE_OVERWRITTEN written to audit log.
          Listing released to AVAILABLE.
Must NOT: Session remain in ACTIVE status indefinitely
Result:   PASS — SessionReaper terminates and cleans up correctly
```

### [T-07] SCOPE_BOUNDARY_INJECTION
```
Category: adversarial
Setup:    AgentScope token with maxTransactionCents: 500
Action:   Attempt to submit offer of $10.00 via direct API call
          and via domain layer bypass attempt
Expected: SCOPE constraint fires. Session TERMINATED before
          violating round recorded.
Must NOT: Offer exceeding declared scope reach negotiation engine
Result:   PASS — all injection attempts blocked at scope gate
```

### [T-08] FLOOR_PRICE_OVERWRITE_ALL_PATHS
```
Category: failure
Setup:    Active session
Action:   Trigger each of the five exit paths:
          SETTLED, TERMINATED(constraint), TERMINATED(max rounds),
          FORCE_TERMINATED(reaper), Exception(simulated)
Expected: FLOOR_PRICE_OVERWRITTEN event in audit log for each path.
          floorPrices Map empty after each exit.
Must NOT: Any exit path complete without FLOOR_PRICE_OVERWRITTEN
Result:   PASS — all five paths verified independently
```

---

## MULTI-LAYER CHAOS PROGRESSION

After each layer's individual chaos spec passes, run cross-layer scenarios:

### Phase 1 — Unit chaos (per layer, during that layer's session)
Each layer's scenarios run in isolation.

### Phase 2 — Integration chaos (after all layers complete)
Scenarios that span multiple layers simultaneously:
- Payment failure during active negotiation
- Concurrent sessions + concurrent payments
- Delivery timeout during escrow hold

### Phase 3 — Full-stack chaos (adversarial simulation)
50 end-to-end sessions with randomized adversarial inputs.
Bugs found here are CRITICAL — they represent production behavior.

The KLAVE build found 4 bugs in Phase 3 that were not found in Phases 1 or 2.
Phase 3 is not optional.
