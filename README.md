# ATMAR

Agentic Tracker Memory And Retrieval

`ATMAR` is a case-study artifact for a project-centric continuity pattern in AI-assisted software development.

More precisely, it is an emergent delivery method: a way of externalizing feature state, behavioral rules, and continuity into project artifacts so real software work can survive session loss, agent switching, and long feature timelines.

The core idea is simple:

> The project remembers, not the agent.

Instead of relying on one model session or one conversation thread to preserve development continuity, `ATMAR` externalizes continuity into project-owned artifacts:

- feature-scoped trackers
- behavioral rules and patterns
- retrievable memory
- repository-grounded verification

This repository is not a product launch. It is a public-facing research and engineering artifact intended to document, explain, and make discussable a practical workflow that emerged from substantial real multi-session, multi-agent software work.

## Case Study Claim

`ATMAR` documents a project-centric continuity architecture where:

- trackers preserve feature working state across sessions
- rules preserve procedural and behavioral knowledge
- retrieval reduces dependence on replaying long chat history
- the repository remains the ground truth
- the active agent becomes more replaceable
- behavioral drift is reduced because critical rules can be recovered from project artifacts instead of being re-explained repeatedly

This repository makes a direct claim:

`ATMAR` is a serious practical pattern for long-horizon agent continuity.

This repository does not claim:

- to solve every form of agent memory
- to reduce the case study to a single novelty claim
- to replace the need for future comparative evaluation

## Why This Should Be Looked At Differently

Most discussion around coding agents still centers on:

- model capability
- prompt quality
- chat history length
- tool access

`ATMAR` points at a different unit of analysis:

- the project as the durable memory carrier

That matters because the original move here was not "use a better model."
It was:

- move feature state into trackers
- move repeated working rules into durable artifacts
- move recoverable lessons into retrieval
- keep the repository as the final authority

So the contribution is not a new model or a new algorithm.
It is a practical method for turning fragile chat-based work into artifact-based work.

That is why this repo should be read differently from:

- generic prompt-engineering notes
- agent benchmark demos
- one-off RAG wrappers
- speculative "AI workflow" essays

The serious question is not whether each ingredient is individually novel.
The serious question is whether this combination creates a stronger continuity substrate for long-horizon software delivery.

## Why This Exists

Real software work breaks chat-centric continuity.

Common failure modes:

- sessions end
- usage limits interrupt ongoing work
- different agent clients are used at different times
- features span many files and several days
- the same context must be re-explained repeatedly

`ATMAR` emerged from trying to reduce that repeated reconstruction cost.

## What ATMAR Is

`ATMAR` is best understood as a `project-owned continuity layer` for coding agents.

It can also be described as:

- an emergent engineering method
- an artifact-driven multi-agent workflow
- a continuity-first software delivery pattern

It combines:

- `Tracker memory`
  - feature-scoped trackers that preserve what is done, pending, parked, and verified
- `Behavioral memory`
  - rules, patterns, and lessons describing how the agent should approach recurring work
- `Retrieval memory`
  - an external or local retrievable layer that surfaces relevant persistent state when needed
- `Ground truth discipline`
  - code, tests, configuration, and current repository state remain authoritative

In the case study behind this repo, that continuity layer was used while building substantial real software across multiple services, a frontend, a payroll subsystem, and a separate OCaml calculation engine.

## Architecture

See:

- [docs/reading-order.md](docs/reading-order.md)
- [docs/how-to-evaluate-atmar.md](docs/how-to-evaluate-atmar.md)
- [docs/evidence-table.md](docs/evidence-table.md)
- [docs/test-protocol.md](docs/test-protocol.md)
- [docs/quickstart.md](docs/quickstart.md)
- [docs/faq.md](docs/faq.md)
- [docs/public-summary.md](docs/public-summary.md)
- [docs/falsifiable-claims.md](docs/falsifiable-claims.md)
- [docs/comparative-baseline.md](docs/comparative-baseline.md)
- [docs/replication-kit.md](docs/replication-kit.md)
- [docs/worked-example.md](docs/worked-example.md)
- [docs/threats-to-validity.md](docs/threats-to-validity.md)
- [docs/architecture.md](docs/architecture.md)
- [docs/origin-story.md](docs/origin-story.md)
- [docs/real-world-evidence.md](docs/real-world-evidence.md)
- [docs/feature-evidence.md](docs/feature-evidence.md)
- [docs/behavioral-evidence.md](docs/behavioral-evidence.md)
- [docs/rule-layering.md](docs/rule-layering.md)
- [docs/status-of-claims.md](docs/status-of-claims.md)
- [docs/limitations.md](docs/limitations.md)
- [docs/demo.md](docs/demo.md)
- [diagrams/architecture.md](diagrams/architecture.md)

## Start Here

If you are new to the repo:

1. Read [docs/reading-order.md](docs/reading-order.md).
2. Read [docs/origin-story.md](docs/origin-story.md) and [docs/architecture.md](docs/architecture.md).
3. Inspect [docs/real-world-evidence.md](docs/real-world-evidence.md), [docs/feature-evidence.md](docs/feature-evidence.md), and [docs/behavioral-evidence.md](docs/behavioral-evidence.md).
4. Use [docs/how-to-evaluate-atmar.md](docs/how-to-evaluate-atmar.md) and [docs/test-protocol.md](docs/test-protocol.md) if you want to test the idea instead of only reading about it.
5. Use [docs/replication-kit.md](docs/replication-kit.md) if you want to try the pattern in another repository.

