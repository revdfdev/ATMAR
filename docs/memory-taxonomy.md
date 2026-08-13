# ATMAR Memory Taxonomy

## Overview

`ATMAR` uses a practical engineering taxonomy of memory for coding workflows.

The goal is not to mimic human cognition precisely. The goal is to separate kinds of continuity that matter in long-horizon software work.

## 1. Working Memory

Definition:

- the active session’s current reasoning and local context

Examples:

- current task framing
- latest terminal output
- immediate patch reasoning

Properties:

- transient
- model/session specific

## 2. Feature Memory

Definition:

- persistent working state for a specific feature or workstream

Examples:

- active tracker
- execution tracker
- verification checklist

Properties:

- durable
- human-readable
- often the main continuity boundary

## 3. Semantic Project Memory

Definition:

- stable knowledge about the system

Examples:

- architecture notes
- service ownership
- domain findings
- data-flow or contract notes

Properties:

- durable
- reused across multiple tasks

## 4. Behavioral Memory

Definition:

- how work should be approached

Examples:

- scope rules
- validation habits
- standard UI or backend patterns
- repeated lessons learned

Properties:

- normative rather than purely descriptive
- often procedural

## 5. Runtime Memory

Definition:

- short durable notes captured after a session or implementation slice

Examples:

- files changed
- behavior changed
- open risks
- handoff note for the next session

Properties:

- compact
- useful for session-to-session continuation

## 6. Ground Truth

Definition:

- the live repository state

Examples:

- source code
- tests
- config
- generated artifacts actually in use

Properties:

- final authority
- can invalidate stale memory

## Important Distinction

`ATMAR` treats memory as support for reconstruction, not as a replacement for verification.

That means:

- memory helps the agent find the right context
- the repository decides what is actually true

In the investigated workflow, this distinction is important because the project memory layers are strong enough to guide behavior and reconstruction, but they are still intentionally subordinate to the live repository state.
