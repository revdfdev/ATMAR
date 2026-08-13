# Falsifiable Claims

## Purpose

This document separates claims that `ATMAR` can already support from claims that should be treated as testable hypotheses.

The point is simple:

- a serious case study should be criticizable
- a serious method should be testable

## Claims Already Supported By Artifacts

The following claims are directly supported by the repository structure and evidence documents:

- project artifacts can preserve feature-state continuity
- behavioral rules can be externalized and recovered later
- retrieval can be used as part of a continuity workflow
- repository state can remain the authority above tracker or memory state
- continuity can be attached to the project rather than only to a single chat

These are implementation and workflow claims, not performance claims.

## Claims That Should Be Treated As Hypotheses

The following claims are plausible and important, but they require comparative testing:

- `ATMAR` reduces reconstruction time
- `ATMAR` reduces repeated explanation across sessions
- `ATMAR` reduces behavioral drift
- `ATMAR` improves cross-agent handoff quality
- `ATMAR` reduces token consumption relative to transcript-heavy workflows
- `ATMAR` improves long-horizon delivery reliability

## What Would Support These Hypotheses

Useful supporting evidence would include:

- faster reconstruction under the same feature conditions
- fewer corrective prompts for recurring rules
- fewer out-of-scope implementation attempts
- better agreement on active feature boundaries across different agents
- lower prompt/context volume for resumed work

## What Would Count Against ATMAR

The following outcomes would weaken the case materially:

- trackers do not improve reconstruction over repository-only inspection
- behavioral rules are ignored or inconsistently recovered
- retrieval frequently surfaces irrelevant or stale context
- cross-agent handoff remains unreliable even with the artifact bundle
- the maintenance cost of the artifacts exceeds their continuity value

## Proper Standard

The right question is not whether `ATMAR` is perfect.

The right question is whether it performs materially better than simpler alternatives in long-horizon, interrupted, multi-session software work.
