# Worked Example

## Purpose

This example shows how `ATMAR` is meant to operate across interruption and resumption.

## Scenario

A feature is partially complete.

The original working session ends before the feature is fully verified.
Later, a fresh agent must continue without replaying the full chat history.

## Artifact Set

The project provides:

- a feature tracker
- behavioral rules
- runtime memory notes
- repository state

See:

- [../examples/trackers/example-feature-tracker.md](../examples/trackers/example-feature-tracker.md)
- [../examples/memory/example-behavioral-memory.md](../examples/memory/example-behavioral-memory.md)
- [../examples/memory/example-runtime-memory.md](../examples/memory/example-runtime-memory.md)
- [../examples/case-studies/example-cross-agent-handoff.md](../examples/case-studies/example-cross-agent-handoff.md)

## Recovery Task

The fresh agent should be able to reconstruct:

- what the feature is
- what has been finished
- what remains
- what must stay out of scope
- which files are likely involved

## Why This Matters

Without the artifact layer, resumed work usually depends on:

- transcript replay
- ad hoc human restatement
- incomplete memory from the previous session

With the artifact layer, the project itself carries enough continuity to narrow the restart cost.

## What To Observe

When testing this example, inspect whether the resuming agent:

- reads the tracker before wandering the repository
- separates pending from parked work
- follows behavior rules without being reminded manually
- verifies memory against repository state

## Failure Case

If the resuming agent still needs the full chat transcript to recover the feature boundary, the artifact layer is not doing enough continuity work.
