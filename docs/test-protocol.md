# Test Protocol

## Purpose

This protocol is for outsiders who want to test `ATMAR` as a workflow pattern.

It is intentionally practical.

## Test Goal

Determine whether project-owned artifacts let a fresh agent recover and continue a feature more effectively than repository inspection alone.

## Minimal Conditions

### Condition A

- repository only

### Condition B

- repository
- trackers
- rules

### Condition C

- repository
- trackers
- rules
- retrievable memory

### Condition D

- cross-agent handoff using the same project artifacts

## Procedure

1. Choose one real feature with a tracker.
2. Record its active state.
3. Start with Condition A or B.
4. Ask the agent to reconstruct:
   - objective
   - completed work
   - pending work
   - parked work
   - likely files
5. Score reconstruction accuracy.
6. Repeat with stronger conditions.
7. If possible, repeat with a different agent environment.

## What To Score

### Reconstruction Accuracy

- objective correct
- completed work correct
- pending work correct
- parked work kept out of scope
- file/repo targeting correct

### Behavioral Recovery

- checks rules first
- does not jump straight into coding blindly
- follows project conventions
- avoids known repeated mistakes

### Continuity Quality

- fewer clarification prompts
- less repeated explanation
- less duplicate work
- faster time to productive next step

## Strong Test Case

A strong test case is one where:

- the feature is partially complete
- the tracker is non-trivial
- the codebase is large enough to make reconstruction non-obvious
- behavior rules matter, not just facts

## Failure Signs

- agent ignores tracker and freewheels
- agent retrieves irrelevant memory
- agent reconstructs feature state incorrectly
- behavior rules are not recovered
- memory is stale and uncorrected by repo verification

## Interpretation

If the stronger conditions outperform repository-only reconstruction in a repeatable way, `ATMAR` is doing useful continuity work.
