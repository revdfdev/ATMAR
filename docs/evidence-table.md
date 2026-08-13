# Evidence Table

## Purpose

This table maps the main `ATMAR` claims to the types of evidence an evaluator should inspect.

| Claim | Primary Evidence | Secondary Evidence | What Supports It | What Is Still Missing |
| --- | --- | --- | --- | --- |
| Feature trackers preserve working state | `feature-evidence.md` | example tracker files | dated tracker sections, completed/pending/parked state, scoped epics | controlled comparison against repo-only recovery |
| Behavioral rules are preserved | `behavioral-evidence.md` | `rule-layering.md` | repeated rules across project artifacts, convention retention examples | quantitative reduction in repeated corrective prompts |
| Critical interaction rules survive across layers | `rule-layering.md` | `real-world-evidence.md` | same rule visible in instruction layer and retrievable memory | broader sampling of duplicated rules |
| Retrieval is a real operational layer | `real-world-evidence.md` | `architecture.md` | memory-server repo, retrieval implementation, runtime memory evidence | formal retrieval-quality study |
| The pattern was used during real delivery | `real-world-evidence.md` | `origin-story.md`, `feature-evidence.md` | visible repo history, multi-repo artifacts, active trackers | comparative before/after delivery analysis |
| The workflow supported substantial software growth | `origin-story.md` | `real-world-evidence.md`, `feature-evidence.md` | dense multi-repo commit history, significant subsystem evidence | formal productivity benchmark |
| Cross-agent continuity is part of the design | `architecture.md` | `demo.md`, `rule-layering.md` | shared rule layers, project-owned artifacts, retrievable continuity | formal cross-agent comparative study |
| Behavioral drift is reduced | `behavioral-evidence.md` | `real-world-evidence.md` | repeated-noise reduction examples such as frontend-state conventions | measured prompting/intervention reduction |
| Project memory is subordinate to ground truth | `architecture.md` | `memory-taxonomy.md` | repeated emphasis on repo verification | evaluation of stale-memory conflict handling |
