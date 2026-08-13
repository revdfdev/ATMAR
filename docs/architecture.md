# ATMAR Architecture

## Core Principle

`ATMAR` is built around one principle:

> continuity should belong to the project more than to the current agent session

This shifts the continuity boundary from:

- one chat
- one context window
- one model vendor

to:

- project artifacts
- feature trackers
- behavior rules
- retrievable memory

## Layered Model

### 1. Working context

The active agent session holds:

- immediate reasoning
- tool outputs
- local short-term state

This layer is high bandwidth but low durability.

### 2. Feature continuity

Feature trackers preserve:

- objective
- completed work
- pending work
- parked work
- decisions
- execution order
- verification status

This layer functions as persistent working memory.

### 3. Behavioral continuity

Rules and pattern artifacts preserve:

- scope discipline
- repo ownership boundaries
- standard implementation patterns
- repeated lessons learned

This layer behaves like procedural memory.

### 4. Retrievable project memory

A retrieval layer preserves:

- architecture notes
- findings
- prior execution state
- tracker excerpts
- runtime notes

This layer supplies selective continuity on demand.

### 5. Ground truth

The repository remains the final authority:

- current code
- tests
- configuration
- runtime behavior

Memory informs work, but does not override code.

## Key Architectural Claim

`ATMAR` does not try to make one agent remember everything.

It tries to make the project remember enough that a fresh agent can reconstruct the active feature boundary with less re-explanation.

In the investigated case study, this architectural claim is not merely conceptual. It is backed by:

- durable feature trackers
- layered behavioral rules
- retrievable memory
- visible multi-repo delivery history

## Continuity Loop

1. A feature begins.
2. Work is decomposed into a tracker.
3. Rules and patterns guide implementation.
4. Relevant state is stored in durable project artifacts.
5. A later session retrieves the relevant state.
6. The agent verifies against the repository.
7. The tracker and memory are updated again.

This creates a project-owned continuity loop rather than a transcript-owned continuity loop.

## Boundaries

What `ATMAR` is good at:

- long-horizon continuity
- interrupted workflow recovery
- feature-level checkpointing
- cross-session reconstruction
- reducing repeated explanation

What `ATMAR` does not automatically solve:

- retrieval noise
- stale memory
- bad tracker hygiene
- poor ground-truth verification
- full experimental proof of cross-agent portability

What the current evidence already supports:

- `ATMAR` is workable in substantial real software delivery
- `ATMAR` can preserve both feature state and behavioral rules
- `ATMAR` can distribute continuity across multiple artifact layers instead of relying only on one session
