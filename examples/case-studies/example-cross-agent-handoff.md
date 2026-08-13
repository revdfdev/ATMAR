# Example Cross-Agent Handoff

## Scenario

Agent A begins a feature with a tracker already in place.

The tracker records:

- the objective
- completed baseline
- pending next slice
- parked items

Agent A updates the tracker after completing one bounded implementation slice.

Later, Agent B resumes without using Agent A's original conversation transcript.

## Intended Handoff Inputs

- repository state
- feature tracker
- behavioral rules
- retrieved memory when available

## What Should Be Measured

- did Agent B identify the active scope correctly
- did Agent B avoid repeating completed work
- did Agent B keep parked work out of scope
- how much human re-explanation was still needed

## Why This Example Matters

This example captures the most important `ATMAR` claim:

continuity should survive beyond one agent session because the project itself carries the relevant state.
