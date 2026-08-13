# How To Evaluate ATMAR

## Purpose

This document is for people who want to inspect `ATMAR` seriously rather than just read its framing.

The right question is not:

- “Do I like the writing?”

The right questions are:

- does the project carry continuity outside the chat
- does it preserve behavior as well as feature state
- can a fresh agent recover the active feature boundary
- is there enough evidence that this pattern mattered in real software work

## What You Should Look For

### 1. Feature-State Continuity

Inspect whether the artifacts preserve:

- what the feature is
- what is done
- what remains
- what is parked
- what must not be changed casually

Best files:

- [feature-evidence.md](feature-evidence.md)
- tracker examples in `examples/trackers/`

### 2. Behavioral Continuity

Inspect whether the project preserves:

- coding conventions
- scope discipline
- initiative boundaries
- interaction rules

Best files:

- [behavioral-evidence.md](behavioral-evidence.md)
- [rule-layering.md](rule-layering.md)

### 3. Memory-Layer Reality

Inspect whether retrieval is a real layer rather than rhetoric.

Best files:

- [real-world-evidence.md](real-world-evidence.md)
- [architecture.md](architecture.md)

### 4. Delivery Reality

Inspect whether the pattern was active during real system growth.

Best files:

- [origin-story.md](origin-story.md)
- [real-world-evidence.md](real-world-evidence.md)
- [feature-evidence.md](feature-evidence.md)

## Minimum Evaluation Questions

1. Could a fresh agent reconstruct the active feature boundary from the project artifacts?
2. Could a fresh agent recover behavior rules without being re-taught manually?
3. Is the retrieval layer tied to real project artifacts?
4. Is there dated evidence that the pattern was used during substantial delivery?
5. Are the claims grounded in inspectable evidence rather than only narrative?

## What Counts As Strong Evidence

- dated trackers with explicit completed/pending/parked state
- before/after repo evidence
- direct file references to changed workflow surfaces
- layered rule storage across instructions and memory
- visible multi-repo delivery chronology

## What Counts As Weak Evidence

- generic philosophy without artifacts
- claims with no dated project references
- memory claims with no implementation layer
- “cross-agent continuity” with no signs of shared rules or shared memory

## Correct Evaluation Standard

Do not ask whether `ATMAR` solves all agent memory.

Ask whether it meaningfully improves:

- continuity
- reconstruction
- behavior retention
- practical long-horizon work

That is the right level for this case study.
