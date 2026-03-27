# vibebuild — A Production-Grade Harness for Director-Driven Agent Development

> Built from the ground up on a real system: 780 tests, 54 test suites,
> 47 adversarial scenarios, zero TypeScript errors — shipped by a solo
> non-technical founder directing Claude Code across 20+ sessions.

---

## What This Is

**vibebuild** is a structured harness for building production-grade software
with AI coding agents across multiple sessions. It solves the core problem
Anthropic identified in their engineering research: agents working across
context windows have no memory, tend to one-shot complex tasks, and declare
victory prematurely.

This harness adds what the director brings — architectural intent, session
gates, chaos verification, and reinforcement patterns — structured as
repeatable templates any founder or operator can use.

It is not a framework. It is a methodology with templates.

---

## The Problem It Solves

Long-running agent builds fail in predictable ways:

| Failure Mode | What Happens | vibebuild Solution |
|---|---|---|
| One-shotting | Agent tries to build everything at once, runs out of context mid-feature | Session scope limits — one layer per session |
| Premature victory | Agent sees working code and declares done | Gate checklists — explicit pass/fail criteria before next session |
| Context amnesia | New session has no memory of previous work | Progress file + feature state JSON + git discipline |
| Hidden regressions | New session breaks what previous session built | Test floor enforcement — previous session count must hold |
| Architecture drift | Each session makes local decisions that violate domain design | Non-negotiable rules committed before session 1 |
| Untested happy paths | Agent tests what it built, not what could go wrong | Chaos spec templates — adversarial scenarios written before implementation |

---

## How It Extends Anthropic's Harness Research

Anthropic published [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
(Nov 2025) describing the initializer + coding agent pattern with progress
files and feature lists. vibebuild builds on that foundation and adds:

| Addition | What It Is | Why It Matters |
|---|---|---|
| **Session Gate System** | Explicit blocking criteria that must pass before any new session begins | Prevents starting S3 with S2's bugs still live |
| **Chaos Spec Templates** | Adversarial scenarios written before implementation, used as acceptance criteria | Tests what breaks the system, not just what works |
| **Reinforce Session Pattern** | Targeted fix sessions that don't disrupt completed layers | Addresses architectural gaps without regression |
| **Domain Interface Enforcement** | Template for verifying clean boundaries across sessions | Prevents infrastructure bleeding into domain logic |
| **Non-Negotiable Rules File** | Architectural constants committed before session 1 | Cannot be overridden by any session's local decisions |
| **Multi-Layer Chaos Progression** | Chaos escalation from unit layer → integration → full-stack simultaneous | Validates real-world resilience, not just unit behavior |
| **Director Profile** | Documents how the human director thinks and makes decisions | Prevents agent from optimizing for the wrong things |

---

## Reference Implementation

vibebuild was extracted from a real production build:

**KLAVE** — bilateral autonomous negotiation infrastructure with
cryptographically enforced private reservation prices.

- 780 automated tests / 54 test suites
- 47 adversarial scenarios across 4 chaos layers
- Zero TypeScript errors across the full codebase
- 20+ sessions, single non-technical director
- Layers built: negotiation engine, payment, delivery, fulfillment,
  ZK proofs, post-quantum key encapsulation, prompt injection defense,
  MCP protocol server, TRAIGA human-in-the-loop, React frontend (5 verticals)

The session logs, gate checklists, and chaos specs in `/examples/klave/`
are the actual documents used to build that system.

---

## Quick Start

```bash
# Clone the harness
git clone https://github.com/your-org/vibebuild
cd vibebuild

# Copy templates to your project
cp -r initializer/ your-project/vibebuild/
cp -r session/ your-project/vibebuild/
cp -r chaos/ your-project/vibebuild/
cp -r gates/ your-project/vibebuild/

# Start with the initializer
# Read initializer/INITIALIZER_PROMPT.md
# Feed it to your AI coding agent as session 1
```

---

## Directory Structure

```
vibebuild/
├── README.md                          — this file
├── initializer/
│   ├── INITIALIZER_PROMPT.md          — session 1 prompt template
│   ├── NON_NEGOTIABLES.md             — architectural constants template
│   ├── FEATURE_STATE.json             — feature tracking template
│   └── init.sh.template               — environment setup script template
├── session/
│   ├── SESSION_PROMPT.md              — standard session prompt template
│   ├── SESSION_PREREQS.md             — gate checklist template
│   └── PROGRESS_UPDATE.md             — end-of-session state template
├── chaos/
│   ├── CHAOS_SPEC.md                  — adversarial scenario template
│   ├── CHAOS_PROGRESSION.md           — multi-layer escalation guide
│   └── examples/
│       ├── negotiation-chaos.md       — KLAVE negotiation layer chaos spec
│       ├── payment-chaos.md           — KLAVE payment layer chaos spec
│       └── delivery-chaos.md          — KLAVE delivery layer chaos spec
├── reinforce/
│   ├── REINFORCE_PROMPT.md            — targeted fix session template
│   └── REINFORCE_AUDIT.md             — pre-reinforce audit template
├── gates/
│   ├── GATE_SYSTEM.md                 — complete gate system documentation
│   └── GATE_CHECKLIST.md              — per-layer gate checklist template
├── examples/
│   └── klave/
│       ├── sessions/                  — session-by-session logs
│       ├── gates/                     — actual gate checklists used
│       └── chaos/                     — actual chaos specs used
└── docs/
    ├── METHODOLOGY.md                 — philosophy and design decisions
    ├── DIRECTOR_PROFILE.md            — how to define the operator profile
    ├── SESSION_GATES.md               — gate system deep dive
    ├── CHAOS_PROGRESSION.md           — adversarial testing guide
    └── DOMAIN_INTERFACES.md           — clean architecture enforcement
```

---

## The Five Non-Negotiable Rules

Every vibebuild project starts with five rules committed before session 1.
These are architectural constants — no session can override them.

Adapt these to your project. The KLAVE reference implementation used:

1. No phase starts before the previous signs off
2. Automated tests are not bypassable
3. Nothing calls external services directly — domain interfaces only
4. Private parameters never appear in API responses — enforced by grep test
5. Challenge documents live in `/challenges/` — committed to git

---

## License

MIT — use it, fork it, adapt it.

If you build something with it, we'd like to know.

---

## Contributing

This harness was extracted from a real build. If you use it and discover
improvements — better gate templates, new failure modes, additional chaos
patterns — PRs are welcome.

The only requirement: contributions must come from real builds, not theory.
