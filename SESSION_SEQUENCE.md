# [Your Project] — Example Session Sequence

> This is an example session sequence demonstrating how to structure a production-grade build using Claude Code.
> Adapt the session structure, gate system, and chaos testing approach to your own project.
> The specific domain, architecture, and implementation details below are illustrative examples only.

---

## THE BUILD AT A GLANCE

| Session | Layer | Tests End | Key Decisions |
|---------|-------|-----------|---------------|
| S1 | Foundation | ~150 | TypeScript strict, dependency injection framework, domain interfaces only |
| S2 | Core Domain A + Domain B | ~193 | Encryption at rest, typed storage, no floating point for financial values |
| S3 | Core Engine | ~250 | Formally specified algorithm, platform constants only, not user-configurable |
| S4 | Engine Chaos | ~280 | N-1 of N scenarios pass. One scenario deferred to later vertical. |
| R1 | Reinforce 1 | 193 | Critical gap found in chaos — structural fix before continuing |
| R2 | Reinforce 2 | 193 | Architecture pattern corrected — async/sync mismatch resolved |
| S5 | Payment Layer | 377 | State machine N states, integer arithmetic, idempotency keys |
| S6 | Delivery Layer | 517 | Compensating transactions, background reaper, value stored at dispatch |
| S7 | Fulfillment | 567 | Orchestrator, budget tracking, substitution with maximum attempts |
| S8 | Frontend | 567 | N screens, vertical config pattern established |
| PRE-S9 | Hardening Prep | 569 | Background service jitter, outbox processor backoff |
| S9 | Full Hardening | 639 | Logging, SLOs, CORS, rate limiting, adversarial simulation |
| S10 | Demo Polish | 639 | Simulation harness, demo reset, seed data |
| WP-1 | Auth & Identity | 672 | Signed tokens, append-only trigger, sequential validation checks |
| WP-2 | Symmetric Privacy | 672 | Second private value encrypted mirrors first value treatment |
| WP-3 | Integrity Proof | 672 | ZK proof circuit, commitment event before session start |
| WP-4 | Post-Quantum | 681 | Key encapsulation interface + stub, initialization audit event |
| WP-5 | Injection Defense | 698 | Risk classification gate, sensitive text never logged |
| WP-6 | Protocol Server | 713 | N tools via protocol SDK |
| WP-7 | Human Gate | 738 | Near-threshold gate, time-bounded approval window, background reaper |
| WP-8 | Replay Dashboard | 746 | Animated convergence chart, integrity proof badge |
| WP-3b | Production Swap | 780 | Mock implementation → real implementation, confidence gate passed |

---

## KEY ARCHITECTURAL DECISIONS — WITH RATIONALE

### Decision: Interface-first for all external services
**What:** Domain interfaces defined for every external service dependency —
payment, encryption, delivery, proof generation, key encapsulation, content
screening — all in the domain layer only.
**Why:** Infrastructure swaps must not touch domain logic. Enforce this from
Session 1 and verify mechanically by import analysis on every session.
**Result:** Every production infrastructure swap is a container registration
single-line change. No domain refactoring required.

### Decision: Platform constants — not user-configurable
**What:** Algorithm parameters, behavioral thresholds, constraint weights —
all stored in a deeply readonly registry at compile time.
**Why:** Users cannot learn and game system behavior through configuration.
The behavioral dataset accumulated from real transactions stays clean.
Constraint violations are mechanically impossible to disable.
**Result:** Adversarial injection attempts rejected. Behavioral integrity
preserved across all sessions.

### Decision: Chaos spec before implementation
**What:** Adversarial scenarios written before each layer's implementation begins.
**Why:** Implementation designed with failure modes in mind, not retrofitted.
**Result:** Critical bugs found in chaos that happy-path testing would never
have found. Each chaos spec is committed before the session that implements
the layer it covers.

### Decision: Reinforce sessions for architectural gaps
**What:** When chaos reveals structural problems, a dedicated reinforce session
fixes them without adding new features.
**Why:** Keeps feature sessions clean. Every git commit is either a feature
addition or a structural fix — never both.
**Result:** Architectural gaps fixed cleanly without disrupting completed layers.
Each reinforce session closes with all prior tests still passing.

### Decision: Unconditional cleanup as the privacy guarantee mechanism
**What:** Sensitive values overwritten via unconditional try/finally on all
session exit paths.
**Why:** Cannot be bypassed by any code path. Not a best-effort cleanup — a
guarantee that holds even on unexpected exceptions.
**Result:** Overwrite events appear in audit log for every terminated session
without exception. Four independent enforcement layers verify this mechanically
on every build.

---

## BUGS FOUND IN CHAOS TESTING

These bugs were found during chaos testing — not normal testing.
Every one of them would have reached production without the chaos spec.

| ID | Severity | Found In | Description | Fix |
|----|----------|----------|-------------|-----|
| BUG-01 | CRITICAL | R1 | Corrupted state left resource permanently locked | Rollback on failure — resource released to available state |
| BUG-02 | HIGH | R2 | Concurrent architecture allowed multiple simultaneous state submissions | Interactive architecture — server manages state transitions |
| BUG-03 | MEDIUM | S9 adversarial | Unit mismatch in threshold comparison — gate never fired | Normalize units before comparison |
| BUG-04 | MEDIUM | S9 adversarial | In-memory state used instead of DB — lost on restart | Replace in-memory lookup with DB query |

---

## WHAT THE GATE SYSTEM PREVENTED

Session S5 (Payment Layer) was held at the gate because:
- R1 had not completed the structural fix from chaos
- The gate required all chaos scenarios for the prior layer to pass
- One critical chaos scenario was still failing

Consequence: S5 was delayed until R1 was complete.
Without the gate: S5 would have built the payment layer on top of a system
with a critical defect that would have been buried under multiple sessions
of additional development.

This is the gate system working correctly.

---

## HOW TO ADAPT THIS TO YOUR PROJECT

**The session structure generalizes.** Foundation → core domain → chaos → reinforce → payment → delivery → fulfillment → frontend → hardening → demo → whitepaper sessions. Adjust the number and order of sessions to your domain.

**The chaos spec discipline is the most important thing.** Write the failure scenarios before implementing each layer. Do not write them after. The order matters — implementation designed around failure modes is structurally different from implementation retrofitted with failure handling.

**The reinforce session pattern protects architectural integrity.** When chaos finds a structural problem, fix it in isolation before continuing. Never fix a structural problem inside a feature session.

**The gate system is enforced by discipline, not tooling.** A gate fails when a chaos scenario fails. The next session does not start until the gate passes. This is a human commitment, not an automated block. The discipline of honoring it determines whether the build is production-grade or a prototype.

**The test count is a lagging indicator.** What matters is the quality of the scenarios the tests cover, not the number of tests. 50 adversarial scenarios that probe real failure modes are worth more than 500 happy-path tests.
