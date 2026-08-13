# Real-World Evidence

## Purpose

This document records why `ATMAR` is being presented as a real case-study artifact rather than as an abstract idea.

The central point is:

`ATMAR` did not emerge from toy examples. It emerged from real software delivery work across a large multi-repository enterprise software workspace.

## Evidence Sources

The workflow behind `ATMAR` is supported by inspectable evidence in:

- workspace-root project artifacts
- repository-local `AGENTS.md` files
- user-level agent rules in `~/.codex/AGENTS.md`
- mirrored editor/agent rule files
- additional agent MCP and settings files
- project-local agent MCP config
- a standalone memory-server repository
- the structure and breadth of the software repos themselves

This matters because the case-study claims are supported by inspectable artifacts rather than only by recollection. A substantial portion of the workflow is visible in durable files.

## Inspectable Rule Redundancy

One especially useful finding from direct investigation is that some important behavioral rules are duplicated across layers.

For example, the explicit approval rule is visible in:

- `~/.codex/AGENTS.md`
- `~/.cursor/rules/global-scope.mdc`
- retrievable runtime memory returned through `memory_search`

This is strong evidence that the workflow preserves critical interaction behavior in both:

- always-loaded instruction surfaces
- retrievable memory surfaces

That layered redundancy supports the claim that the system is designed to preserve behavior across agent clients rather than relying on one client to remember it implicitly.

## Observable Project Scale

The surrounding workspace is not a single small demo application. It includes multiple active services and applications, including:

- a frontend application
- multiple backend services
- a dedicated attendance domain
- a dedicated payroll domain
- a separate payroll calculation engine in OCaml
- identity, tenant, and employee-related services
- a shared-library boundary
- a separate memory server

The visible architecture includes:

- frontend applications
- multiple backend services
- a separate payroll engine in OCaml
- shared library boundaries
- service-local `AGENTS.md` constraints
- many feature trackers at the workspace root

This scale is part of the evidence because `ATMAR` was used in an environment where continuity pressure is real.

## Repository History Evidence

Direct Git history inspection further strengthens the case-study claims.

Across the investigated repos, visible commit history shows dense, sustained delivery between June and August 2026.

Observed patterns include:

- frontend repo history progressing through employee flows, attendance pages, payroll pages, security/access control, geofencing, overtime, search, shift patterns, and additional reporting/admin work
- auth repo history progressing through impersonation/login setup, scoped authorization, company context work, admin restrictions, permissions, module registry changes, and attendance-related module work
- payroll repo history progressing through payroll completion, salary assignments, statutory preparation, correctness fixes, exports, filters, security/scope work, attendance-summary tokens, reference fields, shift hours, decimals, and manual-mode formula/percentage handling

This matters because it grounds the `ATMAR` narrative in visible project activity rather than only retrospective description.

The practical implication is:

- the continuity pattern was active during substantial delivery
- the artifacts were not merely archival notes
- the workflow was being exercised against real architectural and business-rule complexity

## Behavioral Retention Evidence

One of the strongest practical claims behind `ATMAR` is that project patterns started reducing repeated corrective prompting.

Examples described by the author and supported by inspectable project guidance include:

- frontend pattern retention
  - the workflow increasingly stopped requiring repeated reminders such as “do not reintroduce `useSelector`; use `RTK Query` consistently”
- backend structure retention
  - services increasingly followed the `internal/bootstrap` initialization pattern instead of ad hoc startup shapes
- shared-boundary retention
  - the shared-library boundary became a durable rule rather than something that had to be re-explained every time
- scope retention
  - tracker-first, repo-first, and narrow-scope implementation behavior became part of the reusable project state

These are not just preference examples. They are evidence that project artifacts were carrying procedural behavior forward.

## Cross-Tool Continuity Evidence

The author reports that the workflow was developed while actively using multiple agent environments rather than only one tool surface.

There are inspectable local configuration traces supporting this broader workflow pattern:

- user-level agent config
- project-local agent config
- editor-level global rule files
- additional agent MCP and settings files

Together, these show that the workflow was not confined to one agent surface.

## Memory-Layer Evidence

The standalone memory-server repository provides evidence that the continuity architecture moved beyond ordinary markdown notes into a retrievable memory layer.

Inspectable elements include:

- MCP server implementation
- memory ingestion pipeline
- vector-search manifest
- chunking logic
- runtime memory storage
- deployment and configuration docs

This supports the claim that memory retrieval became an actual operational layer in the workflow.

## Quality And Delivery Claim

The author of the workflow makes a strong practical claim:

the combination of agent use, trackers, system rules, behavioral stabilization, and retrievable memory helped transform the software system from a much lower-quality state into a far stronger engineering state over a short time window.

The author further points to:

- the breadth of services in the workspace
- the quality of a substantial payroll subsystem
- the presence and structure of the separate OCaml payroll engine
- the consistency of project patterns across services

as visible evidence that this was not superficial assistance.

This is a real and well-supported case-study claim.

It is stronger than a bare assertion because:

- the repository structure is substantial
- the rule and memory layers are inspectable
- the tracker corpus is extensive
- the repo histories show sustained shipping across multiple repositories in the same period

## Best Current Interpretation

The strongest evidence-backed interpretation is:

`ATMAR` was forged under real delivery pressure in a large multi-service system, and the visible project artifacts support the claim that it became a practical continuity architecture with real delivery consequences.

## What Would Strengthen This Further

To strengthen this evidence for academic readers, future versions of the case study should add:

- dated feature timelines
- representative before/after examples
- one or more reconstructed cross-agent handoff narratives
- comparative examples of repeated-noise reduction
- tighter measurement of delivery velocity and quality improvements

These additions would strengthen an already evidence-backed case study. They are not prerequisites for recognizing that the current artifact set already documents a real and substantial workflow pattern.
