# Demo Flow

## Goal

Demonstrate `ATMAR` as a project-centric continuity pattern rather than as a chat-centric workflow.

## Minimal Demo

### Step 1

Choose a feature with:

- a tracker
- partial or resumable state
- clear acceptance boundary

### Step 2

Have Agent A:

- inspect the repository
- use the tracker
- perform a bounded slice
- update durable project artifacts

### Step 3

End Agent A session.

No transcript handoff is provided to Agent B.

### Step 4

Have Agent B:

- read the tracker
- read the rules
- retrieve any persistent memory
- verify against the repository
- continue the feature

### Step 5

Evaluate:

- how much state was reconstructed correctly
- what still required human re-explanation
- whether the active feature boundary was preserved

## What The Demo Should Show

The demo should show:

- project-owned state surviving beyond one session
- tracker-driven feature reconstruction
- memory helping with continuity
- repository verification staying authoritative

## What The Demo Should Not Pretend To Show

Without a formal evaluation setup, a demo should not claim:

- universal cross-agent portability
- proven token savings
- benchmark superiority

It should be presented as:

- an existence proof
- a workflow illustration
- a case-study demonstration

Even without a benchmark harness, a good demo can still show something important:

- that the project artifacts genuinely carry continuity
- that a fresh session can recover the active feature boundary
- that behavior rules can be retrieved instead of re-explained manually each time
