# Rule Layering And Redundancy

## Purpose

`ATMAR` does not rely on a single storage surface for important behavioral rules.

Some rules are intentionally preserved in more than one layer:

- always-loaded agent instruction files
- retrievable memory

This is not accidental duplication. It is part of how continuity is reinforced across sessions and across agent environments.

## Example: Explicit Approval Rule

One concrete rule in the investigated workflow is:

- do not edit or implement without explicit approval such as `proceed`, `go ahead`, or `implement`
- planning and discussion do not themselves authorize code changes

This rule is visible in multiple places.

### Always-loaded instruction layer

The rule appears in:

- `~/.codex/AGENTS.md`
- `~/.cursor/rules/global-scope.mdc`

These files state, in effect:

- do not edit files until the user explicitly says to proceed
- planning, trackers, and questions do not grant permission
- only explicit proceed signals count

### Retrievable memory layer

The same rule also appears in runtime memory retrieved through the memory layer.

A retrieved runtime memory note states, in effect:

- do not edit code, create trackers, or implement without explicit proceed / go ahead / implement after a pre-edit plan
- questions and planning do not imply permission to act

## Why This Matters

This example shows that `ATMAR` preserves not just:

- feature state
- architecture facts
- technical patterns

but also:

- interaction behavior
- permission behavior
- initiative boundaries

That is significant because many practical failures in agent workflows are not only technical. They are behavioral.

## Interpretation

The strongest interpretation supported by direct investigation is:

critical behavioral rules may benefit from layered preservation across both always-loaded instruction surfaces and retrievable memory surfaces.

That layering helps reduce regression into repeated friction patterns when:

- a fresh session starts
- a different agent client is used
- the agent needs to reconstruct not only what the project is, but how it should behave inside the project

This is one of the strongest concrete pieces of evidence in the case study because it can be directly inspected across multiple artifact layers.
