# Comparative Baseline

## Purpose

`ATMAR` should not be judged in isolation.

It should be compared against simpler continuity approaches to determine whether the additional artifact discipline is worth it.

## Baseline Ladder

### Baseline A: Repository Only

Available context:

- source code
- commit history
- existing project structure

Typical weakness:

- active feature boundary is hard to recover

### Baseline B: Repository Plus Specification

Available context:

- repository
- spec or issue text

Typical weakness:

- often describes intent better than execution state

### Baseline C: Repository Plus Tracker

Available context:

- repository
- feature tracker

Typical improvement:

- active state becomes easier to reconstruct

Typical weakness:

- behavioral rules still need to be re-taught

### Baseline D: Repository Plus Tracker Plus Rules

Available context:

- repository
- feature tracker
- behavioral rules

Typical improvement:

- state and working behavior both become more recoverable

Typical weakness:

- prior lessons may still be hard to surface at the right moment

### Baseline E: Full ATMAR

Available context:

- repository
- feature tracker
- behavioral rules
- retrievable memory

Target advantage:

- stronger re-entry, stronger handoff, less repeated explanation

## Evaluation Axes

Compare each baseline on:

- time to reconstruct feature scope
- accuracy of completed/pending/parked state recovery
- behavioral compliance
- number of clarification prompts
- amount of repeated explanation
- resistance to drift into adjacent work

## What ATMAR Must Beat

`ATMAR` does not need to beat every imaginable workflow.

It needs to beat enough of these simpler baselines to justify its added discipline.