## For Evaluators

If you want to judge whether `ATMAR` is real or useful, use this path:

1. [docs/how-to-evaluate-atmar.md](docs/how-to-evaluate-atmar.md)
2. [docs/evidence-table.md](docs/evidence-table.md)
3. [docs/test-protocol.md](docs/test-protocol.md)
4. [docs/status-of-claims.md](docs/status-of-claims.md)
5. [docs/limitations.md](docs/limitations.md)
6. [docs/falsifiable-claims.md](docs/falsifiable-claims.md)
7. [docs/comparative-baseline.md](docs/comparative-baseline.md)
8. [docs/threats-to-validity.md](docs/threats-to-validity.md)

This is the intended route for:

- academic readers
- engineering leads
- agent-tool builders
- skeptical reviewers who want inspectable evidence

## Cite This Work

If you reference `ATMAR`, cite the repository and use the definition consistently:

`ATMAR is an emergent engineering method in which project artifacts become the persistent cognitive substrate for interchangeable coding agents.`

Citation metadata is provided in [CITATION.cff](CITATION.cff).

## Public Feedback

If you test or critique the method, use the GitHub issue templates:

- `.github/ISSUE_TEMPLATE/replication-report.md`
- `.github/ISSUE_TEMPLATE/evaluation-report.md`

## Repository Structure

```text
ATMAR/
├── README.md
├── docs/
│   ├── architecture.md
│   ├── reading-order.md
│   ├── how-to-evaluate-atmar.md
│   ├── evidence-table.md
│   ├── test-protocol.md
│   ├── quickstart.md
│   ├── faq.md
│   ├── public-summary.md
│   ├── falsifiable-claims.md
│   ├── comparative-baseline.md
│   ├── replication-kit.md
│   ├── worked-example.md
│   ├── threats-to-validity.md
│   ├── origin-story.md
│   ├── real-world-evidence.md
│   ├── feature-evidence.md
│   ├── behavioral-evidence.md
│   ├── rule-layering.md
│   ├── status-of-claims.md
│   ├── limitations.md
│   ├── demo.md
│   ├── memory-taxonomy.md
│   ├── case-study.md
│   └── research-questions.md
├── diagrams/
│   └── architecture.md
├── .github/
│   └── ISSUE_TEMPLATE/
│       ├── evaluation-report.md
│       └── replication-report.md
├── CITATION.cff
└── examples/
    ├── trackers/
    │   └── example-feature-tracker.md
    ├── case-studies/
    │   └── example-cross-agent-handoff.md
    ├── memory/
        ├── example-behavioral-memory.md
        └── example-runtime-memory.md
    └── templates/
        ├── behavior-rules-template.md
        ├── evaluation-checklist.md
        ├── feature-tracker-template.md
        └── runtime-memory-template.md
```

## What Is Implemented Here

This repo currently provides:

- a public case-study framing
- a named architecture
- a guided reading path for new readers
- an evaluator-facing inspection guide
- a practical test protocol
- a quickstart path for first replication
- an FAQ for common dismissal paths
- a reusable public summary for posts and sharing
- a claim-to-evidence map
- falsifiable claims and failure conditions
- a baseline-comparison frame
- a minimal replication kit
- a worked example for resumed feature work
- a validity-threats section for more serious critique
- origin and evolution framing
- real-world evidence framing
- behavioral evidence framing
- claim-status separation
- limitations and demo framing
- memory taxonomy
- sanitized example artifacts
- architecture diagrams
- research questions suitable for academic discussion
- a stronger public statement that the underlying pattern comes from real delivered work at meaningful scale

## What Is Not In This Repo

This repo intentionally does not include:

- private product code
- secrets or credentials
- internal customer data
- private code or non-public evaluation material

## What Makes It Interesting

The novelty is not in any one component.

Trackers already exist.
Persistent instructions already exist.
Retrieval-based memory already exists.
MCP already exists.

The interesting part is the combination:

- feature trackers used as persistent working memory
- behavioral rules treated as procedural memory
- retrieval used to rehydrate relevant project state
- continuity attached to the project rather than only to the current agent session
- interaction behavior preserved across sessions through layered rule storage

## Academic Positioning

This repository is intended to support:

- an engineering experience report
- a systems case study
- discussion around long-horizon agent continuity
- discussion around project-owned memory for heterogeneous coding agents

Best framing:

`ATMAR is a case study in project-centric continuity for AI-assisted software development.`

Stronger methodological framing:

`ATMAR is an emergent engineering method in which project artifacts become the persistent cognitive substrate for interchangeable coding agents.`

## Open Questions

- How much does tracker memory improve state reconstruction?
- Can behavioral memory reduce repeated implementation mistakes?
- Does retrieval meaningfully reduce token usage from repeated re-explanation?
- Can different coding agents continue the same feature more reliably with shared project memory?
- What failure modes appear when memory becomes stale or over-broad?

## Status

Current status:

- concept and case-study scaffold published
- empirical evaluation pending
- broader public critique invited

## License

This repository is licensed under Apache-2.0. See [LICENSE](LICENSE).
