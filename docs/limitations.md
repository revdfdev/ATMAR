# Limitations

## Why This Document Exists

Any public presentation of `ATMAR` should include its weaknesses explicitly.

That improves credibility and makes the case study more useful for researchers and practitioners.

## Current Limitations

### 1. Retrieval quality is imperfect

Abstract conceptual queries may still retrieve noisy or weakly related results.

`ATMAR` currently appears stronger at retrieving:

- concrete tracker state
- bounded implementation notes
- explicit rule fragments

than at reconstructing the full conceptual philosophy of the workflow from memory alone.

### 2. Memory can become stale

As with any persistent memory system:

- trackers can lag behind implementation
- notes can outlive code changes
- behavioral guidance can drift

This is why `ATMAR` insists that the repository remains the ground truth.

### 3. Tracker discipline is a dependency

The system works best when trackers are:

- maintained
- scoped clearly
- updated honestly
- separated into completed, pending, and parked work

Weak tracker hygiene weakens the continuity architecture directly.

### 4. Cross-agent continuity still needs formal comparative evaluation

The architecture supports handoff across different agent environments.

The case-study evidence already shows that the workflow was designed and used across multiple agent environments. What remains to be added is a clean comparative evaluation of handoff quality.

### 5. Project-scale impact is evidenced internally but not yet packaged as a benchmark

The project history, trackers, rule layers, and memory artifacts already support the claim that this pattern operated during substantial delivery. What is missing is a formalized comparative performance package, not basic evidence that the work happened.

### 6. The pattern is compositional rather than foundationally novel

Trackers, rules, retrieval, MCP, and persistent agent memory all exist elsewhere.

The value of `ATMAR` lies in how they are combined and operationalized.

That is not a weakness in itself.

For this case study, compositional strength is part of the contribution.

## Failure Modes Worth Studying

- stale tracker state
- over-retrieval of unrelated memory
- under-retrieval of critical feature state
- behavior rules that over-constrain future work
- false confidence when memory and code disagree
- project artifacts that become too large or too numerous to stay navigable

## Productive Interpretation

These limitations do not make `ATMAR` unimportant.

They define the research and engineering work needed to turn a strong practical pattern into a stronger validated framework.
