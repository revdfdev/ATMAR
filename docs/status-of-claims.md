# Status Of Claims

## Purpose

This document separates:

- what `ATMAR` clearly implements
- what has been observed informally in practice
- what still remains to be comparatively evaluated

This separation is not meant to weaken the case-study. It is meant to state precisely which parts are already evidenced by artifacts and which parts still await formal benchmarking.

## Implemented

The following claims are part of the documented architecture pattern itself:

- feature-scoped trackers can preserve durable working state
- behavioral rules can be externalized into project artifacts
- retrievable memory can be used as a continuity aid
- repository state remains the ground truth
- continuity can be attached to the project rather than only to one chat thread
- critical behavioral rules can be reinforced across both always-loaded and retrievable layers

## Observed In Practice

The following are case-study observations reported from real workflow use:

- multiple agent environments were used in the same broader workflow
- trackers materially helped preserve continuity across sessions
- switching agents under quota/quality pressure made project-owned state more valuable
- retrievable memory became more useful after trackers and behavioral knowledge were already in place
- the workflow appeared to support unusually fast progress on a large multi-repo codebase
- repository history shows dense multi-repo delivery during the same period in which this workflow was active

These are meaningful observations grounded in project artifacts, repository history, and active workflow evidence rather than in a controlled study.
These observations are still important evidence. They are not guesses. They are supported by:

- visible repository history
- persistent tracker artifacts
- retrievable memory artifacts
- inspectable rule layers

## Not Yet Experimentally Validated

The following stronger claims remain evaluation questions until formally studied comparatively:

- `ATMAR` reduces token usage in a measurable way relative to transcript-heavy workflows
- `ATMAR` improves cross-agent handoff reliability in a measurable way
- `ATMAR` reduces implementation mistakes through behavioral memory retrieval
- `ATMAR` improves completion rate or verification rate relative to simpler baselines

## Best Current Framing

The strongest current framing is:

`ATMAR` is an implemented project-centric continuity pattern with real operational use, strong artifact evidence, and clear cross-agent continuity intent. What remains is comparative evaluation, not basic proof of existence or seriousness.
