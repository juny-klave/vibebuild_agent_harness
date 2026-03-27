# METHODOLOGY — vibebuild

---

## The Core Insight

Building production software with AI agents across many sessions fails
for the same reason that shift-based engineering teams fail without good
handoff documentation: the incoming engineer (or agent) has no memory
of what was decided, why it was decided, and what invariants the previous
session was protecting.

The difference is that human engineers can ask questions, read code intuitively,
and apply judgment about what "feels right." An AI coding agent starts each
session in a strict cold state — it can only work from what is explicitly
documented in its context window.

vibebuild solves this by externalizing the director's intent into
structured documents that a cold-start agent can orient from in minutes.

---

## The Director Model

vibebuild assumes a **director** — a human who understands the problem domain,
makes architectural decisions, and defines what the system must not do —
and an **implementation agent** — an AI coding agent that executes the
implementation within the bounds the director sets.

The director does not need to be a programmer.
The director needs to be able to:

1. Define the problem clearly
2. Specify non-negotiable constraints
3. Verify that what was built matches what was intended
4. Recognize when an architectural gap exists (even if they can't fix it)

The agent does not need to understand the business problem deeply.
The agent needs:

1. Clear scope for the current session
2. Non-negotiable rules it cannot violate
3. Verification mechanisms (tests, grep checks, type checks)
4. A structured way to communicate its state to the next session

The interplay between director intent and agent execution — across many
sessions — is what produces production-grade output from what would
otherwise be a series of isolated, uncoordinated coding sessions.

---

## The Session Architecture

Each session in vibebuild has three phases:

### Phase 1 — Orientation (10-15 minutes)
The agent reads the progress file, non-negotiables, gate checklist,
and feature state. It runs the test suite to confirm the baseline.
It does not write any code in this phase.

This phase is not optional. An agent that skips orientation and goes
straight to coding is operating on assumptions — and in a cold-start
context, assumptions are almost always wrong.

### Phase 2 — Incremental Implementation
The agent implements one component at a time:
write interface → write implementation → write tests → verify → commit.

It does not implement multiple components without intermediate verification.
It does not leave tests failing and move to the next component.
It does not batch implementations into an untested block.

### Phase 3 — Clean State Documentation
The agent updates the feature state file, writes the progress entry,
creates the next session's gate checklist, and commits.

This phase is what makes the next session possible.
An agent that skips Phase 3 is not in clean state,
regardless of how much code it wrote.

---

## The Gate System

Session gates are the mechanism that prevents problems from compounding.

Without gates: Session 3 starts with Session 2's bugs still live.
Session 3 builds on top of those bugs. By Session 5, the codebase is
carrying five sessions' worth of unresolved problems, and no single
session can understand the full picture.

With gates: Session 2's bugs must be fixed before Session 3 begins.
Session 3 starts from a verified clean baseline. Problems are resolved
at the layer where they originated, not three sessions later.

Gates are explicit and verifiable — not "does the code look good"
but "does this specific command produce this specific output."

---

## The Chaos Philosophy

Chaos specs are written before implementation, not after.

Writing the adversarial scenarios first forces the director to think
about failure modes before the agent has made any implementation decisions.
The implementation is then designed with those failure modes in mind.

This is the opposite of writing tests after the fact to confirm
that the implementation works as implemented.

The KLAVE build found its most critical bug (CORRUPTED_CIPHERTEXT leaving
a listing permanently locked) in chaos testing — not in normal testing,
not in code review, not in the happy path. Chaos testing is where the
production-critical edge cases live.

---

## The Reinforce Pattern

Some problems are not bugs — they are architectural gaps revealed by
adversarial testing. A gap is different from a bug because fixing it
requires changing the structure of the code, not just a specific behavior.

The reinforce session pattern isolates architectural fixes from feature
additions. This keeps the session history clean: feature sessions add
capabilities, reinforce sessions fix structure, and the distinction is
always clear in the git log.

---

## What This Produces

A build using vibebuild produces:

- **A git history** that reads as a sequence of deliberate architectural
  decisions, not a stream of commits
- **A test suite** that is adversarially designed, not just coverage-maximizing
- **Documentation** that a cold-start agent can orient from without the
  director being present
- **A feature state file** that is the single source of truth for what
  is and isn't built
- **An audit trail** in the gate checklists that shows what was verified
  and when

These artifacts collectively produce a codebase that can be handed to
a new engineer — human or AI — with minimal ramp-up time.

---

## The Numbers

The reference implementation (KLAVE) produced the following across
approximately 20 directed sessions:

- 780 automated tests / 54 test suites
- 47 adversarial scenarios across 4 chaos layers
- Zero TypeScript errors
- Zero un-handled edge cases in the happy path
- 4 critical/medium bugs found in chaos testing and fixed before launch
- Complete system: negotiation engine, payment, delivery, fulfillment,
  ZK proofs, post-quantum key encapsulation, prompt injection defense,
  MCP server, human-in-the-loop gate, React frontend with 5 verticals

This output came from a single non-technical director and an AI coding agent.
No engineering team. No sprint planning. No code review meetings.

The methodology is what made the output trustworthy.
