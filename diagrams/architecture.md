# ATMAR Diagrams

## System View

```mermaid
flowchart TD
    U[Developer] --> A[Active Agent]
    A --> T[Feature Tracker]
    A --> B[Behavior Rules and Patterns]
    A --> M[Retrieval Memory]
    A --> G[Repository Ground Truth]
    T --> M
    B --> M
    G --> M
    A --> O[Outputs]
    O --> T
    O --> M
    O --> G
```

## Memory Layers

```mermaid
flowchart LR
    W[Working Memory]
    F[Feature Memory]
    S[Semantic Memory]
    P[Procedural Memory]
    R[Runtime Memory]
    G[Ground Truth]

    W --> F
    W --> G
    F --> R
    P --> W
    S --> W
    R --> W
    G --> W
```

## Handoff View

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant A1 as Agent A
    participant Proj as Project Artifacts
    participant A2 as Agent B

    Dev->>A1: Start feature
    A1->>Proj: Update tracker and memory
    A1->>Proj: Leave durable state
    Dev->>A2: Resume later without transcript
    A2->>Proj: Retrieve feature state
    A2->>Proj: Verify against repository
    A2->>Proj: Continue feature
```
