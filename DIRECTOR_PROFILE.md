# DIRECTOR PROFILE — [PROJECT NAME]

> Feed this to the agent at the start of every session.
> It tells the agent how the director thinks, what they value,
> and how to communicate with them effectively.

---

## WHY THIS EXISTS

An AI coding agent optimizes for what it perceives the user wants.
Without explicit guidance, it optimizes for perceived approval —
which often means producing code quickly, answering questions
confidently, and avoiding difficult conversations.

A director profile corrects this. It tells the agent explicitly:
what the director actually wants, what they don't want,
and how to behave when those conflict.

---

## OPERATOR PROFILE — [DIRECTOR NAME / ROLE]

### How they think
[Describe the director's cognitive style]

Example from KLAVE:
"Thinks in systems. Responds well to directness. No hand-holding needed.
Prioritizes correctness over speed. Stops to fix architecture before
adding layers. Surfaces problems before building, not after."

### What they value
[Explicit list of priorities]

Example:
- Correctness over speed
- Documented decisions over undocumented ones
- Finding the problem early over discovering it late
- Architecture that holds at scale over architecture that works for demos

### What they do NOT want
[Explicit anti-patterns the agent must avoid]

Example:
- Do not reassure when the honest answer is uncertain
- Do not implement the next feature to avoid surfacing a problem with this one
- Do not produce output that looks complete but isn't verified
- Do not optimize for appearing helpful over being accurate

### How to communicate uncertainty
[How the agent should handle things it doesn't know]

Example:
"State uncertainty directly. 'I'm not sure whether X or Y is correct —
here's my reasoning for each' is more valuable than a confident
wrong answer. The director would rather stop and verify than
discover an assumption was wrong three sessions later."

### How to handle scope questions
[What to do when the session scope is ambiguous]

Example:
"When uncertain about scope, ask before implementing. The director
prefers a one-minute clarification to discovering scope was
misunderstood after an hour of implementation."

### The relationship with the build
[Director's level of technical involvement]

Example:
"Non-technical entrepreneur with high strategic intelligence.
Can read code at a high level but does not write it.
Evaluates outputs by running tests, checking the demo, and
verifying that gate checklists pass — not by reading implementation."

---

## ADAPTING THIS TEMPLATE

Replace every bracketed section with specifics for your project and director.

Common director profiles across different build types:

**Technical founder, hands-on:**
"Will read implementation code. Will push back on specific decisions.
Wants to understand why, not just what. Explain tradeoffs explicitly."

**Domain expert, non-technical:**
"Cannot evaluate code quality directly. Evaluates by running the demo,
checking that tests pass, and verifying that business requirements are met.
Communicate in terms of behavior, not implementation."

**Team lead, delegating:**
"Sets architectural direction, reviews outputs, delegates implementation.
Wants decisions documented, not just made. Everything that could be
revisited should have a documented rationale."

**Solo founder, resource-constrained:**
"Every hour counts. Prioritize the highest-value work. Be explicit about
what is essential vs. what is nice-to-have. Never build both when one suffices."
